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

Summarizing the benefits to our programs:

Closure can improve efficiency by allowing a function instance to remember previously determined information instead of having to compute it each time.

Closure can improve code readability, bounding scope-exposure by encapsulating variable(s) inside function instances, while still making sure the information in those variables is accessible for future use. The resultant narrower, more specialized function instances are cleaner to interact with, since the preserved information doesn't need to be passed in every invocation.

We explored two models for mentally tackling closure:

* Observational: closure is a function instance remembering its outer variables even as that function is passed to and invoked in other scopes.

* Implementational: closure is a function instance and its scope environment preserved in-place while any references to it are passed around and invoked from other scopes.

Summarizing the benefits to our programs:

1. Closure can improve efficiency by allowing a function instance to remember previously determined information instead of having to compute it each time.

1. Closure can improve code readability, bounding scope-exposure by encapsulating variable(s) inside function instances, while still making sure the information in those variables is accessible for future use. The resultant narrower, more specialized function instances are cleaner to interact with, since the preserved information doesn't need to be passed in every invocation.

### Object
## Object.defineProperty
## Object.getOwnPropertyDescriptor
var myObject = {};

Object.defineProperty( myObject, "a", {
	value: 2,
	writable: true,
	configurable: true,
	enumerable: true
} );

myObject.a; // 2

* Object.getOwnPropertyDescriptor( myObject, "a" );
* The ability for you to change the value of a property is controlled by writable.
* configurable:false prevents is the ability to use the delete operator to remove an existing property.
*  if you have a special property you want to hide from enumeration, set it to enumerable:false
* By combining writable:false and configurable:false, you can essentially create a constant 
* If you want to prevent an object from having new properties added to it, but otherwise leave the rest of the object's properties alone, call Object.preventExtensions(..)
* Object.seal(..) creates a "sealed" object, which means it takes an existing object and essentially calls Object.preventExtensions(..) on it, but also marks all its existing properties as configurable:false.
So, not only can you not add any more properties, but you also cannot reconfigure or delete any existing properties (though you can still modify their values).
* Object.freeze(..) creates a frozen object, which means it takes an existing object and essentially calls Object.seal(..) on it, but it also marks all "data accessor" properties as writable:false, so that their values cannot be changed.
## Existence

("a" in myObject);				// true
("b" in myObject);				// false

myObject.hasOwnProperty( "a" );	// true
myObject.hasOwnProperty( "b" );	// false
The in operator will check to see if the property is in the object, or if it exists at any higher level of the [[Prototype]] chain object traversal
By contrast, hasOwnProperty(..) checks to see if only myObject has the property or not, and will not consult the [[Prototype]] chain. 

Whereas in vs. hasOwnProperty(..) differ in whether they consult the [[Prototype]] chain or not, Object.keys(..) and Object.getOwnPropertyNames(..) both inspect only the direct object specified.



##  forEach() and map()
The returning value - he forEach() method returns undefined and map() returns a new array with the transformed elements
Ability to chain other methods- Map -> chainable, forEach()->can't chain able
map() relies on immutability , forEach() is a mutator method.
1. Performance Speed - for loop < map < foreach


## forEach(..) will iterate over all values in the array, and ignores any callback return values. every(..) keeps going until the end or the callback returns a false (or "falsy") value, whereas some(..) keeps going until the end or the callback returns a true (or "truthy") value.

These special return values inside every(..) and some(..) act somewhat like a break statement inside a normal for loop, in that they stop the iteration early before it reaches the end

## this All Makes Sense Now!
this binding, we have to understand the call-site: the location in code where a function is called (not where it's declared).
### Default Binding
If strict mode is in effect, the global object is not eligible for the default binding, so the this is instead set to undefined.
### Implicit Binding
the implicit binding rule says that it's that object which should be used for the function call's this binding.
### array map implementation

`Array.prototype.mymap = function(callback) {`
  `const arry = [];`
  `for (let i = 0; i < this.length; i++) {`
    `arry.push(callback(this[i], i, this));`
  `}`
  `return arry;`
`};`

`const sample = [1, 2, 3];`
`sample.mymap((val, index, array) => {`
  `console.log(val);`
  `return val * 2;`
`});`

## ES6
### Let and const
Constants are not a restriction on the value itself, but on the variable's assignment of that value. In other words, the value is not frozen or immutable because of const, just the assignment of it. If the value is complex, such as an object or array, the contents of the value can still be modified.
The a variable doesn't actually hold a constant array; rather, it holds a constant reference to the array. The array itself is freely mutable.
Warning: Assigning an object or array as a constant means that value will not be able to be garbage collected until that constant's lexical scope goes away, as the reference to the value can never be unset. That may be desirable, but be careful if it's not your intent!
## The super reference in the o2.foo() method is locked statically to o2, and specifically to the [[Prototype]] of o2. super here would basically be Object.getPrototypeOf(o2) -- resolves to o1 of course -- which is how it finds and calls o1.foo().
## Template Literals
var greeting = `Hello ${name}!`;

## class
[[Prototype]] delegation link between two function prototypes -- commonly mislabeled "inheritance" or confusingly labeled "prototype inheritance" -- using the class-oriented familiar terminology extends
In the constructor, super automatically refers to the "parent constructor,"

## Object prototype - 

Let's illustrate:

function Foo() {
	// ...
}

var a = new Foo();

Object.getPrototypeOf( a ) === Foo.prototype; // true
When a is created by calling new Foo(), one of the things (see Chapter 2 for all four steps) that happens is that a gets an internal [[Prototype]] link to the object that Foo.prototype is pointing at.
In JavaScript, we don't make copies from one object ("class") to another ("instance"). We make links between objects. For the [[Prototype]] mechanism,
"Inheritance" implies a copy operation, and JavaScript doesn't copy object properties (natively, by default). Instead, JS creates a link between two objects, where one object can essentially delegate property/function access to another object. "Delegation" (see Chapter 6) is a much more accurate term for JavaScript's object-linking mechanism.
`function Foo(name) {
	this.name = name;
}

Foo.prototype.myName = function() {
	return this.name;
};

var a = new Foo( "a" );
var b = new Foo( "b" );

a.myName(); // "a"
b.myName(); // "b"`

Bar.prototype = Foo.prototype doesn't create a new object for Bar.prototype to be linked to. It just makes Bar.prototype be another reference to Foo.prototype, which effectively links Bar directly to the same object as Foo links to: Foo.prototype. This means when you start assigning, like Bar.prototype.myLabel = ..., you're modifying not a separate object but the shared Foo.prototype object itself, which would affect any objects linked to Foo.prototype. This is almost certainly not what you want. If it is what you want, then you likely don't need Bar at all, and should just use only Foo and make your code simpler.

Bar.prototype = new Foo() does in fact create a new object which is duly linked to Foo.prototype as we'd want. But, it uses the Foo(..) "constructor call" to do it. If that function has any side-effects (such as logging, changing state, registering against other objects, adding data properties to this, etc.), those side-effects happen at the time of this linking (and likely against the wrong object!), rather than only when the eventual Bar() "descendants" are created, as would likely be expected.

So, we're left with using Object.create(..) to make a new object that's properly linked, but without having the side-effects of calling Foo(..). The slight downside is that we have to create a new object, throwing the old one away, instead of modifying the existing default object we're provided.

It would be nice if there was a standard and reliable way to modify the linkage of an existing object. Prior to ES6, there's a non-standard and not fully-cross-browser way, via the .__proto__ property, which is settable. ES6 adds a Object.setPrototypeOf(..) helper utility, which does the trick in a standard and predictable way.

Object linkage - Object.getPrototypeOf( a ) === Foo.prototype;
### Object inheritance example - 
function Foo(name) {
	this.name = name;
}

Foo.prototype.myName = function() {
	return this.name;
};

function Bar(name,label) {
	Foo.call( this, name );
	this.label = label;
}

// here, we make a new `Bar.prototype`
// linked to `Foo.prototype`
Bar.prototype = Object.create( Foo.prototype );

// Beware! Now `Bar.prototype.constructor` is gone,
// and might need to be manually "fixed" if you're
// in the habit of relying on such properties!

Bar.prototype.myLabel = function() {
	return this.label;
};

var a = new Bar( "a", "obj a" );

a.myName(); // "a"
a.myLabel(); // "obj a"
## Object.create() Polyfilled
`if (!Object.create) {
	Object.create = function(o) {
		function F(){}
		F.prototype = o;
		return new F();
	};
}`

## Function.prototype.bind
`Function.prototype.bind = function (scope) {`
    `var fn = this;`
    `return function () {`
        `return fn.apply(scope);`
    `};`
`}`

fallback - 


`if (!Function.prototype.bind) {`
  `Function.prototype.bind = function (oThis) {`
    `if (typeof this !== "function") {`
      `// closest thing possible to the ECMAScript 5 internal IsCallable function`
      `throw new TypeError("Function.prototype.bind - what is trying to be bound is not callable");`
    `}`

    `var aArgs = Array.prototype.slice.call(arguments, 1),`
        `fToBind = this,`
        `fNOP = function () {},`
        `fBound = function () {`
          `return fToBind.apply(this instanceof fNOP && oThis`
                                 `? this`
                                 `: oThis,`
                               `aArgs.concat(Array.prototype.slice.call(arguments)));`
        `};`

    `fNOP.prototype = this.prototype;`
    `fBound.prototype = new fNOP();`

    `return fBound;`
  `};`
`}`

##  check if a key exists in an object
"key" in obj
obj.hasOwnProperty("key") : You can use hasOwnProperty to particularly test for properties of the object instance (and not inherited properties)

loop through or enumerate javascript object - 
for-in loop to loop through javascript object. You can also make sure that the key you get is an actual property of an object, and doesn't come from the prototype using hasOwnProperty method.
## test for an empty object
Object.entities(obj).length===0 && obj.constructor ===  Object
Object.keys(obj).length === 0 && obj.constructor === Object 
`function isEmpty(obj) {`
  `for(var prop in obj) {`
    `if(obj.hasOwnProperty(prop)) {`
      `return false;`
    `}`
  `}`

  `return JSON.stringify(obj) === JSON.stringify({});`

### difference between proto and prototype
The __proto__ object is the actual object that is used in the lookup chain to resolve methods, etc. Whereas prototype is the object that is used to build __proto__ when you create an object with new
### freeze method
The freeze() method is used to freeze an object. Freezing an object does not allow adding new properties to an object,prevents from removing and prevents changing the enumerability, configurability, or writability of existing properties. i.e, It returns the passed object and does not create a frozen copy.
It is used for freezing objects and arrays.
It is used to make an object immutable.
### detect javascript disabled in the page
<noscript> tag to detect javascript disabled or not.
### Object.values and Object.entries method
it returns an array of values- Object.values instead [key,value] pairs - Object.entries
### a thunk function
A thunk is just a function which delays the evaluation of the value. It doesn’t take any arguments but gives the value whenever you invoke the thunk. i.e, It is used not to execute now but it will be sometime in the future.
### disable right click in the web page
The right click on the page can be disabled by returning false from the oncontextmenu attribute on the body element.

<body oncontextmenu="return false;">

### cancel a fetch request
the new AbortController from js specification allows you to use a signal to abort one or multiple fetch calls. 

## Types (typeof) - `
build in types - 
Undefined 
object - non primitive 
string
number
null
symbol
boolean

// Function a with the length 2 as it is taking two arguments
function a(b,c) {
	/* .. */
}
a.length; // 2

### undefined vs "undeclared"
var a;
typeof a -> undefined
typeof b -> undefined
b -> undeclared 

### reference vs value 
Simple scalar primitives (strings, numbers, etc.) are assigned/passed by value-copy, but compound values (objects, etc.) are assigned/passed by reference-copy. References are not like references/pointers in other languages -- they're never pointed at other variables/references, only at the underlying values.

### Hoisting : 
Javascript code is executed in two phases- 
1. Memory allocation (declaration phase)- The compiler read the code line by line and allocate the memory for variables and function in a execution context ( where code is being executed that could be global scope or functional scope ).
Function memory allocation is ahead of variables .
Function are of two types - 
1.1 Function expression - Function is assigned to a variable 
1.2 Function declaration - Function , starts with function key 🔑  word .
A declared function is “saved for later use”, and will be executed later, when it is invoked (called).
**Function declarations load before any code is executed while Function expressions load only when the interpreter reaches that line of code.**
2. Code execution ( execution phase ) - execute the function and return the thread to caller or assign the value to variable which is declared in memory allocation phase 

Similar to the var statement, function declarations are hoisted to the top of other code. Function expressions aren’t hoisted, which allows them to retain a copy of the local variables from the scope where they were defined.
### Event Bubbling vs Capturing
Event Bubbling is the mechanism where an event propagates up to the root element through the leaf elements of HTML DOM. The event is first captured and handled by the innermost element and then propagated to outer elements
htmlElement.addEventListener(..., true)
when set false (default): handler is set on the bubbling phase
when set true: handler is set on the capturing phase
Event Capturing is the mechanism where an event propagate from the root element to the leaf elements of HTML DOM. The event is first captured and handled by the outermost element and then propagated to inner elements
### event.stopPropagation()
An Event handler can stop the event by calling event.stopPropagation(), handler can decide that the event has been fully processed and stop the bubbling using the event.stopPropagation() method.
### event. stopImmediatePropagation()
To stop the bubbling and prevent handlers on the current element from running, there’s a method event.stopImmediatePropagation(). After it no other handlers execute
### event.preventDefault() : stops the default action of an element from happening
Prevent a submit button from submitting a form
Prevent a link from following the URL
