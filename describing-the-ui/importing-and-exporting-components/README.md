# Importing and Exporting Components

> Source: https://react.dev/learn/importing-and-exporting-components · React 19.2

The magic of components lies in their reusability: you can create components that are composed of other components. But as you nest more and more components, it often makes sense to start splitting them into different files. This lets you keep your files easy to scan and reuse components in more places.

## What you'll learn
- What a root component file is
- How to import and export a component
- When to use default and named imports and exports
- How to import and export multiple components from one file

---

## The root component file

In a simple app, all components might live in one file — often `App.js` (or `index.js` in some setups). This file is called the **root component file**. Depending on your setup, your root component could be in another file, and a framework may define per-route root components instead.

---

## Exporting and importing a component

To move a component to its own file:

### Step 1: Make a new file
Create `Gallery.js` to hold the `Gallery` component.

### Step 2: Export the component
Export it, using either a **default** or a **named** export:

```jsx
// Gallery.js
export default function Gallery() {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
    </section>
  );
}
```

### Step 3: Import it where it's used

```jsx
// App.js
import Gallery from './Gallery.js';

export default function App() {
  return <Gallery />;
}
```

> You may see imports written without the `.js` extension (`from './Gallery'`). Both work with React; the version with the extension is closer to how native ES Modules work.

---

## Default vs. named exports

There are two primary ways to export values with JavaScript: default exports and named exports. **A file can have no more than one default export, but it can have as many named exports as you like.**

| Syntax | Export statement | Import statement |
|--------|-----------------|------------------|
| **Default** | `export default function Button() {}` | `import Button from './Button.js';` |
| **Named** | `export function Button() {}` | `import { Button } from './Button.js';` |

- When you write a **default** import, you can put any name you want after `import`. In contrast, with **named** imports, the name has to match on both sides.
- **Convention:** People often use default exports if the file exports only one component, and named exports if it exports multiple components and values.

> **Pitfall:** To reduce confusion, teams often pick a convention: either always use default exports, or always use named exports for a given kind of file. Avoid giving a component a default export *and* a named export.

---

## Exporting and importing multiple components from the same file

What if you want to show just one `Profile` instead of a gallery? You can export the `Profile` component, too. But `Gallery.js` already has a *default* export, and you can't have two. You could create a new file with a default export, or add a **named export** for `Profile`:

```jsx
// Gallery.js
export function Profile() {   // named export
  return (
    <img src="https://i.imgur.com/QIrZWGIs.jpg" alt="Alan L. Hart" />
  );
}

export default function Gallery() {   // default export
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
    </section>
  );
}
```

Then import both from another file:

```jsx
// App.js
import Gallery from './Gallery.js';
import { Profile } from './Gallery.js';

export default function App() {
  return <Profile />;
}
```

Now you can render either `<Profile />` or `<Gallery />`.

---

## Recap
- A **root component file** holds the top of your component tree.
- Import and export components to split them across files.
- A file can have **one default export** and **many named exports**.
- Default imports can be renamed freely; named imports must match the exported name.
- Pick a consistent export convention for your project.

**Next:** [Writing Markup with JSX](../writing-markup-with-jsx/).
