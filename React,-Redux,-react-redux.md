## Redux
* Redux serves to serve the application state and React provides the views to display that state. The two libraries are inherently disconnected, react-redux connects the two.
### Reducers
* A function that returns the application state, because our application can have many different states we can many different reducers. (State is a simple JS object) 
* Reducers produce the value of our state.
* React-redux is what connects Redux to React (both libraries are completely separate and have no intrinsic connection)
### Containers
* Container (aka 'smart components' in Redux lingo) is a React component that has a direct connection to the state managed by Redux. It's essentially a regular React component that gets _bonded_ to the application state.
  * Normally the most parent component, app.js, need not be a container because all it's really doing is rendering containers ('smart components') that care about a particular piece of state. So the ap.js in most cases will be a 'dumb component'.
  * `connect` function of react-redux takes in a function (`mapStateToProps`) and a component to create a container.
  * Function `mapStateToProps` is the glue between React and Redux.
  * Containers re-render whenever application state changes.
### Actions
* Action creator is a function that returns an action, what is called when IE a user clicks on a button.
  * An action is an object with a `type` (purpose of action) property and a `payload` (event data) property.
* `bindActionCreators` and `dispatch` takes whatever object comes in from the action creator and makes sure it flows through all the reducers (our state holders).