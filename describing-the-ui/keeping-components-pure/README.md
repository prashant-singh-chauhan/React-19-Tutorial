# Keeping Components Pure

> Source: https://react.dev/learn/keeping-components-pure · React 19.2

Some JavaScript functions are *pure*. Pure functions only perform a calculation and nothing more. By strictly only writing your components as pure functions, you can avoid an entire class of baffling bugs and unpredictable behavior as your codebase grows.

## What you'll learn
- What purity is and how it helps you avoid bugs
- How to keep components pure by keeping changes out of the render phase
- How to use Strict Mode to find mistakes in your components

---

## Purity: Components as formulas

In computer science (and especially the world of functional programming), a **pure function** is a function with the following characteristics:

- **It minds its own business.** It does not change any objects or variables that existed before it was called.
- **Same inputs, same output.** Given the same inputs, a pure function should always return the same result.

You might already be familiar with one example of pure functions: formulas in math. Consider `y = 2x`. If `x = 2` then `y = 4`. Always. `x = 3` always gives `y = 6`.

**React assumes that every component you write is a pure function.** This means that React components you write must always return the same JSX given the same inputs:

```jsx
function Recipe({ drinkers }) {
  return (
    <ol>
      <li>Boil {drinkers} cups of water.</li>
      <li>Add {drinkers} spoons of tea and {0.5 * drinkers} spoons of spice.</li>
      <li>Add {0.5 * drinkers} cups of milk to boil and sugar to taste.</li>
    </ol>
  );
}
```

When you pass `drinkers={2}`, it will always return JSX containing `2 cups of water`. If you pass `drinkers={4}`, it will always return `4 cups of water`. Just like a math formula.

---

## Side effects: (un)intended consequences

React's rendering process must always be pure. Components should only *return* their JSX, and not *change* any objects or variables that existed before rendering — that would make them impure!

Here is a component that breaks this rule:

```jsx
let guest = 0;

function Cup() {
  // Bad: changing a preexisting variable!
  guest = guest + 1;
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default function TeaSet() {
  return (
    <>
      <Cup />
      <Cup />
      <Cup />
    </>
  );
}
```

This component is reading and writing a `guest` variable declared outside of it. This means that **calling this component multiple times will produce different JSX!** And what's more, if *other* components read `guest`, they will produce different JSX, too, depending on when they were rendered. That's not predictable.

You can fix this component by **passing `guest` as a prop instead**:

```jsx
function Cup({ guest }) {
  return <h2>Tea cup for guest #{guest}</h2>;
}

export default function TeaSet() {
  return (
    <>
      <Cup guest={1} />
      <Cup guest={2} />
      <Cup guest={3} />
    </>
  );
}
```

Now your component is pure, as the JSX it returns only depends on the `guest` prop.

---

## Detecting impure calculations with StrictMode

React offers a **"Strict Mode"** in which it calls each component's function twice during development. **By calling the component functions twice, Strict Mode helps find components that break these rules.**

In the pure version, calling twice doesn't affect the result. In the impure version, `guest` becomes `2, 4, 6` instead of `1, 2, 3` — clearly wrong. That's how you notice the bug.

Strict Mode has no effect in production, so it won't slow down the app for your users. To opt into Strict Mode, you can wrap your root component into `<React.StrictMode>`. Some frameworks do this by default.

---

## Local mutation: Your component's little secret

In the above example, the problem was that the component changed a *preexisting* variable while rendering. This is often called **"mutation"** to make it sound a bit scarier. Pure functions don't mutate variables outside of the function's scope or objects that were created before the call — that makes them impure!

However, **it's completely fine to change variables and objects that you've *just* created while rendering.** In this example, you create an `[]` array, assign it to a `cups` variable, and then `push` a dozen cups into it:

```jsx
function TeaGathering() {
  const cups = [];
  for (let i = 1; i <= 12; i++) {
    cups.push(<Cup key={i} guest={i} />);
  }
  return cups;
}
```

If the `cups` variable or the `[]` array were created *outside* the `TeaGathering` function, this would be a huge problem! But it's okay because you've created them *inside* the function, during the same render. No code outside of `TeaGathering` will ever know that this happened. This is called **"local mutation"** — it's like your component's little secret.

---

## Where you *can* cause side effects

Side effects — changes to things outside of rendering — are a normal part of programming. They're a good fit for **event handlers**. Event handlers are functions that React runs when you perform some action (like clicking a button). Even though event handlers are defined *inside* your component, they don't run *during* rendering! **So event handlers don't need to be pure.**

If you've exhausted all other options and can't find the right event handler for your side effect, you can still attach it to your returned JSX with a `useEffect` call in your component. This tells React to execute it later, after rendering, when side effects are allowed. **However, this approach should be your last resort.**

---

## Why does React care about purity?

- Your components could run in different environments — for example, on the server! Since they return the same result for the same inputs, one component can serve many user requests.
- You can improve performance by **skipping rendering** components whose inputs have not changed. This is safe because pure functions always return the same results, so they are safe to cache.
- If some data changes in the middle of rendering a deep component tree, React can restart rendering without wasting time to finish the outdated render. Purity makes it safe to stop calculating at any time.

Every new React feature we're building takes advantage of purity. From data fetching to animations to performance, keeping components pure unlocks the power of the React paradigm.

---

## Recap
- A component must be pure, meaning:
  - **It minds its own business.** It should not change any objects or variables that existed before rendering.
  - **Same inputs, same output.** Given the same inputs, a component should always return the same JSX.
- Rendering can happen at any time, so components shouldn't depend on each others' rendering sequence.
- You should not mutate any of the inputs that your components use for rendering (props, state, and context). To update the screen, "set" state instead of mutating preexisting objects.
- Strive to express your component's logic in the JSX you return. When you need to "change things", do it in event handlers. As a last resort, use `useEffect`.
- Writing pure functions takes practice, but it unlocks the power of React's paradigm.

**Next:** [Your UI as a Tree](../your-ui-as-a-tree/).
