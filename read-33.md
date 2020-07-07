# React Context

Context provides a way to pass data through the component tree without having to pass props also data is passed top-down parent to child via props but this can be troublesome for certain types of props that are required by many components within an application  Context provides a way to share values like these between components without having to explicitly pass a prop

### React.createContext
 Creates a Context object  When React renders a component that subscribes to this Context object it will read the current context value from the closest matching Provider

### When to Use Context
Context is designed to share data that can be considered “global” for a tree of React components


