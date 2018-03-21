```
'use strict';
// 使用改库实现onFullfilled,onRejected以mircro-task方式异步回调
var immediate = require('immediate');

/* istanbul ignore next */
function INTERNAL() {}

var handlers = {};

var REJECTED = ['REJECTED'];
var FULFILLED = ['FULFILLED'];
var PENDING = ['PENDING'];
/* istanbul ignore else */
if (!process.browser) {
  // in which we actually take advantage of JS scoping
  var UNHANDLED = ['UNHANDLED'];
}

module.exports = Promise;

/*
* resolver回调函数用来控制第一个promise对象的状态，把resolver参数当作thenale对象then方法处理的。
* 在promise对象链中后一个promise的终态取决于前一个promise的onFullfilled/onRejected参数。
* 那第一个promise的咋办呢？所以Promise构造函数接收一个参数解决这个问题。
*/
function Promise(resolver) {
  if (typeof resolver !== 'function') {
    throw new TypeError('resolver must be a function');
  }
  this.state = PENDING; // 状态的值是数组而不是字符串？通过设置变量的值为私有的，防止变量值被修改（修改了就是无效值了）
  this.queue = [];  // Promise对象通过then方法注册的终态回调（onFullfilled, onRejected ）
  this.outcome = void 0; // Promise对象的终态值，promise只能有一个终态值（对应规范里的value,reason）
  /* istanbul ignore else */
  if (!process.browser) {
    this.handled = UNHANDLED;
  }
  // 通过值INTERNAL控制是否在构造时就执行【promise解决过程】，只有promise对象链中第一个promise才需要在构造时就执行【promise解决过程】
  if (resolver !== INTERNAL) {
    safelyResolveThenable(this, resolver);
  }
}
/*
  catch方法是then方法的语法糖。
*/
Promise.prototype.catch = function (onRejected) {
  return this.then(null, onRejected);
};

/*
  * 规范：onFulfilled, onRejected都是可选参数，并且如果不是函数就【忽略】。
  * 不是函数导致两个结果：
  * 1 终态的promise不执行回调（因为回调不是函数）
  * 2 影响then方法返回的promise对象的状态【规则 2.2.7】
  */
Promise.prototype.then = function (onFulfilled, onRejected) {
  // 如果已经处于终态并且没有回调函数就直接返回了
  if (typeof onFulfilled !== 'function' && this.state === FULFILLED ||
    typeof onRejected !== 'function' && this.state === REJECTED) {
    return this;
  }
  // 传递参数INTERNAL，说明不需要在构造时执行promise解决过程（在当前promise进入终态时再执行）。
  var promise = new this.constructor(INTERNAL);
  /* istanbul ignore else */
  if (!process.browser) {
    if (this.handled === UNHANDLED) {
      this.handled = null;
    }
  }
  // 如果this已经处于终态，调用回调函数
  if (this.state !== PENDING) {
    var resolver = this.state === FULFILLED ? onFulfilled : onRejected;
    unwrap(promise, resolver, this.outcome);
  } else {
    // 还处于pendding状态，则把回调添加到队列里。
    this.queue.push(new QueueItem(promise, onFulfilled, onRejected));
  }

  return promise;
};
function QueueItem(promise, onFulfilled, onRejected) {
  this.promise = promise;
  if (typeof onFulfilled === 'function') {
    this.onFulfilled = onFulfilled;
    this.callFulfilled = this.otherCallFulfilled;
  }
  if (typeof onRejected === 'function') {
    this.onRejected = onRejected;
    this.callRejected = this.otherCallRejected;
  }
}
// 处理onFullfilled不是函数的case：this.promise的终态依赖前一个promise的终态值
/*
If onFulfilled is not a function and promise1 is fulfilled, promise2 must be fulfilled with the same value as promise1.
If onRejected is not a function and promise1 is rejected, promise2 must be rejected with the same reason as promise1.
*/
QueueItem.prototype.callFulfilled = function (value) {
  handlers.resolve(this.promise, value);
};
// 处理onFullfilled是函数的case: this.promise的终态依赖this.onFulfilled
// If either onFulfilled or onRejected returns a value x, run the Promise Resolution Procedure [[Resolve]](promise2, x).
QueueItem.prototype.otherCallFulfilled = function (value) {
  unwrap(this.promise, this.onFulfilled, value);
};

// 处理onRejected不是函数的case：this.promise的终态依赖前一个promise的终态值
QueueItem.prototype.callRejected = function (value) {
  handlers.reject(this.promise, value);
};
// 处理onRejected是函数的case：this.promise的终态依赖this.onRejected.
// If either onFulfilled or onRejected returns a value x, run the Promise Resolution Procedure [[Resolve]](promise2, x).
QueueItem.prototype.otherCallRejected = function (value) {
  unwrap(this.promise, this.onRejected, value);
};

/*
* 处理promise2和promise1的终态回调函数的关系
*/
function unwrap(promise, func, value) {
  immediate(function () {
    var returnValue;
    try {
      returnValue = func(value);
    } catch (e) {
      // If either onFulfilled or onRejected throws an exception e, promise2 must be rejected with e as the reason.
      return handlers.reject(promise, e);
    }
    // If promise and x refer to the same object, reject promise with a TypeError as the reason.
    if (returnValue === promise) {
      handlers.reject(promise, new TypeError('Cannot resolve promise with itself'));
    } else {
      // 其他情况走resolve方法
      handlers.resolve(promise, returnValue);
    }
  });
}

/*
* 把promise状态改成FULLFILLED. value是thenable对象时解决thenable连接
*/
handlers.resolve = function (self, value) {
  var result = tryCatch(getThen, value);
  // If retrieving the property x.then results in a thrown exception e, reject promise with e as the reason
  if (result.status === 'error') {
    return handlers.reject(self, result.value);
  }
  var thenable = result.value;
  // 如果value是thenable对象，则进行tehnable链处理：即self的终态依赖thenalbe对象回调函数。形成了thenalbe链
  if (thenable) {
    safelyResolveThenable(self, thenable);
  } else {
    // 其他情况则直接把当前Promise改成FULLFILLED，并执行回调
    self.state = FULFILLED;
    self.outcome = value;
    var i = -1;
    var len = self.queue.length;
    while (++i < len) {
      self.queue[i].callFulfilled(value);
    }
  }
  return self;
};

/*
* 把promise状态改成REJECTED
*/
handlers.reject = function (self, error) {
  self.state = REJECTED;
  self.outcome = error;
  /* istanbul ignore else */
  if (!process.browser) {
    if (self.handled === UNHANDLED) {
      immediate(function () {
        if (self.handled === UNHANDLED) {
          process.emit('unhandledRejection', error, self);
        }
      });
    }
  }
  var i = -1;
  var len = self.queue.length;
  while (++i < len) {
    self.queue[i].callRejected(error);
  }
  return self;
};

function getThen(obj) {
  // Make sure we only access the accessor once as required by the spec
  var then = obj && obj.then;
  if (obj && (typeof obj === 'object' || typeof obj === 'function') && typeof then === 'function') {
    return function appyThen() {
      then.apply(obj, arguments);
    };
  }
}

/*
* thenable链处理
*/
function safelyResolveThenable(self, thenable) {
  // Either fulfill, reject or reject with error
  // 通过called变量实现onError和onSuccess只能调用一个，并且只能调用一次。
  var called = false;
  function onError(value) {
    if (called) {
      return;
    }
    called = true;
    handlers.reject(self, value);
  }

  function onSuccess(value) {
    if (called) {
      return;
    }
    called = true;
    handlers.resolve(self, value);
  }

  function tryToUnwrap() {
    thenable(onSuccess, onError);
  }

  var result = tryCatch(tryToUnwrap);
  if (result.status === 'error') {
    onError(result.value);
  }
}

/*
* 捕获函数执行抛出的异常
*/
function tryCatch(func, value) {
  var out = {};
  try {
    out.value = func(value);
    out.status = 'success';
  } catch (e) {
    out.status = 'error';
    out.value = e;
  }
  return out;
}


Promise.resolve = resolve;
function resolve(value) {
  if (value instanceof this) {
    return value;
  }
  return handlers.resolve(new this(INTERNAL), value);
}

Promise.reject = reject;
function reject(reason) {
  var promise = new this(INTERNAL);
  return handlers.reject(promise, reason);
}

Promise.all = all;
function all(iterable) {
  var self = this;
  if (Object.prototype.toString.call(iterable) !== '[object Array]') {
    return this.reject(new TypeError('must be an array'));
  }

  var len = iterable.length;
  var called = false;
  if (!len) {
    return this.resolve([]);
  }

  var values = new Array(len);
  var resolved = 0;
  var i = -1;
  var promise = new this(INTERNAL);

  while (++i < len) {
    allResolver(iterable[i], i);
  }
  return promise;
  function allResolver(value, i) {
    self.resolve(value).then(resolveFromAll, function (error) {
      if (!called) {
        called = true;
        handlers.reject(promise, error);
      }
    });
    function resolveFromAll(outValue) {
      values[i] = outValue;
      if (++resolved === len && !called) {
        called = true;
        handlers.resolve(promise, values);
      }
    }
  }
}

Promise.race = race;
function race(iterable) {
  var self = this;
  if (Object.prototype.toString.call(iterable) !== '[object Array]') {
    return this.reject(new TypeError('must be an array'));
  }

  var len = iterable.length;
  var called = false;
  if (!len) {
    return this.resolve([]);
  }

  var i = -1;
  var promise = new this(INTERNAL);

  while (++i < len) {
    resolver(iterable[i]);
  }
  return promise;
  function resolver(value) {
    self.resolve(value).then(function (response) {
      if (!called) {
        called = true;
        handlers.resolve(promise, response);
      }
    }, function (error) {
      if (!called) {
        called = true;
        handlers.reject(promise, error);
      }
    });
  }
}

```