# Sharing State Between Components

> Source: https://react.dev/learn/sharing-state-between-components · React 19.2

Sometimes, you want the state of two components to always change together. To do it, remove state from both of them, move it to their closest common parent, and then pass it down to them via props. This is known as **lifting state up**, and it's one of the most common things you will do writing React code.

## What you'll learn
- How to share state between components by lifting it up
- What are controlled and uncontrolled components

---

## Lifting state up by example

Consider an `Accordion` parent that renders two `Panel` components. Each `Panel` has an `isActive` state that determines whether its content is visible:

```jsx
function Panel({ title, children }) {
  const [isActive, setIsActive] = useState(false);
  return (
    <section className="panel">
      <h3>{title}</h3>
      {isActive ? (
        <p>{children}</p>
      ) : (
        <button onClick={() => setIsActive(true)}>Show</button>
      )}
    </section>
  );
}
```

Right now, each panel's `isActive` state is independent. Pressing one panel's button doesn't affect the other. But now suppose you want to change it so that **only one panel is expanded at any given time.** With that design, expanding the second panel should collapse the first one.

To coordinate these two panels, you need to "lift their state up" to a parent component in three steps:

### Step 1: Remove state from the child components

You will give control of the `Panel`'s `isActive` to its parent component. This means that the parent component will pass `isActive` to `Panel` as a prop instead. Start by **removing this line** from the `Panel` component:

```jsx
const [isActive, setIsActive] = useState(false); // ❌ remove this
```

And instead, add `isActive` to the `Panel`'s list of props:

```jsx
function Panel({ title, children, isActive }) {
```

Now the `Panel`'s parent component can *control* `isActive` by passing it down as a prop. Conversely, the `Panel` component now has *no control* over the value of `isActive` — it's now up to the parent component!

### Step 2: Pass hardcoded data from the common parent

To lift state up, you must locate the closest common parent component of *both* of the child components that you want to coordinate. In this example, it's the `Accordion` component. Since it's above both panels and can control their props, it will become the "source of truth" for which panel is currently active. Make the `Accordion` component pass a hardcoded value of `isActive` (for example, `true`) to both panels first, to verify wiring works.

### Step 3: Add state to the common parent

Lifting state up often changes the nature of what you're storing as state. In this case, only one panel should be active at a time. This means that the `Accordion` common parent component needs to keep track of *which* panel is the active one. Instead of a `boolean` value, it could use a number as the index of the active `Panel` for the state variable:

```jsx
import { useState } from 'react';

export default function Accordion() {
  const [activeIndex, setActiveIndex] = useState(0);
  return (
    <>
      <h2>Almaty, Kazakhstan</h2>
      <Panel
        title="About"
        isActive={activeIndex === 0}
        onShow={() => setActiveIndex(0)}
      >
        With a population of about 2 million, Almaty is Kazakhstan's largest city.
      </Panel>
      <Panel
        title="Etymology"
        isActive={activeIndex === 1}
        onShow={() => setActiveIndex(1)}
      >
        The name comes from <span lang="kk-KZ">алма</span>, the Kazakh word for "apple".
      </Panel>
    </>
  );
}

function Panel({ title, children, isActive, onShow }) {
  return (
    <section className="panel">
      <h3>{title}</h3>
      {isActive ? (
        <p>{children}</p>
      ) : (
        <button onClick={onShow}>Show</button>
      )}
    </section>
  );
}
```

The `Accordion` component holds the active index in state and passes down `isActive` (a boolean derived from `activeIndex`) and an `onShow` callback. When either panel's button is clicked, it calls `onShow`, which updates the shared state in the parent — collapsing the other panel.

> **Deep dive — A single source of truth for each state:** In a React application, many components will have their own state. Some state may "live" close to the leaf components (components at the bottom of the tree) like inputs. Other state may "live" closer to the top of the app. For each unique piece of state, you will choose the component that "owns" it. This principle is also known as having a **"single source of truth"**. It doesn't mean that all state lives in one place — but that for *each* piece of state, there is a *specific* component that holds that piece of information. Instead of duplicating shared state between components, lift it up to their common shared parent, and pass it down to the children that need it.

---

## Controlled and uncontrolled components

It is common to call a component with some local state "uncontrolled". For example, the original `Panel` component with an `isActive` state variable is uncontrolled because its parent cannot influence whether the panel is active or not.

In contrast, you might say a component is "controlled" when the important information in it is driven by props rather than its own local state. This lets the parent component fully specify its behavior. The final `Panel` component with the `isActive` prop is controlled by the `Accordion` component.

- **Uncontrolled components** are easier to use within their parents because they require less configuration. But they're less flexible when you want to coordinate them together.
- **Controlled components** are maximally flexible, but they require the parent components to fully configure them with props.

In practice, "controlled" and "uncontrolled" aren't strict technical terms — each component usually has some mix of both local state and props. When writing a component, consider which information in it should be controlled (via props), and which information should be uncontrolled (via state). But you can always change your mind and refactor later.

---

## Recap
- When you want to coordinate two components, move their state to their common parent.
- Then pass the information down through props from their common parent.
- Finally, pass the event handlers down so that the children can change the parent's state.
- It's useful to consider components as "controlled" (driven by props) or "uncontrolled" (driven by state).

**Next:** [Preserving and Resetting State](../preserving-and-resetting-state/).
