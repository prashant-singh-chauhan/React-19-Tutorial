# State: A Component's Memory

> Source: https://react.dev/learn/state-a-components-memory · React 19.2

Components often need to change what's on the screen as a result of an interaction. Typing into the form should update the input field, clicking "next" on an image carousel should change which image is displayed, clicking "buy" should put a product in the shopping cart. Components need to "remember" things: the current input value, the current image, the shopping cart. In React, this kind of component-specific memory is called **state**.

## What you'll learn
- How to add a state variable with the `useState` Hook
- What pair of values `useState` returns
- How to add more than one state variable
- Why state is called local

---

## When a regular variable isn't enough

Consider a component displaying a sculpture, with a button to show the next one. A local variable won't work:

```jsx
export default function Gallery() {
  let index = 0;

  function handleClick() {
    index = index + 1; // this won't re-render!
  }

  let sculpture = sculptureList[index];
  return (
    <button onClick={handleClick}>Next</button>
  );
}
```

The `handleClick` event handler is updating a local variable, `index`. But two things prevent that change from being visible:

1. **Local variables don't persist between renders.** When React renders this component a second time, it renders it from scratch — it doesn't consider any changes to the local variables.
2. **Changes to local variables won't trigger renders.** React doesn't realize it needs to render the component again with the new data.

To update a component with new data, two things need to happen:
1. **Retain** the data between renders.
2. **Trigger** React to render the component with new data (re-rendering).

The `useState` Hook provides those two things:
1. A **state variable** to retain the data between renders.
2. A **state setter function** to update the variable and trigger React to render the component again.

---

## Adding a state variable

To add a state variable, import `useState` from React at the top of the file:

```jsx
import { useState } from 'react';
```

Then replace the local variable with state:

```jsx
const [index, setIndex] = useState(0);
```

`index` is a state variable and `setIndex` is the setter function.

> The `[` and `]` syntax here is called **array destructuring** and it lets you read values from an array. The array returned by `useState` always has exactly two items.

This is how they work together in `handleClick`:

```jsx
function handleClick() {
  setIndex(index + 1);
}
```

Now clicking the "Next" button switches the current sculpture:

```jsx
import { useState } from 'react';
import { sculptureList } from './data.js';

export default function Gallery() {
  const [index, setIndex] = useState(0);

  function handleClick() {
    setIndex(index + 1);
  }

  let sculpture = sculptureList[index];
  return (
    <>
      <button onClick={handleClick}>Next</button>
      <h2>{sculpture.name}</h2>
      <img src={sculpture.url} alt={sculpture.alt} />
    </>
  );
}
```

---

## Meet your first Hook

In React, `useState`, as well as any other function starting with "`use`", is called a **Hook**.

*Hooks* are special functions that are only available while React is rendering. They let you "hook into" different React features.

> **Pitfall — Rules of Hooks:** Hooks (functions starting with `use`) can only be called **at the top level** of your components or your own Hooks. You can't call Hooks inside conditions, loops, or other nested functions. Hooks are functions, but it's helpful to think of them as unconditional declarations about your component's needs. You "use" React features at the top of your component similar to how you "import" modules at the top of your file.

---

## Anatomy of `useState`

When you call `useState`, you are telling React that you want this component to remember something:

```jsx
const [index, setIndex] = useState(0);
```

In this case, you want React to remember `index`. The only argument to `useState` is the **initial value** of your state variable. Here, the initial value of `index` is set to `0`.

Every time your component renders, `useState` gives you an array containing two values:
1. The **state variable** (`index`) with the value you stored.
2. The **state setter function** (`setIndex`) which can update the state variable and trigger React to render the component again.

The convention is to name this pair `const [something, setSomething]`.

### How does React know which state to return?

You may have noticed that the `useState` call does not receive any information about *which* state variable it refers to. There is no "identifier" that is passed to `useState`, so how does it know which of the state variables to return? The answer is that Hooks **rely on a stable call order on every render of the same component.** This works well in practice because of the rule ("only call Hooks at the top level"). Internally, React holds an array of state pairs for every component, and it maintains the current pair index which is set to `0` before rendering. Each time you call `useState`, React gives you the next state pair and increments the index.

---

## Giving a component multiple state variables

You can have as many state variables of as many types as you like in one component:

```jsx
const [index, setIndex] = useState(0);
const [showMore, setShowMore] = useState(false);
```

It is a good idea to have multiple state variables if their state is unrelated. But if you find that you often change two state variables together, it might be easier to combine them into one. For example, if you have a form with many fields, it's more convenient to have a single state variable that holds an object than state variable per field.

---

## State is isolated and private

State is **local to a component instance** on the screen. In other words, if you render the same component twice, each copy will have completely isolated state! Changing one of them will not affect the other.

This is what makes state different from regular variables that you might declare at the top of your module. State is not tied to a particular function call or a place in the code, but it's "local" to the specific place on the screen. If you render two `<Gallery />` components, their states are stored separately.

Also notice how the `Page` component doesn't "know" anything about the `Gallery` state or even whether it has any. Unlike props, **state is fully private to the component declaring it.** The parent component can't change it. This lets you add state to any component or remove it without impacting the rest of the components. If you wanted both galleries to keep their states "in sync", you'd need to *lift state up* by moving state out of the child components and into their closest shared parent.

---

## Recap
- Use a state variable when a component needs to "remember" some information between renders.
- State variables are declared by calling the `useState` Hook.
- Hooks are special functions that start with `use`. They let you "hook into" React features like state.
- Hooks might remind you of imports: they need to be called unconditionally. Calling Hooks, including `useState`, is only valid at the top level of a component or another Hook.
- The `useState` Hook returns a pair of values: the current state and the function to update it.
- You can have more than one state variable. Internally, React matches them up by their order.
- State is private to the component. If you render it in two places, each copy gets its own state.

**Next:** [Render and Commit](../render-and-commit/).
