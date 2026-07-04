# Responding to Events

> Source: https://react.dev/learn/responding-to-events · React 19.2

React lets you add **event handlers** to your JSX. Event handlers are your own functions that will be triggered in response to interactions like clicking, hovering, focusing form inputs, and so on.

## What you'll learn
- Different ways to write an event handler
- How to pass event handling logic from a parent component
- How events propagate and how to stop them

---

## Adding event handlers

To add an event handler, you will first define a function and then pass it as a prop to the appropriate JSX tag:

```jsx
export default function Button() {
  function handleClick() {
    alert('You clicked me!');
  }

  return (
    <button onClick={handleClick}>
      Click me
    </button>
  );
}
```

By convention, event handler functions are named `handle` followed by the event name, like `handleClick`, `handleMouseEnter`, etc.

You can also define an event handler inline in the JSX:

```jsx
<button onClick={function handleClick() { alert('You clicked me!'); }}>
```

Or, more concisely, using an arrow function:

```jsx
<button onClick={() => { alert('You clicked me!'); }}>
```

All of these styles are equivalent. Inline handlers are convenient for short functions.

### Pitfall: pass a function, don't call it

Functions passed to event handlers must be **passed, not called**:

| ✅ Passing a function (correct) | 🔴 Calling a function (incorrect) |
|---|---|
| `<button onClick={handleClick}>` | `<button onClick={handleClick()}>` |
| `<button onClick={() => alert('...')}>` | `<button onClick={alert('...')}>` |

In the correct examples, `handleClick` is passed as an `onClick` event handler. This tells React to remember it and only call your function when the user clicks. In the incorrect examples, the `handleClick()` fires the function *immediately during rendering*, because JavaScript runs the code inside the JSX `{ }` right away.

---

## Reading props in event handlers

Because event handlers are declared inside of a component, they have access to the component's props:

```jsx
function AlertButton({ message, children }) {
  return (
    <button onClick={() => alert(message)}>
      {children}
    </button>
  );
}
```

---

## Passing event handlers as props

Often you'll want the parent component to specify a child's event handler. Pass a prop the component receives from its parent as the event handler:

```jsx
function Button({ onClick, children }) {
  return (
    <button onClick={onClick}>
      {children}
    </button>
  );
}

function PlayButton({ movieName }) {
  function handlePlayClick() {
    alert(`Playing ${movieName}!`);
  }
  return (
    <Button onClick={handlePlayClick}>
      Play "{movieName}"
    </Button>
  );
}
```

### Naming event handler props

Built-in components like `<button>` and `<div>` only support browser event names like `onClick`. However, when you're building your own components, you can name their event handler props any way that you like. **By convention, event handler props should start with `on`, followed by a capital letter** — e.g. `onSmash`, `onPlayMovie`, `onUploadImage`.

---

## Event propagation

Event handlers will also catch events from any children your component might have. We say that an event "bubbles" or "propagates" up the tree: it starts with where the event happened, and then goes up the tree.

```jsx
<div onClick={() => alert('You clicked on the toolbar!')}>
  <button onClick={() => alert('Playing!')}>Play Movie</button>
  <button onClick={() => alert('Uploading!')}>Upload Image</button>
</div>
```

If you click on either button, its own `onClick` will run first, followed by the parent `<div>`'s `onClick`. So two messages will appear.

> **Pitfall:** All events propagate in React except `onScroll`, which only works on the JSX tag you attach it to.

### Stopping propagation

Event handlers receive an **event object** as their only argument. By convention, it's usually called `e` (event). You can use it to read information about the event and to **stop propagation**. Call `e.stopPropagation()`:

```jsx
function Button({ onClick, children }) {
  return (
    <button onClick={e => {
      e.stopPropagation();
      onClick();
    }}>
      {children}
    </button>
  );
}
```

When you click the button, the button's `onClick` runs, but the parent `<div>`'s handler does not.

### Preventing default behavior

Some browser events have default behavior associated with them. For example, a `<form>` submit event, which happens when a button inside of it is clicked, will reload the whole page by default. You can call `e.preventDefault()` on the event object to stop this from happening:

```jsx
<form onSubmit={e => {
  e.preventDefault();
  alert('Submitting!');
}}>
```

Don't confuse `e.stopPropagation()` (stops handlers on parent tags from firing) with `e.preventDefault()` (prevents the default browser behavior).

---

## Can event handlers have side effects?

Absolutely! Event handlers are the best place for side effects. Unlike rendering functions, event handlers **don't need to be pure**, so it's a great place to *change* something — for example, change an input's value in response to typing, or change a list in response to a button press. But to change some information, you first need some way to store it. In React, this is done by using state, a component's memory.

---

## Recap
- You can handle events by passing a function as a prop to an element like `<button>`.
- Event handlers must be **passed, not called**! `onClick={handleClick}`, not `onClick={handleClick()}`.
- You can define an event handler function separately or inline.
- Event handlers are defined inside a component, so they can access props.
- You can declare an event handler in a parent and pass it as a prop to a child.
- You can define your own event handler props with application-specific names.
- Events propagate upwards. Call `e.stopPropagation()` on the first argument to prevent that.
- Events may have unwanted default browser behavior. Call `e.preventDefault()` to prevent that.
- Explicitly calling an event handler prop from a child handler is a good alternative to propagation.

**Next:** [State: A Component's Memory](../state-a-components-memory/).
