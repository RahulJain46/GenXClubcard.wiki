### this.setstate vs this.state
1. If you just update any param of this.state directly without setState react render mecanizm will not know that some params of state is updated.
2. NEVER mutate this.state directly, as calling setState() afterwards may replace the mutation you made. Treat this.state as if it were immutable.

setState() does not immediately mutate this.state but creates a pending state transition. Accessing this.state after calling this method can potentially return the existing value.

There is no guarantee of synchronous operation of calls to setState and calls may be batched for performance gains. setState() will always trigger a re-render unless conditional rendering logic is implemented in shouldComponentUpdate().

If mutable objects are being used and the logic cannot be implemented in shouldComponentUpdate(), calling setState() only when the new state differs from the previous state will avoid unnecessary re-renders.

### pure function ? 

A function is said to be pure if:
Its return value is only determined by its input values.
Its return value is always the same for the same input values.
A React component can be considered pure if it renders the same output for the same state and props. 

### significance of second parameter in setstate ? 
we can pass setState an optional second parameter that is a callback function. This function will get invoked immediately after setState finishes setting a new state. 

### higher-order components (HOC) in React
A higher-order component is a function that takes a component and returns a new component.
`const reverse = (PassedComponent) =>`
  `({ children, ...props }) =>`
    `<PassedComponent {...props}>`
      `{children.split("").reverse().join("")}`
    `</PassedComponent>`

`const name = (props) => <span>{props.children}</span>`
`const reversedName = reverse(name)`
`<reversedName>Hello</reversedName>`
`//=> <span>olleH</span>`

This is just one application of HOC, you can use it in any way you want. Basically what it does is
Take a component as argument
Return something — this can be anything. Literally anything. You can completely disregard the original component and render something completely new.
What you want to do is up to your imaginations. In short, HOC helps you organise your codebase in a much better way and to decrease code redundancy.
Even Redux uses HOC. The connect statement that you have come across is a HOC that does so many things with the original component.
If you see the same code is written in many places in your codebase there might be a chance to move this to a HOC and make your codebase a lot cleaner.

### Currying
Currying is the process of breaking down a function into a series of functions that each take a single argument.

### Performance
* useMemo()
* Just like useMemo and React.PureComponent, React.memo() is used to memoize/cache functional components.
* windowing -you render only a small portion of the datasets at a time within the visible viewport of a browser, then the next data are rendered as the lists is scrolled (react-window and react-virtuaized)
* React.PureComponent optimizes our components by reducing the number of wasted renders. 
* It shallowly compares the fields of the previous props and state objects with the fields of the next props and state objects. It doesn’t just do the object reference comparison of them.
* Using reselect selectors
* Reselect library encapsulates the Redux state and checks the fields of the state and tells React when to render or not if the fields haven’t changed.
* Web worker - JS code runs on a single thread. Running a long process on the same thread will seriously affect the UI-rendering code, so the best bet is to move the process to another thread. This is done by Web workers. They are the gateway where we can create a thread and run it parallel to the main thread without hampering the UI-flow.
* Lazy loading - 
* it offered an easy and straight-forward approach to lazy-loading and code-splitting our React components.
* shouldComponentUpdate()-
* React provides a way for us to control the re-rendering of our components instead of the internal logic by React, it is the shouldComponentUpdate method. This shouldComponentUpdate is called whenever the component is being re-rendered, if it returns true then the component is re-rendered, if false the re-rendering is canceled.
* useCallback()-
* Should we move the function outside of the function scope, it will be good but it won’t have reference to the setCount function. This is where useCallback comes in, we will pass the function-props to the useCallback and specify the dependency, the useCallback hook returns a memoized version of the function-prop

### Tools for Optimizing Performance in ReactJS
1. Profiler, a new component in React, developed by B. Vaughn offers a way to measure how many times your components get re-rendered and how much time and resources that rendering takes
2.  React Developer tools
3. Bit.dev - 
Bit is a great tool for sharing, organizing and reusing components
 publish and organize our performance-optimized components to a shared collection (at bit.dev), for future reuse. This way we make sure we both build using best practices and speed up development by maximizing code reuse.
4. Performance timeline (Browser profiling)
It is particularly useful for visually identifying components that are egregiously re-rendering. It is very helpful in identifying parts of the UI that updates unnecessarily and how often it occurs.

### Code -spliting
The best way to introduce code-splitting into your app is through the dynamic import()
import("./math").then(math => {
  console.log(math.add(16, 26));
});

React.lazy takes a function that must call a dynamic import(). This must return a Promise which resolves to a module with a default export containing a React component.

The lazy component should then be rendered inside a Suspense component, which allows us to show some fallback content (such as a loading indicator) while we’re waiting for the lazy component to load.


 ### React hooks
## UseReducer - 
it is a hook that is used for state management in react 
it is related to reducer function
UseReducer - reducer fund and initial state
reducer funct - current state and action
## UseRef - 
Refs in React give us a means of storing mutable values throughout a component’s lifecycle, and are often used for interacting with the DOM without the need of re-rendering a component. In other words, we do not need to rely on state management to update an element with Refs.

### useEffect- 

useEffect(()=>{
  console.log("yes)
})

// Description - whenever component will render-> the useeffect will be called.

useEffect(()=>{
  console.log("yes)
},[])

useEffect(()=>{
  console.log("yes)
},["test"])

// Description - on the first time component loads , the useEeffect will be called . This is because the second parameter which we have passed that is array does not have a variable which changes .

### Context
Context provides a way to pass data through the component tree without having to pass props down manually at every level.
When to use :
Context is designed to share data that can be considered “global” for a tree of React components, such as the current authenticated user, theme, or preferred language.
Context is primarily used when some data needs to be accessible by many components at different nesting levels. Apply it sparingly because it makes component reuse more difficult.
