# components and props
- components are like JavaScript functions. They accept arbitrary inputs (called “props”) and return React elements describing what should appear on the screen.
- It makes our code alot cleaner, more modular and tighter if we make lots of nested components, rather than making one big component that does everything
- we need to remember that props are read only and that if we want to do something to the things passed in them then we need to save their values to another space
- #### All React components must act like pure functions with respect to their props.

# state and life cycle 

- for a component to have state we need to turn it into an es6 class
- to create state we can make a constructor function for the component
- honestly, this mounting and unmounting concept seems a bit foriegn to me still but im sure ill get it figured out. 

# Handling events 
- when passing event handlers in jsx, we need to use {} instead of ""
- remember to preventDefault()
- if we want to access the state of the component we need to make sure to bind the event handler in our state
- if we use arrow functions then binding is not necessary
- Arrow functions are exempt from this behavior because they use lexical this binding which automatically binds them to the scope they are defined in.
- when making forms, we need a ew handleChange for every feild.

