Welcome to the think-in-react wiki!

We've got a UI Mock and we are going to design a React app. When designing and implementing the React app, we think in react way.

## 1. Break UI Mock into components.
* Draw boxes around every component and subcomponent.
* Give them all names.(Talk to UI designer, the photoshop layer names may end up being the names of the React components)
* What should be its own component?
  1. [Single Responsibility Principle](https://en.wikipedia.org/wiki/Single_responsibility_principle)
  2. If a component ends up growing, it should be decomposed into smaller subcomponents.(ProductTable contains Table Header, because it's part of table's responsibility. If we are adding affordance for sorting to the header, it would certainly make sense to make this its own ProductTableHeader component)
  3. Each component matches to one piece of the data model.

## 2. Build a static version in React
* Don't use state.
* Use props.
* You can build top-down or bottom-up.

## 3. Identify the minimal(but complete) representation of the state.
* Identify all the data in the app.
* use strategy identify each one like this:
  1. Is the data passed from props? If so, not a state.
  2. Is the data stay unchanged all the time? If so, not a state.
  3. can the data be computed based on other data? If so, not a state.

## 4. Where the state should live.
* Strategy to use:
  1. Identify every component which renders something that based on the state.
  2. Find a common owner component(a single component above all the components that need the state in the hierarchy).
  3. Either the common owner component or other component higher up in the hierarchy should own the component.
  4. If you can't find a component where it makes sense to own the state, create a new component solely for holding the state, add it somewhere in the hierarchy above the common owner component.
* Run through the strategy on every component in the hierarchy.
* Add an instance property `this.state = {filterText: '', inStockOnly: false}` to the common owner component.
* Note that we've build a one-way data flow down the component hierarchy.

## 5. Add inverse data flow.