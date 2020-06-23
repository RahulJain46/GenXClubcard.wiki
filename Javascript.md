## ### ### This keyword (four rules)
Every function, while executing has a reference to its current execution context.
### **Default binding rule - **
 when a function is called from global or window object . in the case of strict mode , this will be referred as undefined else window object.

 ### Implement polyfill for .bind function in JS
Function.prototype.mybind = function (context) {
  let fn = this;
  return function () {
      fn.call(context)
  }
};
