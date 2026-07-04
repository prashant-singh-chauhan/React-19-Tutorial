# Your UI as a Tree

> Source: https://react.dev/learn/understanding-your-ui-as-a-tree · React 19.2

Your React app is taking shape with many components being nested within each other. How does React keep track of your app's component structure? React, and many other UI libraries, model UI as a tree. Thinking of your app as a tree is useful for understanding the relationship between components, and will help you debug concepts like performance and state management.

## What you'll learn
- How React "sees" component structures
- What a render tree is and what it is useful for
- What a module dependency tree is and what it is useful for

---

## Your UI as a tree

Trees are a relationship model between items, and UI is often represented using tree structures. For example, browsers use tree structures to model HTML (the DOM) and CSS (the CSSOM). Mobile platforms also use trees to represent their view hierarchy.

React creates a UI tree from your components. React DOM then updates the browser DOM to match that UI tree. (React Native translates these trees into elements specific to mobile platforms.)

---

## The render tree

When we render a React app, we can model this relationship in a tree, known as the **render tree**.

Consider an app that renders inspirational quotes:

```
        App
       /   \
  FancyText  Copyright
     |
  InspirationGenerator
     /        \
 FancyText    Color
```

Each node in this tree represents a component. `App`, `FancyText`, `Copyright`, etc., are all nodes in our tree.

- The **root node** in a React render tree is the [root component](../importing-and-exporting-components/) of the app.
- Arrows point from a parent component to a child component.

### What is a render tree useful for?
- **Identifying top-level and leaf components.** Top-level components affect the rendering performance of all components beneath them. Leaf components are often re-rendered frequently. Identifying them is useful for understanding and debugging rendering performance.

### Conditional rendering and the render tree
Components can render *different* components across different renders. So a render tree may vary across renders, depending on props and state. For example, `InspirationGenerator` might render either a quote or a color, so the render tree includes only the union of all components it *might* render, but not simultaneously.

Note that render trees represent a single render pass. Even with conditional rendering, across different renders, the render tree can render different components.

---

## The module dependency tree

Another relationship in a React app that can be modeled with a tree is the app's **module dependencies**. As we break up our components and logic into separate files, we create JavaScript modules where we may export components, functions, or constants.

Each node in a module dependency tree is a **module** (a file), and each branch represents an `import` statement in that module.

```
        App.js
       /   |   \
  Copyright  FancyText  InspirationGenerator.js
                          /        |         \
                      FancyText  quotes.js  color.js
```

The dependency tree looks similar to the render tree, but there are notable differences:
- The nodes represent **modules (files)**, not components.
- Non-component modules, like `quotes.js` (a data file) and `color.js`, are also represented in this tree. The render tree only encapsulates *components*.

### What is a module dependency tree useful for?
- **Determining bundle size.** A bundler uses the dependency tree to figure out what modules to include. As your dependency tree grows, the bundle size increases. A large bundle size is expensive for a client to download and run and can delay the time to paint your UI.
- **Finding opportunities for code-splitting.** Understanding your app's dependency tree may help identify large modules that can be lazily loaded to reduce initial bundle size.

---

## Recap
- Trees are a common way to represent the relationship between entities. They are often used to model UI.
- **Render trees** represent the nested relationship between React components across a single render.
- With conditional rendering, the render tree may change across different renders. With different prop values, components may render different children components.
- Render trees help identify what the top-level and leaf components are. Top-level components affect the rendering performance of all components beneath them, and leaf components are often re-rendered frequently. Identifying them is useful for understanding and debugging rendering performance.
- **Dependency trees** represent the module dependencies in a React app.
- Dependency trees are used by build tools to bundle the necessary code to ship an app.
- Dependency trees are useful for debugging large bundle sizes and opening up opportunities for optimizing what code is bundled.

**Next chapter:** [Adding Interactivity](../../adding-interactivity/adding-interactivity/).
