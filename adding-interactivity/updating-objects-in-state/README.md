# Updating Objects in State

> Source: https://react.dev/learn/updating-objects-in-state · React 19.2

State can hold any kind of JavaScript value, including objects. But you shouldn't change objects that you hold in the React state directly. Instead, when you want to update an object, you need to create a new one (or make a copy of an existing one), and then set the state to use that copy.

## What you'll learn
- How to correctly update an object in React state
- How to update a nested object without mutating it
- What immutability is, and how not to break it
- How to make object copying less repetitive with the spread syntax

---

## What's a mutation?

You can store any kind of JavaScript value in state:

```jsx
const [x, setX] = useState(0);
```

So far you've been working with numbers, strings, and booleans. These kinds of JavaScript values are "immutable", meaning unchangeable or "read-only". You can trigger a re-render to *replace* a value:

```jsx
setX(5);
```

The `x` state changed from `0` to `5`, but the *number `0` itself* did not change. It's not possible to make any changes to the built-in primitive values like numbers, strings, and booleans in JavaScript.

Now consider an object in state:

```jsx
const [position, setPosition] = useState({ x: 0, y: 0 });
```

Technically, it is possible to change the contents of *the object itself*. **This is called a mutation:**

```jsx
position.x = 5; // 🔴 mutation!
```

However, although objects in React state are technically mutable, you should treat them **as if** they were immutable — like numbers, booleans, and strings. Instead of mutating them, you should always replace them.

---

## Treat state as read-only

In other words, you should treat any JavaScript object that you put into state as read-only.

This example holds an object in state to represent the current pointer position. The red dot is supposed to move when you touch or move the cursor over the preview area. But the dot stays in the initial position:

```jsx
onPointerMove={e => {
  position.x = e.clientX; // 🔴 mutating; React doesn't notice
  position.y = e.clientY;
}}
```

The problem is this code modifies the *existing* object assigned to state, but React has no idea that the object has changed. So React does not do anything in response. To actually [trigger a re-render](../render-and-commit/), **create a *new* object and pass it to the state setting function**:

```jsx
onPointerMove={e => {
  setPosition({
    x: e.clientX,
    y: e.clientY
  });
}}
```

With `setPosition`, you're telling React:
- Replace `position` with this new object.
- And render this component again.

### Why is mutating state not recommended?

- **Debugging:** If you use `console.log` and don't mutate state, your past logs won't get clobbered by more recent state changes.
- **Optimizations:** Common React optimization strategies rely on skipping work if previous props or state are the same as the next ones. If you never mutate state, it's very fast to check whether there were any changes.
- **New features:** New React features rely on state being treated like a snapshot. If you're mutating past versions of state, that may prevent you from using new features.
- **Requirement changes:** Some application features, like implementing Undo/Redo, showing a history of changes, or letting the user reset a form, are easier to do when nothing is mutated.
- **Simpler implementation:** React does not rely on mutation, so it does not need to do anything special with your objects.

---

## Copying objects with the spread syntax

Often, you will want to include *existing* data as a part of the new object you're creating. For example, you may want to update *only one* field in a form, but keep the previous values for all other fields. Rather than setting each field individually, use the `...` **object spread** syntax:

```jsx
setPerson({
  ...person,     // Copy the old fields
  firstName: e.target.value  // But override this one
});
```

Note that the `...` spread syntax is "shallow" — it only copies things one level deep. This makes it fast, but it also means that if you want to update a nested property, you'll have to use it more than once.

### Using a single event handler for multiple fields

You can use the `[` and `]` braces inside your object definition to specify a property with a **dynamic name**:

```jsx
function handleChange(e) {
  setPerson({
    ...person,
    [e.target.name]: e.target.value
  });
}
```

Here, `e.target.name` refers to the `name` property given to the `<input>` DOM element. One handler updates any field.

---

## Updating a nested object

Consider a nested object structure like this:

```jsx
const [person, setPerson] = useState({
  name: 'Niki de Saint Phalle',
  artwork: {
    title: 'Blue Nana',
    city: 'Hamburg',
  }
});
```

If you wanted to update `person.artwork.city`, mutation would be `person.artwork.city = 'New Delhi';` — but you know not to do that! You need to produce a new object with copies at each level:

```jsx
setPerson({
  ...person,               // Copy other fields
  artwork: {               // but replace the artwork
    ...person.artwork,     // with the same one
    city: 'New Delhi'      // but in New Delhi!
  }
});
```

> **Note:** Objects are not really nested. "Nesting" is a way to think about how objects behave. When you look at a nested object, you actually see two different objects pointing at each other. When updating nested state, you need to create copies from the point where you want to update, and all the way up to the top level.

---

## Write concise update logic with Immer

If your state is deeply nested, you might want to consider [flattening it](../../managing-state/choosing-the-state-structure/). But, if you don't want to change your state structure, you might prefer a shortcut to nested spreads. **Immer** is a popular library that lets you write convenient but mutating syntax and takes care of producing the copies for you:

```jsx
import { useImmer } from 'use-immer';

const [person, updatePerson] = useImmer({ /* ...nested state... */ });

updatePerson(draft => {
  draft.artwork.city = 'Lagos'; // "mutate" the draft — Immer produces a copy
});
```

The `draft` provided by Immer is a special type of object, called a **Proxy**, that "records" what you do with it. This is why you can mutate it freely as much as you like! Under the hood, Immer figures out which parts of the `draft` have been changed, and produces a completely new object that contains your edits.

To try Immer:
1. Run `npm install use-immer`.
2. Replace `import { useState } from 'react'` with `import { useImmer } from 'use-immer'`.

---

## Recap
- Treat all state in React as immutable.
- When you store objects in state, mutating them will not trigger renders and will change the state in previous render "snapshots".
- Instead of mutating an object, create a *new* version of it, and trigger a re-render by setting state to it.
- You can use the `{...obj, something: 'newValue'}` object spread syntax to create copies of objects.
- Spread syntax is shallow: it only copies one level deep.
- To update a nested object, you need to create copies all the way up from the place you're updating.
- To reduce repetitive copying code, use **Immer**.

**Next:** [Updating Arrays in State](../updating-arrays-in-state/).
