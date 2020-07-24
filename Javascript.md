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
We're now ready to define closure:

Closure is observed when a function uses variable(s) from outer scope(s) even while running in a scope where those variable(s) wouldn't be accessible.

* The key parts of this definition are:

* Must be a function involved

* Must reference at least one variable from an outer scope

* Must be invoked in a different branch of the scope chain from the variable(s)
1. Since closure is inherently tied to a function instance, its closure over a variable lasts as long as there is still a reference to that function.
1. Closure can unexpectedly prevent the GC of a variable that you're otherwise done with, which leads to run-away memory usage over time.