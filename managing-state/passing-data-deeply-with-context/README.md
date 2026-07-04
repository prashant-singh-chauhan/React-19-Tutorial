# Passing Data Deeply with Context

> Source: https://react.dev/learn/passing-data-deeply-with-context · React 19.2

Usually, you will pass information from a parent component to a child component via props. But passing props can become verbose and inconvenient if you have to pass them through many components in the middle, or if many components in your app need the same information. **Context** lets the parent component make some information available to any component in the tree below it — no matter how deep — without passing it explicitly through props.

## What you'll learn
- What "prop drilling" is
- How to replace repetitive prop passing with context
- Common use cases for context
- Common alternatives to context

---

## The problem with passing props

Passing props is a great way to explicitly pipe data through your UI tree to the components that use it. But passing props can become verbose and inconvenient when you need to pass some prop deeply through the tree, or if many components need the same prop. The nearest common ancestor could be far removed from the components that need data, and [lifting state up](../sharing-state-between-components/) that high can lead to a situation called **"prop drilling"** — threading a prop through many intermediate components that don't use it themselves.

Wouldn't it be great if there were a way to "teleport" data to the components in the tree that need it without passing props? With React's context feature, there is!

---

## Context: an alternative to passing props

Context lets a parent component provide data to the entire tree below it. There are many uses for context. Here is one example. Consider a `Heading` component that accepts a `level` prop for its size:

```jsx
<Section>
  <Heading level={3}>About</Heading>
  <Heading level={3}>Photos</Heading>
  <Heading level={3}>Videos</Heading>
</Section>
```

You'd like the nearby headings within the same `Section` to always have the same size. Passing the `level` prop to each `<Heading>` separately is repetitive. It would be nice if you could pass the `level` prop to the `<Section>` component instead, and remove it from the `<Heading>`. But how can the `Heading` component know the level of its closest `Section`? **That would require some way for a child to "ask" for data from somewhere above in the tree.** You can't do it with props alone. This is where context comes into play. You will do it in three steps:

### Step 1: Create the context

First, you need to create the context. You'll need to export it from a file so that your components can use it:

```jsx
// LevelContext.js
import { createContext } from 'react';

export const LevelContext = createContext(1);
```

The only argument to `createContext` is the *default* value. Here, `1` refers to the biggest heading level, but you could pass any kind of value (even an object).

### Step 2: Use the context

Import the `useContext` Hook from React and your context in the component that needs the data:

```jsx
import { useContext } from 'react';
import { LevelContext } from './LevelContext.js';

export default function Heading({ children }) {
  const level = useContext(LevelContext);
  // ...
}
```

Now the `Heading` component reads the heading level from the context instead of a `level` prop. `useContext` tells React that the `Heading` component wants to read the `LevelContext`.

### Step 3: Provide the context

The `Section` component currently renders its children. **Wrap them with a context provider** to provide the `LevelContext` to them:

```jsx
import { LevelContext } from './LevelContext.js';

export default function Section({ level, children }) {
  return (
    <section className="section">
      <LevelContext value={level}>
        {children}
      </LevelContext>
    </section>
  );
}
```

This tells React: "if any component inside this `<Section>` asks for `LevelContext`, give them this `level`." The component will use the value of the nearest `<LevelContext>` provider in the UI tree above it.

> **React 19 note:** In React 19+ you can render `<LevelContext value={...}>` directly as the provider. In earlier versions you had to write `<LevelContext.Provider value={...}>`. Both still work, but `<LevelContext>` is now preferred.

The end result is the same as the original code, but you did not have to pass the `level` prop to each `Heading` component! Instead, it "figures out" its heading level by asking the closest `Section` above.

---

## Using and providing context from the same component

You can make each `Section` read the `level` from the section above it, and pass `level + 1` down automatically. This way, you wouldn't need to pass the `level` either to the `<Section>` or to the `<Heading>`:

```jsx
export default function Section({ children }) {
  const level = useContext(LevelContext);
  return (
    <section className="section">
      <LevelContext value={level + 1}>
        {children}
      </LevelContext>
    </section>
  );
}
```

Now both `Heading` and `Section` read the `LevelContext` to figure out how "deep" they are. And the `Section` wraps its children into the `LevelContext` to specify that anything inside of it is at a "deeper" level. Each `Section` increments the level for the section below.

> **Note:** This example uses heading levels because they show visually how nested components can override context. But context is useful for many other cases too. You can pass down any information needed by the entire subtree: the current color theme, the currently logged-in user, and so on.

---

## Context passes through intermediate components

You can insert as many components as you like between the component that provides context and the one that uses it. This includes both built-in components like `<div>` and components you might build yourself. **Context lets you write components that "adapt to their surroundings" and display themselves differently depending on *where* (or in other words, *in which context*) they are being rendered.**

How context works might remind you of CSS property inheritance. In CSS, you can specify `color: blue` for a `<div>`, and any DOM node inside of it, no matter how deep, will inherit that color unless some other DOM node in the middle overrides it with `color: green`. Similarly, in React, the only way to override some context coming from above is to wrap children into a context provider with a different value. Different React contexts don't override each other. Each context that you make with `createContext()` is completely separate from other ones, and ties together components using and providing *that particular* context.

---

## Before you use context

Context is very tempting to use! However, this also means it's too easy to overuse it. **Just because you need to pass some props several levels deep doesn't mean you should put that information into context.**

Here's a few alternatives you should consider before using context:

1. **Start by passing props.** If your components are not trivial, it's not unusual to pass a dozen props down through a dozen components. It may feel like a slog, but it makes it very clear which components use which data! The person maintaining your code will be glad you've made the data flow explicit with props.
2. **Extract components and pass JSX as `children` to them.** If you pass some data through many layers of intermediate components that don't use that data (and only pass it further down), this often means that you forgot to extract some components along the way. For example, maybe you pass data props like `posts` to visual components that don't use them directly, like `<Layout posts={posts} />`. Instead, make `Layout` take `children` as a prop, and render `<Layout><Posts posts={posts} /></Layout>`. This reduces the number of layers between the component specifying the data and the one that needs it.

If neither of these approaches works well for you, consider context.

---

## Use cases for context

- **Theming:** If your app lets the user change its appearance (e.g. dark mode), you can put a context provider at the top of your app, and use that context in components that need to adjust their visual look.
- **Current account:** Many components might need to know the currently logged in user. Putting it in context makes it convenient to read it anywhere in the tree. Some apps also let you operate multiple accounts at the same time. In those cases, it can be convenient to wrap a part of the UI into a nested provider with a different current account value.
- **Routing:** Most routing solutions use context internally to hold the current route. This is how every link "knows" whether it's active or not. If you build your own router, you might want to do it too.
- **Managing state:** As your app grows, you might end up with a lot of state closer to the top of your app. Many distant components below may want to change it. It is common to [use a reducer together with context](../scaling-up-with-reducer-and-context/) to manage complex state and pass it down to distant components without too much hassle.

Context is not limited to static values. If you pass a different value on the next render, React will update all the components reading it below! This is why context is often used in combination with state.

In general, if some information is needed by distant components in different parts of the tree, it's a good indication that context will help you.

---

## Recap
- Context lets a component provide some information to the entire tree below it.
- To pass context:
  1. Create and export it with `export const MyContext = createContext(defaultValue)`.
  2. Pass it to the `useContext(MyContext)` Hook to read it in any child component, no matter how deep.
  3. Wrap children into `<MyContext value={...}>` to provide it from a parent.
- Context passes through any components in the middle.
- Context lets you write components that "adapt to their surroundings".
- Before you use context, try passing props or passing JSX as `children`.

**Next:** [Scaling Up with Reducer and Context](../scaling-up-with-reducer-and-context/).
