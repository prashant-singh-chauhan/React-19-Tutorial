# Queueing a Series of State Updates

> Source: https://react.dev/learn/queueing-a-series-of-state-updates · React 19.2

Setting a state variable will queue another render. But sometimes you might want to perform multiple operations on the value before queueing the next render. To do this, it helps to understand how React batches state updates.

## What you'll learn
- What "batching" is and how React uses it to process multiple state updates
- How to apply several updates to the same state variable in a row

---

## React batches state updates

You might expect that clicking the "+3" button will increment the counter three times because it calls `setNumber(number + 1)` three times:

```jsx
<button onClick={() => {
  setNumber(number + 1);
  setNumber(number + 1);
  setNumber(number + 1);
}}>+3</button>
```

However, as you recall from [State as a Snapshot](../state-as-a-snapshot/), each render's state values are fixed, so the value of `number` inside the first render's event handler is always `0`, no matter how many times you call `setNumber(1)`.

But there is one other factor at play here. **React waits until *all* code in the event handlers has run before processing your state updates.** This is why the re-render only happens *after* all these `setNumber()` calls.

This might remind you of a waiter taking an order at the restaurant. A waiter doesn't run to the kitchen at the mention of your first dish! Instead, they let you finish your order, let you make changes to it, and even take orders from other people at the table.

This lets you update multiple state variables — even from multiple components — without triggering too many [re-renders](../render-and-commit/). But this also means that the UI won't be updated until *after* your event handler, and any code in it, completes. This behavior, also known as **batching**, makes your React app run much faster. It also avoids dealing with confusing "half-finished" renders where only some of the variables have been updated.

**React does not batch across *multiple* intentional events like clicks** — each click is handled separately. Rest assured that React only does batching when it's generally safe to do. This ensures that, for example, if the first button click disables a form, the second click would not submit it again.

---

## Updating the same state multiple times before the next render

It is an uncommon use case, but if you would like to update the same state variable multiple times before the next render, instead of passing the *next state value* like `setNumber(number + 1)`, you can pass a *function* that calculates the next state based on the previous one in the queue, like `setNumber(n => n + 1)`. It is a way to tell React to **"do something with the state value"** instead of just replacing it.

```jsx
<button onClick={() => {
  setNumber(n => n + 1);
  setNumber(n => n + 1);
  setNumber(n => n + 1);
}}>+3</button>
```

Now clicking increments by **3**! Here, `n => n + 1` is called an **updater function**. When you pass it to a state setter:
1. React queues this function to be processed after all the other code in the event handler has run.
2. During the next render, React goes through the queue and gives you the final updated state.

### How React processes the queue

| queued update | `n` | returns |
|---------------|-----|---------|
| `n => n + 1`  | `0` | `0 + 1 = 1` |
| `n => n + 1`  | `1` | `1 + 1 = 2` |
| `n => n + 1`  | `2` | `2 + 1 = 3` |

React stores `3` as the final result and returns it from `useState`.

---

## What happens if you update state after replacing it

What about this event handler? What do you think `number` will be in the next render?

```jsx
<button onClick={() => {
  setNumber(number + 5);
  setNumber(n => n + 1);
}}>
```

Here's what this event handler tells React to do:
1. `setNumber(number + 5)`: `number` is `0`, so `setNumber(0 + 5)`. React adds *"replace with `5`"* to its queue.
2. `setNumber(n => n + 1)`: `n => n + 1` is an updater function. React adds *that function* to its queue.

| queued update | `n` | returns |
|---------------|-----|---------|
| "replace with `5`" | `0` (unused) | `5` |
| `n => n + 1` | `5` | `5 + 1 = 6` |

The final result is **`6`**.

### And if you replace state after updating it?

```jsx
<button onClick={() => {
  setNumber(number + 5); // replace with 5
  setNumber(n => n + 1); // 5 + 1 = 6
  setNumber(42);         // replace with 42
}}>
```

| queued update | `n` | returns |
|---------------|-----|---------|
| "replace with `5`" | `0` (unused) | `5` |
| `n => n + 1` | `5` | `6` |
| "replace with `42`" | `6` (unused) | `42` |

The final result is **`42`**. To summarize, here's how you can think of what you're passing to the `setNumber` state setter:
- **An updater function** (e.g. `n => n + 1`) gets added to the queue.
- **Any other value** (e.g. number `5`) adds "replace with `5`" to the queue, ignoring what's already queued.

---

## Naming conventions

It's common to name the updater function argument by the first letters of the corresponding state variable:

```jsx
setEnabled(e => !e);
setLastName(ln => ln.reverse());
setFriendCount(fc => fc * 2);
```

If you prefer more verbose code, another common convention is to repeat the full state variable name, like `setEnabled(enabled => !enabled)`, or to use a prefix like `setEnabled(prevEnabled => !prevEnabled)`.

---

## Recap
- Setting state does not change the variable in the existing render, but it requests a new render.
- React processes state updates after event handlers have finished running. This is called **batching**.
- To update some state multiple times in one event, you can use the `setNumber(n => n + 1)` **updater function**.

**Next:** [Updating Objects in State](../updating-objects-in-state/).
