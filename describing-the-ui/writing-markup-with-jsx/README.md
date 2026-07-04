# Writing Markup with JSX

> Source: https://react.dev/learn/writing-markup-with-jsx · React 19.2

JSX is a syntax extension for JavaScript that lets you write HTML-like markup inside a JavaScript file. Although there are other ways to write components, most React developers prefer the conciseness of JSX, and most codebases use it.

## What you'll learn
- Why React mixes markup with rendering logic
- How JSX is different from HTML
- How to display information with JSX

---

## JSX: Putting markup into JavaScript

The Web has been built on HTML, CSS, and JavaScript. For many years, web developers kept content in HTML, design in CSS, and logic in JavaScript — often in separate files! But as the Web became more interactive, logic increasingly determined content. **JavaScript was in charge of the HTML!** This is why in React, rendering logic and markup live together in the same place — components.

Keeping a button's rendering logic and markup together ensures that they stay in sync with each other on every edit. Conversely, details that are unrelated (like the button's markup and a sidebar's markup) are isolated from each other, making it safer to change either of them on their own.

Each React component is a JavaScript function that may contain some markup that React renders into the browser. React components use a syntax extension called JSX to represent that markup. JSX looks a lot like HTML, but it is a bit stricter and can display dynamic information.

---

## The rules of JSX

### 1. Return a single root element

To return multiple elements from a component, **wrap them with a single parent tag.** For example, use a `<div>`:

```jsx
<div>
  <h1>Hedy Lamarr's Todos</h1>
  <img src="https://i.imgur.com/yXOvdOSs.jpg" alt="Hedy Lamarr" />
  <ul>...</ul>
</div>
```

If you don't want to add an extra `<div>` to your markup, you can write a **Fragment** — `<>` and `</>` — instead:

```jsx
<>
  <h1>Hedy Lamarr's Todos</h1>
  <img src="https://i.imgur.com/yXOvdOSs.jpg" alt="Hedy Lamarr" />
  <ul>...</ul>
</>
```

Fragments let you group things without leaving any trace in the browser HTML tree.

> **Why?** JSX compiles into plain JavaScript objects. You can't return two objects from a function without wrapping them into an array. This is why you also can't return two JSX tags without wrapping them into another tag or Fragment.

### 2. Close all the tags

JSX requires tags to be explicitly closed: self-closing tags like `<img>` must become `<img />`, and wrapping tags like `<li>oranges` must be written as `<li>oranges</li>`.

### 3. camelCase most of the things!

JSX turns into JavaScript, and attributes written in JSX become keys of JavaScript objects. In your own components, you'll often want to read those attributes into variables. But JavaScript has limitations on variable names. For example, their names can't contain dashes or be reserved words like `class`.

This is why, in React, many HTML and SVG attributes are written in camelCase. For example, instead of `stroke-width` you use `strokeWidth`. Since `class` is a reserved word, in React you write **`className`** instead.

```jsx
<img
  src="https://i.imgur.com/yXOvdOSs.jpg"
  alt="Hedy Lamarr"
  className="photo"
/>
```

> **Historical note:** For historical reasons, `aria-*` and `data-*` attributes are written as in HTML, with dashes.

---

## Pro-tip: Use a JSX converter

Converting existing HTML markup to JSX by hand can be tedious. We recommend using an online **HTML-to-JSX converter** to translate your existing HTML and SVG to JSX automatically.

---

## Recap
- React components group rendering logic together with markup because they are related.
- JSX is similar to HTML, with a few differences. You can use a converter if you need.
- Error messages will often point you in the right direction to fixing your markup.

The three rules of JSX:
1. **Return a single root element** (wrap in a tag or `<>...</>` Fragment).
2. **Close all the tags.**
3. **camelCase most attributes** (`className`, `strokeWidth`, etc.).

**Next:** [JavaScript in JSX with Curly Braces](../javascript-in-jsx-with-curly-braces/).
