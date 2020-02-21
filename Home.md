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