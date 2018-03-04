## Redux
### Reducers
* A function that returns the application state, because our app can have many different states we can many different reducers. (State is a simple JS object) 
* Reducers produce the value of our state.
* React-redux is what connects Redux to React (both libraries are completely separate and have no intrinsic connection)
### Containers
* Container (aka 'smart components' in Redux lingo) is a React component that has a direct connection to the state managed by Redux.
  * Normally the most parent component, app.js, need not be a container because all it's really doing is rendering containers ('smart components') that care about a particular piece of state. So the ap.js in most cases will be a 'dumb component'.
  * `connect` function of react-redux takes in a function (`mapStateToProps`) and a component to create a container.
  * Function `mapStateToProps` is the glue between React and Redux.
  * Containers re-render whenever application state changes.