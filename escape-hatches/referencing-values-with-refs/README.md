# Referencing Values with Refs

> Source: https://react.dev/learn/referencing-values-with-refs · React 19.2

When you want a component to "remember" some information, but you don't want that information to [trigger new renders](../../adding-interactivity/render-and-commit/), you can use a **ref**.

## What you'll learn
- How to add a ref to your component
- How to update a ref's value
- How refs are different from state
- How to use refs safely

---

## Adding a ref to your component

You can add a ref to your component by importing the `useRef` Hook from React:

```jsx
import { useRef } from 'react';
```

Inside your component, call the `useRef` Hook and pass the initial value that you want to reference as the only argument. For example, here is a ref to the value `0`:

```jsx
const ref = useRef(0);
```

`useRef` returns an object like this:

```jsx
{
  current: 0 // The value you passed to useRef
}
```

You can access the current value of that ref through the `ref.current` property. This value is intentionally mutable, meaning you can both read and write to it. It's like a secret pocket of your component that React doesn't track. (This is what makes it an "escape hatch" from React's one-way data flow.)

Here, a button will increment `ref.current` on every click:

```jsx
import { useRef } from 'react';

export default function Counter() {
  let ref = useRef(0);

  function handleClick() {
    ref.current = ref.current + 1;
    alert('You clicked ' + ref.current + ' times!');
  }

  return (
    <button onClick={handleClick}>
      Click me!
    </button>
  );
}
```

The ref points to a number, but, like [state](../../adding-interactivity/state-a-components-memory/), you could point to anything: a string, an object, or even a function. Unlike state, ref is a plain JavaScript object with the `current` property that you can read and modify.

Note that **the component doesn't re-render with every increment.** Like state, refs are retained by React between re-renders. However, setting state re-renders a component. Changing a ref does not!

---

## Example: building a stopwatch

Refs and state can be combined in a single component. For example, let's make a stopwatch that the user can start or stop by pressing a button. In order to display how much time has passed since the user pressed "Start", you will need to keep track of when the Start button was pressed and what the current time is. **This information is used for rendering, so you'll keep it in state.** When the user presses "Start", you'll use `setInterval` in order to update the time every 10 milliseconds. The interval ID, however, is not used for rendering, so you can keep it in a ref:

```jsx
import { useState, useRef } from 'react';

export default function Stopwatch() {
  const [startTime, setStartTime] = useState(null);
  const [now, setNow] = useState(null);
  const intervalRef = useRef(null);

  function handleStart() {
    setStartTime(Date.now());
    setNow(Date.now());

    clearInterval(intervalRef.current);
    intervalRef.current = setInterval(() => {
      setNow(Date.now());
    }, 10);
  }

  function handleStop() {
    clearInterval(intervalRef.current);
  }

  let secondsPassed = 0;
  if (startTime != null && now != null) {
    secondsPassed = (now - startTime) / 1000;
  }

  return (
    <>
      <h1>Time passed: {secondsPassed.toFixed(3)}</h1>
      <button onClick={handleStart}>Start</button>
      <button onClick={handleStop}>Stop</button>
    </>
  );
}
```

When a piece of information is used for rendering, keep it in state. When a piece of information is only needed by event handlers and changing it doesn't require a re-render, using a ref may be more efficient.

---

## Differences between refs and state

Perhaps you're thinking refs seem less "strict" than state — you can mutate them instead of always having to use a state setting function, for instance. But in most cases, you'll want to use state. Refs are an "escape hatch" you won't need often. Here's how they compare:

| refs | state |
|------|-------|
| `useRef(initialValue)` returns `{ current: initialValue }` | `useState(initialValue)` returns the current value of a state variable and a state setter function (`[value, setValue]`) |
| Doesn't trigger re-render when you change it. | Triggers re-render when you change it. |
| Mutable — you can modify and update `current`'s value outside of the rendering process. | "Immutable" — you must use the state setting function to modify state variables to queue a re-render. |
| You shouldn't read (or write) the `current` value during rendering. | You can read state at any time. However, each render has its own [snapshot](../../adding-interactivity/state-as-a-snapshot/) of state which does not change. |

Here is a counter button that's implemented with **state**. Since the count value is displayed, it makes sense to use a state value for it. When the counter's value is set with `setCount()`, React re-renders the component and the screen updates to reflect the new count.

If you tried to implement this with a ref, React would never re-render the component, so you'd never see the count change! This is why displaying a value in this example requires *state*.

> **Deep dive — How does `useRef` work inside?** Although both `useState` and `useRef` are provided by React, in principle `useRef` could be implemented *on top of* `useState`. You can imagine that inside of React, `useRef` is implemented like this:
> ```jsx
> function useRef(initialValue) {
>   const [ref] = useState({ current: initialValue });
>   return ref;
> }
> ```
> During the first render, `useRef` returns `{ current: initialValue }`. This object is stored by React, so during the next render the same object will be returned. Note how the state setter is unused in this example. It is unnecessary because `useRef` always needs to return the same object!

---

## When to use refs

Typically, you will use a ref when your component needs to "step outside" React and communicate with external APIs — often a browser API that won't impact the appearance of the component. Here are a few of these rare situations:

- Storing [timeout IDs](https://developer.mozilla.org/docs/Web/API/setTimeout)
- Storing and manipulating [DOM elements](https://developer.mozilla.org/docs/Web/API/Element), which we cover on [the next page](../manipulating-the-dom-with-refs/)
- Storing other objects that aren't necessary to calculate the JSX

If your component needs to store some value, but it doesn't impact the rendering logic, choose refs.

---

## Best practices for refs

Following these principles will make your components more predictable:

- **Treat refs as an escape hatch.** Refs are useful when you work with external systems or browser APIs. If much of your application logic and data flow relies on refs, you might want to rethink your approach.
- **Don't read or write `ref.current` during rendering.** If some information is needed during rendering, use [state](../../adding-interactivity/state-a-components-memory/) instead. Since React doesn't know when `ref.current` changes, even reading it while rendering makes your component's behavior difficult to predict. (The only exception to this is code like `if (!ref.current) ref.current = new Thing()` which only sets the ref once during the first render.)

Limitations of React state don't apply to refs. For example, state acts like a [snapshot for every render](../../adding-interactivity/state-as-a-snapshot/) and [doesn't update synchronously](../../adding-interactivity/queueing-a-series-of-state-updates/). But when you mutate the current value of a ref, it changes immediately:

```jsx
ref.current = 5;
console.log(ref.current); // 5
```

This is because **the ref itself is a regular JavaScript object,** and so it behaves like one. You also don't need to worry about [avoiding mutation](../../adding-interactivity/updating-objects-in-state/) when you work with a ref. As long as the object you're mutating isn't used for rendering, React doesn't care what you do with the ref or its contents.

---

## Refs and the DOM

You can point a ref to any value. However, the most common use case for a ref is to access a DOM element. For example, this is handy if you want to focus an input programmatically. When you pass a ref to a `ref` attribute in JSX, like `<div ref={myRef}>`, React will put the corresponding DOM element into `myRef.current`. Once the element is removed from the DOM, React will update `myRef.current` to be `null`. You can read more about this in [Manipulating the DOM with Refs](../manipulating-the-dom-with-refs/).

---

## Recap
- Refs are an escape hatch to hold onto values that aren't used for rendering. You won't need them often.
- A ref is a plain JavaScript object with a single property called `current`, which you can read or set.
- You can ask React to give you a ref by calling the `useRef` Hook.
- Like state, refs let you retain information between re-renders of a component.
- Unlike state, setting the ref's `current` value does not trigger a re-render.
- Don't read or write `ref.current` during rendering. This makes your component hard to predict.

**Next:** [Manipulating the DOM with Refs](../manipulating-the-dom-with-refs/).
