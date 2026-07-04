# Your First Component

> Source: https://react.dev/learn/your-first-component · React 19.2

Components are one of the core concepts of React. They are the foundation upon which you build user interfaces (UI), which makes them the perfect place to start your React journey!

## What you'll learn
- What a component is
- What role components play in a React application
- How to write your first React component

---

## Components: UI building blocks

On the Web, HTML lets us create rich structured documents with its built-in tags like `<h1>` and `<li>`. React lets you combine your markup, CSS, and JavaScript into custom "components", **reusable UI elements for your app**.

Just like with HTML tags, you can compose, order, and nest components to design whole pages. As your project grows, you'll build many designs by composing existing components, speeding up your development.

---

## Defining a component

A React component is a JavaScript function that you can sprinkle with markup. Here's what it looks like:

```jsx
export default function Profile() {
  return (
    <img
      src="https://i.imgur.com/MK3eW3As.jpg"
      alt="Katherine Johnson"
    />
  );
}
```

And here's how to build a component:

### Step 1: Export the component

The `export default` prefix is a standard JavaScript syntax (not specific to React). It lets you mark the main function in a file so that you can later import it from other files.

### Step 2: Define the function

With `function Profile() { }` you define a JavaScript function with the name `Profile`.

> **Pitfall:** React components are regular JavaScript functions, but **their names must start with a capital letter** or they won't work! Lowercase names are treated as HTML tags.

### Step 3: Add markup

The component returns an `<img />` tag with `src` and `alt` attributes. `<img />` is written like HTML, but it is actually JavaScript under the hood! This syntax is called JSX.

Return statements can be written all on one line, as in this component. But if your markup isn't all on the same line as the `return` keyword, you must wrap it in a pair of parentheses:

```jsx
return (
  <div>
    <img src="https://i.imgur.com/MK3eW3As.jpg" alt="Katherine Johnson" />
  </div>
);
```

> **Pitfall:** Without parentheses, any code on the lines after `return` will be ignored!

---

## Using a component

Now that you've defined your `Profile` component, you can nest it inside other components. For example, you can export a `Gallery` component that uses multiple `Profile` components:

```jsx
function Profile() {
  return (
    <img src="https://i.imgur.com/MK3eW3As.jpg" alt="Katherine Johnson" />
  );
}

export default function Gallery() {
  return (
    <section>
      <h1>Amazing scientists</h1>
      <Profile />
      <Profile />
      <Profile />
    </section>
  );
}
```

### What the browser sees

Notice the difference in casing:
- `<section>` is lowercase, so React knows we refer to an **HTML tag**.
- `<Profile />` starts with a capital `P`, so React knows that we want to use our **component**.

---

## Nesting and organizing components

Components are regular JavaScript functions, so you can keep multiple components in the same file. This is convenient when components are relatively small or tightly related to each other. If this file gets crowded, you can always move a component to a separate file.

Because the `Profile` components are rendered inside `Gallery`, we say that `Gallery` is a **parent component**, rendering each `Profile` as a "child". This is part of the magic of React: you can define a component once, and then use it in as many places and as many times as you like.

> **Pitfall:** Components can render other components, but **you must never nest their definitions**:
> ```jsx
> export default function Gallery() {
>   // 🔴 Never define a component inside another component!
>   function Profile() { /* ... */ }
> }
> ```
> The snippet above is very slow and causes bugs. Instead, define every component at the top level.

---

## Recap
- React lets you create components, **reusable UI elements for your app**.
- In a React app, every piece of UI is a component.
- React components are regular JavaScript functions except:
  - Their names always begin with a **capital letter**.
  - They return **JSX markup**.
- Define components at the **top level** — never nest their definitions.

**Next:** [Importing and Exporting Components](../importing-and-exporting-components/).
