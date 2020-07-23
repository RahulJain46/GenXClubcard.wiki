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
### closure
Closure builds on this approach: for variables we need to use over time, instead of placing them in larger outer scopes, we can encapsulate (more narrowly scope) them but still preserve access from inside functions, for broader use. Functions remember these referenced scoped variables via closure.
Only functions have closure.
For closure to be observed, a function must be invoked, and specifically it must be invoked in a different branch of the scope chain from where it was originally defined.

