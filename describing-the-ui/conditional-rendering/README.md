# Conditional Rendering

> Source: https://react.dev/learn/conditional-rendering · React 19.2

Your components will often need to display different things depending on different conditions. In React, you can conditionally render JSX using JavaScript syntax like `if` statements, `&&`, and `? :` operators.

## What you'll learn
- How to return different JSX depending on a condition
- How to conditionally include or exclude a piece of JSX
- Common conditional syntax shortcuts you'll encounter in React codebases

---

## Conditionally returning JSX

Suppose a `PackingList` renders several `Item`s, which can be marked as packed or not:

```jsx
function Item({ name, isPacked }) {
  return <li className="item">{name}</li>;
}
```

Some of the `Item` components need to show a checkmark if they're packed. You can write this with an `if`/`else` statement to return different JSX:

```jsx
function Item({ name, isPacked }) {
  if (isPacked) {
    return <li className="item">{name} ✅</li>;
  }
  return <li className="item">{name}</li>;
}
```

Notice how you're creating branching logic with JavaScript's `if` and `return` statements. In React, control flow (like conditions) is handled by JavaScript.

---

## Conditionally returning nothing with `null`

In some situations, you won't want to render anything at all. A component must return something. In this case, you can return `null`:

```jsx
function Item({ name, isPacked }) {
  if (isPacked) {
    return null;
  }
  return <li className="item">{name}</li>;
}
```

If `isPacked` is true, the component will return nothing, `null`. Otherwise, it will return JSX to render.

In practice, returning `null` from a component isn't common because it might surprise a developer trying to render it. More often, you would conditionally include or exclude the component in the *parent* component's JSX.

---

## Conditionally including JSX

You might have noticed some duplication in the output. Both branches return `<li className="item">...</li>`. This duplication isn't harmful, but it could make your code harder to maintain. What if you want to change the `className`? You'd have to do it in two places! In such a situation, you could conditionally include a little JSX to make your code more DRY.

### Conditional (ternary) operator (`? :`)

JavaScript has a compact syntax for writing a conditional expression:

```jsx
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {isPacked ? name + ' ✅' : name}
    </li>
  );
}
```

You can read it as *"if `isPacked` is true, then (`?`) render `name + ' ✅'`, otherwise (`:`) render `name`"*.

This style works well for simple conditions, and you can even nest a bit of JSX:

```jsx
<li className="item">
  {isPacked ? (
    <del>{name + ' ✅'}</del>
  ) : (
    name
  )}
</li>
```

> If your components get messy with too much nested conditional markup, consider extracting child components to clean things up.

### Logical AND operator (`&&`)

Another common shortcut you'll encounter is the JavaScript logical AND (`&&`) operator. Inside React components, it often comes up when you want to render some JSX when the condition is true, **or render nothing otherwise**:

```jsx
function Item({ name, isPacked }) {
  return (
    <li className="item">
      {name} {isPacked && '✅'}
    </li>
  );
}
```

A JavaScript `&&` expression returns the value of its right side (in our case, the checkmark) if the left side (our condition) is `true`. But if the condition is `false`, the whole expression becomes `false`. React considers `false` as a "hole" in the JSX tree, just like `null` or `undefined`, and doesn't render anything in its place.

> **Pitfall:** **Don't put numbers on the left side of `&&`.** To test the condition, JavaScript converts the left side to a boolean automatically. However, if the left side is `0`, then the whole expression gets that value (`0`), and React will happily render `0` rather than nothing. For example, a common mistake is to write code like `messageCount && <p>New messages</p>`. It's easy to assume that it renders nothing when `messageCount` is `0`, but it actually renders the `0` itself! To fix it, make the left side a boolean: `messageCount > 0 && <p>New messages</p>`.

---

## Conditionally assigning JSX to a variable

When the shortcuts get in the way of writing plain code, try using an `if` statement and a variable. You can reassign variables defined with `let`, so start by providing the default content you want to display:

```jsx
function Item({ name, isPacked }) {
  let itemContent = name;
  if (isPacked) {
    itemContent = name + ' ✅';
  }
  return (
    <li className="item">
      {itemContent}
    </li>
  );
}
```

This style is the most verbose, but it's also the most flexible. You can store arbitrary JSX in `itemContent`:

```jsx
let itemContent = name;
if (isPacked) {
  itemContent = <del>{name + ' ✅'}</del>;
}
```

If you're not used to it, this style might seem too verbose at first. But it comes in handy when you want to conditionally render complex JSX.

---

## Recap
- In React, you control branching logic with JavaScript.
- You can return a JSX expression conditionally with an `if` statement.
- You can conditionally save some JSX to a variable and then include it inside other JSX by using the curly braces.
- In JSX, `{cond ? <A /> : <B />}` means *"if `cond`, render `<A />`, otherwise `<B />`"*.
- In JSX, `{cond && <A />}` means *"if `cond`, render `<A />`, otherwise nothing"*.
- The shortcuts are common, but you don't have to use them if you prefer plain `if`.

**Next:** [Rendering Lists](../rendering-lists/).
