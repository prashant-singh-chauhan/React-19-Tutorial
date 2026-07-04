# Preserving and Resetting State

> Source: https://react.dev/learn/preserving-and-resetting-state · React 19.2

State is isolated between components. React keeps track of which state belongs to which component based on their place in the UI tree. You can control when to preserve state and when to reset it between re-renders.

## What you'll learn
- When React chooses to preserve or reset the state
- How to force React to reset a component's state
- How keys and types affect whether the state is preserved

---

## State is tied to a position in the render tree

React builds render trees for the component structure in your UI. When you give a component state, you might think the state "lives" inside the component. But the state is actually held inside React. **React associates each piece of state it's holding with the correct component by where that component sits in the render tree.**

Consider two `<Counter />` components rendered side by side. Even though they use the same code, they are two *separate* counters, each with its own independent `score` and `hover` state. React keeps their state separate because they're rendered at *different positions* in the tree.

**In React, each component on the screen has fully isolated state.** For example, if you render two `Counter` components side by side, each of them will get its own, independent, `score` and `hover` states.

React will keep the state around for as long as you render the same component **at the same position in the tree.** To see this, increment both counters, then remove the second component by unchecking a checkbox, and then add it back by ticking it again. Notice how the second counter's state resets to `0` — React destroyed the component and its state when it stopped being rendered.

**React preserves a component's state for as long as it's being rendered at its position in the UI tree.** If it gets removed, or a *different* component gets rendered at the same position, React discards its state.

---

## Same component at the same position preserves state

Consider this example:

```jsx
{isFancy ? (
  <Counter isFancy={true} />
) : (
  <Counter isFancy={false} />
)}
```

When you tick or clear the checkbox, the counter state does *not* get reset. Whether `isFancy` is `true` or `false`, you always have a `<Counter />` as the first child of the `div` returned from the root `App` component. **It's the same component at the same position, so from React's perspective, it's the same counter.**

> **Pitfall:** Remember that **it's the position in the UI tree — not in the JSX markup — that matters to React!** If you write two `return`s with different markup but the same component in the same position, React still considers it the same component and preserves state. Also, React doesn't know where in your function you put the conditions. All it sees is the tree you return.

---

## Different components at the same position reset state

In this example, ticking the checkbox will replace `<Counter>` with a `<p>`:

```jsx
{isPaused ? (
  <p>See you later!</p>
) : (
  <Counter />
)}
```

Here, you switch between *different* component types at the same position. Initially, the first child of the `<div>` contained a `Counter`. But when you swapped in a `p`, React removed the `Counter` from the UI tree and destroyed its state. And when you swap back to the `Counter`, it starts fresh (`score` is `0`) and its state gets added to the DOM.

> **Rule:** React resets state when you render a different component at the same position. This also applies when you render a different component in the same spot — even a `<div>` around your `<Counter>` will reset its state, because the tree structure below it changes.

> **Pitfall:** This is why you should not nest component function definitions. Here, the `MyTextField` component function is defined *inside* `MyComponent`. Every time `MyComponent` re-renders, a *different* `MyTextField` function is created, so React resets all state below. **Always declare component functions at the top level, and don't nest their definitions.**

---

## Resetting state at the same position

By default, React preserves state of a component while it stays at the same position. Usually, this is exactly what you want. But sometimes, you may want to reset a component's state. Consider an app that lets two players keep track of their scores during each turn. There are two ways to reset state when switching between them:

### Option 1: Rendering a component in different positions

If you want these two `Counter`s to be independent, you can render them in two different positions:

```jsx
{isPlayerA &&
  <Counter person="Taylor" />
}
{!isPlayerA &&
  <Counter person="Sarah" />
}
```

Each `Counter`'s state gets destroyed each time it's removed from the DOM. This works when you only have a few independent components rendered in the same place.

### Option 2: Resetting state with a key

You can also use a **`key`** to reset a component's state. You might have seen keys when [rendering lists](../../describing-the-ui/rendering-lists/). But keys aren't just for lists! You can use keys to make React distinguish between any components. By default, React uses order within the parent ("first counter", "second counter") to discern between components. But keys let you tell React that this is not just a *first* counter, or a *second* counter, but a specific counter — for example, *Taylor's* counter.

```jsx
{isPlayerA ? (
  <Counter key="Taylor" person="Taylor" />
) : (
  <Counter key="Sarah" person="Sarah" />
)}
```

Switching between Taylor and Sarah does not preserve the state. **This is because you gave them different `key`s.** Specifying a `key` tells React to use the `key` itself as part of the position, instead of their order within the parent. This is why, even though you render them in the same place in JSX, React sees them as two different counters, and so they will never share state. Every time a counter appears on the screen, its state is created. Every time it is removed, its state is destroyed. Toggling between them resets their state over and over.

> **Note:** Remember that keys are not globally unique. They only specify the position *within the parent.*

---

## Resetting a form with a key

Resetting state with a key is particularly useful when dealing with forms. In a messaging app, the `Chat` component contains the text input state. When you select a *different* recipient, you'd want the message draft to reset. To reset the state when switching contacts, pass the contact's ID as the `key`:

```jsx
<Chat key={to.id} contact={to} />
```

When `to.id` changes, React will create the `Chat` component from scratch with all its state, and reset the input.

> **Deep dive — Preserving state for removed components:** In a real chat app, you'd probably want to recover the input state when the user selects the previous recipient again. There are a few ways to keep the state "alive" for a component that's no longer visible:
> - You could render *all* chats instead of just the current one, but hide all the others with CSS. This can get slow with many chats.
> - You could [lift the state up](../sharing-state-between-components/) and hold the pending message for each recipient in the parent component. This is the most common solution.
> - You might also use a different source in addition to React state — for example, keep the message draft in `localStorage`.

---

## Recap
- React keeps state for as long as the same component is rendered at the same position.
- State is not kept in JSX tags. It's associated with the tree position in which you put that JSX.
- You can force a subtree to reset its state by giving it a different key.
- Don't nest component definitions, or you'll reset state by accident.

**Next:** [Extracting State Logic into a Reducer](../extracting-state-logic-into-a-reducer/).
