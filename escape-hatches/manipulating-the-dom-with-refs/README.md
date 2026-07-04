# Manipulating the DOM with Refs

> Source: https://react.dev/learn/manipulating-the-dom-with-refs · React 19.2

React automatically updates the [DOM](https://developer.mozilla.org/docs/Web/API/Document_Object_Model) to match your render output, so your components won't often need to manipulate it. However, sometimes you might need access to the DOM elements managed by React — for example, to focus a node, scroll to it, or measure its size and position. There is no built-in way to do those things in React, so you will need a **ref** to the DOM node.

## What you'll learn
- How to access a DOM node managed by React with the `ref` attribute
- How the `ref` JSX attribute relates to the `useRef` Hook
- How to access another component's DOM node
- In which cases it's safe to modify the DOM managed by React

---

## Getting a ref to the node

To access a DOM node managed by React, first, import the `useRef` Hook:

```jsx
import { useRef } from 'react';
```

Then, use it to declare a ref inside your component:

```jsx
const myRef = useRef(null);
```

Finally, pass your ref as the `ref` attribute to the JSX tag for which you want to get the DOM node:

```jsx
<div ref={myRef}>
```

The `useRef` Hook returns an object with a single property called `current`. Initially, `myRef.current` will be `null`. When React creates a DOM node for this `<div>`, React will put a reference to this node into `myRef.current`. You can then access this DOM node from your event handlers and use the built-in browser APIs defined on it:

```jsx
myRef.current.scrollIntoView();
```

### Example: focusing a text input

Here, clicking the button will focus the input:

```jsx
import { useRef } from 'react';

export default function Form() {
  const inputRef = useRef(null);

  function handleClick() {
    inputRef.current.focus();
  }

  return (
    <>
      <input ref={inputRef} />
      <button onClick={handleClick}>
        Focus the input
      </button>
    </>
  );
}
```

To implement this:
1. Declare `inputRef` with the `useRef` Hook.
2. Pass it as `<input ref={inputRef}>`. This tells React to **put this `<input>`'s DOM node into `inputRef.current`.**
3. In the `handleClick` function, read the input DOM node from `inputRef.current` and call `focus()` on it with `inputRef.current.focus()`.
4. Pass the `handleClick` event handler to the `<button>` with `onClick`.

---

## Example: scrolling to an element

You can have more than a single ref in a component. In this example, there is a carousel of three images. Each button centers an image by calling the browser [`scrollIntoView()`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView) method on the corresponding DOM node. When you have many refs, you don't need to declare a separate ref for every list item. Instead, you can use a ref callback (or store nodes in a Map) to keep track of the DOM nodes.

### How to manage a list of refs using a ref callback

Sometimes you might need a ref to each item in the list, and you don't know how many you will have. Instead of `useRef` per item, you can pass a **function to the `ref` attribute**. This is called a **`ref` callback**. React will call your ref callback with the DOM node when it's time to set the ref, and with `null` when it's time to clear it. This lets you maintain your own array or a Map of DOM nodes:

```jsx
<li
  key={cat.id}
  ref={(node) => {
    const map = getMap();
    map.set(cat.id, node);
    return () => {
      map.delete(cat.id); // cleanup function (React 19+)
    };
  }}
>
```

In React 19, the ref callback can return a cleanup function that runs when the element is removed.

---

## Accessing another component's DOM nodes

When you put a ref on a built-in component that outputs a browser element like `<input />`, React will set that ref's `current` property to the corresponding DOM node.

However, you can also pass refs to your **own** components. From React 19 onward, `ref` is a regular prop for function components, so you can accept it directly and forward it to a DOM node:

```jsx
function MyInput({ ref, ...props }) {
  return <input ref={ref} {...props} />;
}

export default function Form() {
  const inputRef = useRef(null);
  return (
    <>
      <MyInput ref={inputRef} />
      <button onClick={() => inputRef.current.focus()}>Focus</button>
    </>
  );
}
```

> **React 19 change:** You can now pass `ref` directly as a prop. The older `forwardRef` API is no longer needed for new code and is being deprecated. In React 18 and below, you would wrap the component: `const MyInput = forwardRef((props, ref) => <input ref={ref} {...props} />);`.

### Exposing a subset of the API with an imperative handle

In the above example, `MyInput` exposes the original DOM input element. This lets the parent component call `focus()` on it. However, this also lets the parent component do something else — for example, change its CSS styles. In uncommon cases, you may want to restrict the exposed functionality. You can do that with `useImperativeHandle`:

```jsx
import { useRef, useImperativeHandle } from 'react';

function MyInput({ ref, ...props }) {
  const realInputRef = useRef(null);
  useImperativeHandle(ref, () => ({
    // Only expose focus, and nothing else
    focus() {
      realInputRef.current.focus();
    },
  }));
  return <input ref={realInputRef} {...props} />;
}
```

Now, `inputRef.current` inside the parent will only have the `focus` method. In this case, the ref "handle" is not the DOM node, but the custom object you create inside the `useImperativeHandle` call.

---

## When React attaches the refs

In React, every update is split into [two phases](../../adding-interactivity/render-and-commit/):
- **During render,** React calls your components to figure out what should be on the screen.
- **During commit,** React applies changes to the DOM.

In general, you [don't want to access refs during rendering](../referencing-values-with-refs/). That goes for refs holding DOM nodes as well. During the first render, the DOM nodes have not yet been created, so `ref.current` will be `null`. And during the rendering of updates, the DOM nodes haven't been updated yet. So it's too early to read them.

**React sets `ref.current` during the commit.** Before updating the DOM, React sets the affected `ref.current` values to `null`. After updating the DOM, React immediately sets them to the corresponding DOM nodes. **Usually, you will access refs from event handlers.** If you want to do something with a ref, but there is no particular event to do it in, you might need an Effect.

### Flushing state updates synchronously with `flushSync`

Consider code that adds a new todo and scrolls the screen down to the last child of the list. Notice how, for some reason, it always scrolls to the todo that was *just before* the last added one. The issue is that the DOM state update and the scroll are unsynchronized — the state update is queued, but the DOM hasn't updated yet when you try to scroll. To fix this, you can force React to update ("flush") the DOM synchronously. To do this, import `flushSync` from `react-dom` and **wrap the state update** into a `flushSync` call:

```jsx
import { flushSync } from 'react-dom';

flushSync(() => {
  setTodos([...todos, newTodo]);
});
listRef.current.lastChild.scrollIntoView();
```

This will instruct React to update the DOM synchronously right after the code wrapped in `flushSync` executes. As a result, the last todo will already be in the DOM by the time you try to scroll to it.

---

## Best practices for DOM manipulation with refs

Refs are an escape hatch. You should only use them when you have to "step outside React". Common examples of this include managing focus, scroll position, or calling browser APIs that React does not expose.

If you stick to non-destructive actions like focusing and scrolling, you shouldn't encounter any problems. However, **if you try to modify the DOM manually, you can risk conflicting with the changes React is making.** Avoid changing DOM nodes managed by React. Modifying, adding children to, or removing children from elements that are managed by React can lead to inconsistent visual results or crashes.

However, this doesn't mean that you can't do it at all. It requires caution. **You can safely modify parts of the DOM that React has *no reason* to update.** For example, if some `<div>` is always empty in the JSX, React won't have a reason to touch its children list. Therefore, it is safe to manually add or remove elements there.

---

## Recap
- Refs are a generic concept, but most often you'll use them to hold DOM elements.
- You instruct React to put a DOM node into `myRef.current` by passing `<div ref={myRef}>`.
- Usually, you will use refs for non-destructive actions like focusing, scrolling, or measuring DOM elements.
- A component doesn't expose its DOM nodes by default. In React 19, pass `ref` as a normal prop to expose a DOM node (no `forwardRef` needed).
- Avoid changing DOM nodes managed by React.
- If you do modify DOM nodes managed by React, modify parts that React has no reason to update.

**Next:** [Synchronizing with Effects](../synchronizing-with-effects/).
