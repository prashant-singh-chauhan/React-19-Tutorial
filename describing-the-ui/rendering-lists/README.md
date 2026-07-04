# Rendering Lists

> Source: https://react.dev/learn/rendering-lists · React 19.2

You will often want to display multiple similar components from a collection of data. You can use the JavaScript array methods to manipulate an array of data. On this page, you'll use `filter()` and `map()` with React to filter and transform your array of data into an array of components.

## What you'll learn
- How to render components from an array using JavaScript's `map()`
- How to render only specific components using JavaScript's `filter()`
- When and why to use React keys

---

## Rendering data from arrays

Say you have a list of content. To render it in React:

1. **Move** the data into an array.
2. **Map** the array members into a new array of JSX nodes.
3. **Return** the array from your component inside a `<ul>`.

```jsx
const people = [
  'Creola Katherine Johnson: mathematician',
  'Mario José Molina-Pasquel Henríquez: chemist',
  'Mohammad Abdus Salam: physicist',
];

export default function List() {
  const listItems = people.map(person =>
    <li>{person}</li>
  );
  return <ul>{listItems}</ul>;
}
```

Notice the component returns a `<ul>` with the `listItems` inside. This example will show a **console warning** about missing keys — we'll fix that below.

---

## Filtering arrays of items

If you want a way to only show people whose profession is `'chemist'`, you can use JavaScript's `filter()` method to return just those people.

```jsx
const people = [{
  id: 0, name: 'Creola Katherine Johnson', profession: 'mathematician',
}, {
  id: 1, name: 'Mario José Molina-Pasquel Henríquez', profession: 'chemist',
}];

export default function List() {
  const chemists = people.filter(person =>
    person.profession === 'chemist'
  );
  const listItems = chemists.map(person =>
    <li key={person.id}>
      <p>
        <b>{person.name}:</b>
        {' ' + person.profession + ' '}
      </p>
    </li>
  );
  return <ul>{listItems}</ul>;
}
```

> **Pitfall:** Arrow functions implicitly return the expression right after `=>`, so you don't need a `return` statement:
> ```jsx
> const listItems = chemists.map(person => <li>...</li>); // implicit return
> ```
> However, **you must write `return` explicitly if your `=>` is followed by a `{` curly brace!**
> ```jsx
> const listItems = chemists.map(person => {
>   return <li>...</li>;
> });
> ```

---

## Keeping list items in order with `key`

You need to give each array item a **`key`** — a string or a number that uniquely identifies it among other items in that array:

```jsx
<li key={person.id}>...</li>
```

> **Note:** JSX elements directly inside a `map()` call always need keys!

Keys tell React which array item each component corresponds to, so that it can match them up later. This becomes important if your array items can move (e.g. due to sorting), get inserted, or get deleted. A well-chosen key helps React infer what exactly has happened, and make the correct updates to the DOM tree.

### Where to get your key

Different sources of data provide different sources of keys:
- **Data from a database:** Use the database keys/IDs, which are unique by nature.
- **Locally generated data:** Use an incrementing counter, `crypto.randomUUID()`, or a package like `uuid` **when creating items** (not during render).

### Rules of keys
- **Keys must be unique among siblings.** However, it's okay to use the same keys for JSX nodes in *different* arrays.
- **Keys must not change** or that defeats their purpose! Don't generate them while rendering.

### Why does React need keys?
Imagine that files on your desktop didn't have names. Instead, you'd refer to them by their order — the first file, the second file, and so on. You could get used to it, but once you delete a file, it would get confusing. The second file would become the first file, the third file would be the second file, and so on. File names in a folder and JSX keys in an array serve a similar purpose. They let us uniquely identify an item between its siblings.

> **Pitfall:**
> - **Don't use the array index as a key** if the list can reorder — it causes subtle bugs with state and performance. Index is fine only when the list is static and never reordered.
> - **Don't generate keys on the fly**, e.g. with `key={Math.random()}`. This causes keys to never match up between renders, leading to all your components and DOM being recreated each time. It's slow and loses user input.
> - Note that your components won't receive `key` as a prop. It's only used as a hint by React itself. If your component needs an ID, you have to pass it as a separate prop: `<Profile key={id} userId={id} />`.

---

## Displaying several DOM nodes for each list item

What do you do when each item needs to render not one, but several DOM nodes? The short `<>...</>` Fragment syntax won't let you pass a key, so you need to either group them into a single `<div>`, or use the slightly longer and more explicit `<Fragment>` syntax:

```jsx
import { Fragment } from 'react';

const listItems = people.map(person =>
  <Fragment key={person.id}>
    <h1>{person.name}</h1>
    <p>{person.bio}</p>
  </Fragment>
);
```

Fragments disappear from the DOM, so this will produce a flat list of `<h1>`, `<p>`, `<h1>`, `<p>`, and so on.

---

## Recap
- How to move data out of components and into data structures like arrays and objects.
- How to generate sets of similar components with JavaScript's `map()`.
- How to create arrays of filtered items with JavaScript's `filter()`.
- Why and how to set a `key` on each component in a collection so React can keep track of each of them even if their position or data changes.

**Next:** [Keeping Components Pure](../keeping-components-pure/).
