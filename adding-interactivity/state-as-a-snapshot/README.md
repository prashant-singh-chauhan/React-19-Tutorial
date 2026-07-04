# State as a Snapshot

> Source: https://react.dev/learn/state-as-a-snapshot · React 19.2

State variables might look like regular JavaScript variables that you can read and write to. However, state behaves more like a **snapshot**. Setting it does not change the state variable you already have, but instead triggers a re-render.

## What you'll learn
- How setting state triggers re-renders
- When and how state updates
- Why state does not update immediately after you set it
- How event handlers access a "snapshot" of the state

---

## Setting state triggers renders

You might think of your user interface as changing directly in response to a user event like a click. In React, it works a little differently from this mental model. Setting state **requests a re-render** from React. This means that for an interface to react to the event, you need to *update the state*.

---

## Rendering takes a snapshot in time

"Rendering" means that React is calling your component, which is a function. The JSX you return from that function is like a snapshot of the UI in time. Its props, event handlers, and local variables were all calculated **using its state at the time of the render**.

Unlike a photograph or a movie frame, the UI "snapshot" you return is interactive. It includes logic like event handlers that specify what happens in response to inputs. React updates the screen to match this snapshot and connects the event handlers. As a result, pressing a button will trigger the click handler from your JSX.

When React re-renders a component:
1. React calls your function again.
2. Your function returns a new JSX snapshot.
3. React then updates the screen to match the snapshot your function returned.

As a component's memory, **state is not like a regular variable that disappears after your function returns. State actually "lives" in React itself** — as if on a shelf! — outside of your function. When React calls your component, it gives you a snapshot of the state for *that particular render*. Your component returns a snapshot of the UI with a fresh set of props and event handlers in its JSX, all calculated **using the state values from that render!**

---

## The classic example: `+3` that only adds `+1`

Here's a counter that looks like it should increment by 3, but only increments by 1:

```jsx
import { useState } from 'react';

export default function Counter() {
  const [number, setNumber] = useState(0);

  return (
    <>
      <h1>{number}</h1>
      <button onClick={() => {
        setNumber(number + 1);
        setNumber(number + 1);
        setNumber(number + 1);
      }}>+3</button>
    </>
  );
}
```

**It increments only once per click!** Setting state only changes it for the *next* render. During the first render, `number` was `0`. So in *that render's* `onClick` handler, the value of `number` is still `0` even after `setNumber(number + 1)` was called:

```jsx
// During a render where number is 0:
setNumber(0 + 1); // requests re-render with 1
setNumber(0 + 1); // requests re-render with 1
setNumber(0 + 1); // requests re-render with 1
```

Even though you called `setNumber(number + 1)` three times, in *this render's* event handler `number` is always `0`, so you set the state to `1` three times. This is why, after your event handler completes, React re-renders the component with `number` equal to `1` rather than `3`.

**A state variable's value never changes within a render**, even if its event handler's code is asynchronous.

---

## State over time

You can even "predict" what an alert will show. Consider:

```jsx
<button onClick={() => {
  setNumber(number + 5);
  alert(number);
}}>
```

If `number` starts at `0`, this alerts **`0`** — not `5`! The `alert` reads the `number` variable from the snapshot of *this* render, which is `0`, before the re-render happens.

What about a delayed alert?

```jsx
<button onClick={() => {
  setNumber(number + 5);
  setTimeout(() => {
    alert(number);
  }, 3000);
}}>
```

Even though you click, wait, and then see the alert 3 seconds later, it still alerts **`0`**. The state stored in React may have changed by the time the alert runs, but it was scheduled using a snapshot of the state at the time the user interacted with it. **A state variable's value never changes within a render, even if its event handler's code is asynchronous.** By the time the `setTimeout` callback runs, `number` from that particular render is still `0`.

React keeps the state values "fixed" within one render's event handlers. You don't need to worry about whether the state has changed while the code is running.

---

## Recap
- Setting state requests a new render.
- React stores state outside of your component, as if on a shelf.
- When you call `useState`, React gives you a snapshot of the state *for that render*.
- Variables and event handlers don't "survive" re-renders. Every render has its own event handlers.
- Every render (and functions inside it) will always "see" the snapshot of the state that React gave to *that* render.
- You can mentally substitute state in event handlers, similarly to how you think about the rendered JSX.
- Event handlers created in the past have the state values from the render in which they were created.

**Next:** [Queueing a Series of State Updates](../queueing-a-series-of-state-updates/) — how to update the same state multiple times before the next render.
