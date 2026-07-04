# Quick Start

> Source: https://react.dev/learn · React 19.2

Welcome to React. This page gives you an overview of the 80% of React concepts you'll use every day.

## What you'll learn
- How to create and nest components
- How to add markup and styles
- How to display data
- How to render conditions and lists
- How to respond to events and update the screen
- How to share data between components

---

## Creating and nesting components

React apps are made out of **components**. A component is a piece of UI (user interface) that has its own logic and appearance. A component can be as small as a button, or as large as an entire page.

React components are JavaScript functions that return markup:

```jsx
function MyButton() {
  return (
    <button>I'm a button</button>
  );
}
```

Now that you've declared `MyButton`, you can nest it into another component:

```jsx
export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton />
    </div>
  );
}
```

Notice that `<MyButton />` starts with a capital letter. That's how you know it's a React component. React component names must **always** start with a capital letter, while HTML tags must be lowercase.

The `export default` keywords specify the main component in the file.

---

## Writing markup with JSX

The markup syntax you've seen above is called **JSX**. It is optional, but most React projects use JSX for its convenience.

JSX is stricter than HTML. You have to close tags like `<br />`. Your component also can't return multiple JSX tags. You have to wrap them into a shared parent, like a `<div>...</div>` or an empty `<>...</>` wrapper (a Fragment):

```jsx
function AboutPage() {
  return (
    <>
      <h1>About</h1>
      <p>Hello there.<br />How do you do?</p>
    </>
  );
}
```

---

## Adding styles

In React, you specify a CSS class with `className`. It works the same way as the HTML `class` attribute:

```jsx
<img className="avatar" />
```

Then you write the CSS rules for it in a separate CSS file:

```css
/* In your CSS */
.avatar {
  border-radius: 50%;
}
```

React does not prescribe how you add CSS files. In the simplest case, you'll add a `<link>` tag to your HTML.

---

## Displaying data

JSX lets you put markup into JavaScript. Curly braces let you "escape back" into JavaScript so that you can embed a variable and display it:

```jsx
return (
  <h1>{user.name}</h1>
);
```

You can also "escape into JavaScript" from JSX attributes, but you have to use curly braces *instead of* quotes:

```jsx
return (
  <img
    className="avatar"
    src={user.imageUrl}
  />
);
```

---

## Conditional rendering

There is no special syntax for conditions in React. Instead, you'll use the same techniques as you use when writing regular JavaScript code. For example, you can use an `if` statement to conditionally include JSX:

```jsx
let content;
if (isLoggedIn) {
  content = <AdminPanel />;
} else {
  content = <LoginForm />;
}
return <div>{content}</div>;
```

For a more compact form, use the conditional `?` operator or the `&&` operator inside JSX:

```jsx
<div>
  {isLoggedIn ? <AdminPanel /> : <LoginForm />}
  {isLoggedIn && <AdminPanel />}
</div>
```

---

## Rendering lists

You will rely on JavaScript features like `for` loops and the array `map()` function to render lists of components.

```jsx
const products = [
  { title: 'Cabbage', id: 1 },
  { title: 'Garlic', id: 2 },
  { title: 'Apple', id: 3 },
];

const listItems = products.map(product =>
  <li key={product.id}>
    {product.title}
  </li>
);

return <ul>{listItems}</ul>;
```

Notice how `<li>` has a `key` attribute. For each item in a list, you should pass a string or a number that uniquely identifies that item among its siblings. Usually, a key should be coming from your data, such as a database ID.

---

## Responding to events

You can respond to events by declaring **event handler** functions inside your components:

```jsx
function MyButton() {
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

Notice how `onClick={handleClick}` has no parentheses at the end. Do not *call* the event handler function: you only need to *pass it down*. React will call your event handler when the user clicks the button.

---

## Updating the screen

Often, you'll want your component to "remember" some information and display it. For example, count the number of times a button is clicked. To do this, add **state** to your component.

First, import `useState` from React:

```jsx
import { useState } from 'react';
```

Now you can declare a *state variable* inside your component:

```jsx
function MyButton() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <button onClick={handleClick}>
      Clicked {count} times
    </button>
  );
}
```

You'll get two things from `useState`: the current state (`count`), and the function that lets you update it (`setCount`). You can give them any names, but the convention is `[something, setSomething]`.

If you render the same component multiple times, each will get its own state.

---

## Using Hooks

Functions starting with `use` are called **Hooks**. `useState` is a built-in Hook provided by React. You can find other built-in Hooks in the API reference.

Hooks are more restrictive than other functions. You can only call Hooks **at the top** of your components (or other Hooks). If you want to use `useState` in a condition or a loop, extract a new component and put it there.

---

## Sharing data between components

To make both children display the same data and update together, you need to move the state from the individual buttons "upwards" to the closest component containing all of them. This is called **"lifting state up"**, and it's one of the most common things you will do writing React code.

```jsx
export default function MyApp() {
  const [count, setCount] = useState(0);

  function handleClick() {
    setCount(count + 1);
  }

  return (
    <div>
      <h1>Counters that update together</h1>
      <MyButton count={count} onClick={handleClick} />
      <MyButton count={count} onClick={handleClick} />
    </div>
  );
}

function MyButton({ count, onClick }) {
  return (
    <button onClick={onClick}>
      Clicked {count} times
    </button>
  );
}
```

The information you pass down like this is called **props**. Now the `MyApp` component contains the `count` state and the `handleClick` event handler, and passes both down as props to each of the buttons.

---

## Recap
- Components are functions returning JSX markup, named with a capital letter.
- Use `className` for CSS, and `{}` to embed JavaScript in JSX.
- Conditions and lists use plain JavaScript (`if`, `?:`, `&&`, `map`).
- Give list items a stable `key`.
- Pass event handlers (don't call them) to `onClick` and friends.
- `useState` gives a component memory; lift state up to share it via props.

**Next:** [Tutorial: Tic-Tac-Toe](../tutorial-tic-tac-toe/) or [Thinking in React](../thinking-in-react/).
