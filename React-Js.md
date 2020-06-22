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

### Currying
Currying is the process of breaking down a function into a series of functions that each take a single argument. 