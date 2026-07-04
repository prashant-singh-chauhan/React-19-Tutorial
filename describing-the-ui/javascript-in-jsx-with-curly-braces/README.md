# JavaScript in JSX with Curly Braces

> Source: https://react.dev/learn/javascript-in-jsx-with-curly-braces · React 19.2

JSX lets you write HTML-like markup inside a JavaScript file, keeping rendering logic and content in the same place. Sometimes you will want to add a little JavaScript logic or reference a dynamic property inside that markup. In this situation, you can use curly braces in your JSX to open a window to JavaScript.

## What you'll learn
- How to pass strings with quotes
- How to reference a JavaScript variable inside JSX with curly braces
- How to call a JavaScript function inside JSX with curly braces
- How to use a JavaScript object inside JSX with curly braces

---

## Passing strings with quotes

When you want to pass a string attribute to JSX, you put it in single or double quotes:

```jsx
<img className="avatar" src="https://i.imgur.com/7vQD0fPs.jpg" alt="Gregorio Y. Zara" />
```

Here, `"https://..."` and `"avatar"` are being passed as strings.

But what if you want to dynamically specify the `src` or `alt` text? You could **use a value from JavaScript by replacing `"` and `"` with `{` and `}`**:

```jsx
export default function Avatar() {
  const avatar = 'https://i.imgur.com/7vQD0fPs.jpg';
  const description = 'Gregorio Y. Zara';
  return (
    <img
      className="avatar"
      src={avatar}
      alt={description}
    />
  );
}
```

Notice the difference between `className="avatar"`, which specifies the string `"avatar"`, versus `src={avatar}`, which reads the value of the JavaScript variable called `avatar`. That's because curly braces let you work with JavaScript right there in your markup!

---

## Using curly braces: A window into the JavaScript world

You can put any JavaScript expression between curly braces. For example, you can call a function:

```jsx
const today = new Date();

function formatDate(date) {
  return new Intl.DateTimeFormat('en-US', { weekday: 'long' }).format(date);
}

export default function TodoList() {
  return (
    <h1>To Do List for {formatDate(today)}</h1>
  );
}
```

### Where to use curly braces

You can only use curly braces in two ways inside JSX:

1. **As text** directly inside a JSX tag: `<h1>{name}'s To Do List</h1>` works, but `<{tag}>Gregorio</{tag}>` will not.
2. **As attributes** immediately following the `=` sign: `src={avatar}` will read the `avatar` variable, but `src="{avatar}"` will pass the literal string `"{avatar}"`.

---

## Using "double curlies": CSS and other objects in JSX

In addition to strings, numbers, and other JavaScript expressions, you can even pass objects in JSX. Objects are also denoted with curly braces, like `{ name: "Hedy Lamarr" }`. Therefore, to pass a JS object in JSX, you must wrap the object in another pair of curly braces: `person={{ name: "Hedy Lamarr" }}`.

You may see this with inline CSS styles in JSX. React does not require you to use inline styles (CSS classes work great for most cases). But when you need an inline style, you pass an object to the `style` attribute:

```jsx
export default function TodoList() {
  return (
    <ul style={{
      backgroundColor: 'black',
      color: 'pink'
    }}>
      <li>Improve the videophone</li>
      <li>Prepare aeronautics lectures</li>
    </ul>
  );
}
```

The `{{` and `}}` is not special syntax — it's a JavaScript object tucked inside JSX curly braces.

> **Note:** Inline `style` properties are written in camelCase. For example, HTML `<ul style="background-color: black">` would be written as `style={{ backgroundColor: 'black' }}` in your component.

---

## More fun with JavaScript objects and curly braces

You can move several expressions into one object, and reference them in your JSX inside curly braces:

```jsx
const person = {
  name: 'Gregorio Y. Zara',
  theme: {
    backgroundColor: 'black',
    color: 'pink'
  }
};

export default function TodoList() {
  return (
    <div style={person.theme}>
      <h1>{person.name}'s Todos</h1>
      <img
        className="avatar"
        src="https://i.imgur.com/7vQD0fPs.jpg"
        alt="Gregorio Y. Zara"
      />
    </div>
  );
}
```

Objects keep related data together and can be passed cleanly into JSX.

---

## Recap
Now you know almost everything about JSX:
- JSX attributes inside quotes are passed as strings.
- Curly braces let you bring **JavaScript logic and variables** into your markup.
- They work inside the JSX tag content or immediately after `=` in attributes.
- `{{ }}` is just a JavaScript object inside JSX curly braces — used, e.g., for inline `style`.

**Next:** [Passing Props to a Component](../passing-props-to-a-component/).
