# Passing Props to a Component

> Source: https://react.dev/learn/passing-props-to-a-component · React 19.2

React components use **props** to communicate with each other. Every parent component can pass some information to its child components by giving them props. Props might remind you of HTML attributes, but you can pass any JavaScript value through them, including objects, arrays, and functions.

## What you'll learn
- How to pass props to a component
- How to read props from a component
- How to specify default values for props
- How to pass some JSX to a component
- How props change over time

---

## Familiar props

Props are the information that you pass to a JSX tag. For example, `className`, `src`, `alt`, `width`, and `height` are some of the props you can pass to an `<img>`. The props you can pass to an `<img>` tag are predefined (ReactDOM conforms to the HTML standard). But you can pass any props to *your own* components to customize them.

---

## Passing props to a component

In this code, the `Profile` component isn't passing any props to its child component, `Avatar`. You can give `Avatar` some props in two steps.

### Step 1: Pass props to the child component

```jsx
export default function Profile() {
  return (
    <Avatar
      person={{ name: 'Lin Lanying', imageId: '1bX5QH6' }}
      size={100}
    />
  );
}
```

Now you can read these props inside the `Avatar` component.

### Step 2: Read props inside the child component

You can read these props by listing their names, separated by commas, inside `({ and })` directly after `function Avatar`. This lets you use them inside the `Avatar` code, like you would with a variable.

```jsx
function Avatar({ person, size }) {
  return (
    <img
      className="avatar"
      src={getImageUrl(person)}
      alt={person.name}
      width={size}
      height={size}
    />
  );
}
```

Props let you think about parent and child components independently. Props are like "knobs" you can adjust. They serve the same role as arguments serve for functions — in fact, **props are the only argument to your component!** React component functions accept a single argument, a `props` object.

Usually you don't need the whole `props` object itself, so you destructure it into individual props.

> **Pitfall:** Don't miss the pair of `{` and `}` curlies inside of `(` and `)` when declaring props: `function Avatar({ person, size }) {`. This syntax is called "destructuring".

---

## Specifying a default value for a prop

If you want to give a prop a default value to fall back on when no value is specified, you can do it with the destructuring by putting `=` and the default value right after the parameter:

```jsx
function Avatar({ person, size = 100 }) {
  // ...
}
```

Now, if `<Avatar person={...} />` is rendered with no `size` prop, the `size` will be set to `100`. The default value is only used if the `size` prop is missing or if you pass `size={undefined}`. But if you pass `size={null}` or `size={0}`, the default value will **not** be used.

---

## Forwarding props with the JSX spread syntax

Sometimes, passing props gets very repetitive:

```jsx
function Profile({ person, size, isSepia, thickBorder }) {
  return (
    <div className="card">
      <Avatar
        person={person}
        size={size}
        isSepia={isSepia}
        thickBorder={thickBorder}
      />
    </div>
  );
}
```

You can use spread syntax to forward all props at once:

```jsx
function Profile(props) {
  return (
    <div className="card">
      <Avatar {...props} />
    </div>
  );
}
```

**Use spread syntax with restraint.** If you're using it in every other component, something is wrong — often it means you should split your components and pass children as JSX.

---

## Passing JSX as children

When you nest content inside a JSX tag, the parent component will receive that content in a prop called **`children`**. For example, the `Card` component below will receive a `children` prop set to `<Avatar />` and render it in a wrapper div:

```jsx
function Card({ children }) {
  return (
    <div className="card">
      {children}
    </div>
  );
}

export default function Profile() {
  return (
    <Card>
      <Avatar
        size={100}
        person={{ name: 'Katsuko Saruhashi', imageId: 'YfeOqp2' }}
      />
    </Card>
  );
}
```

You can think of a component with a `children` prop as having a "hole" that can be "filled in" by its parent components with arbitrary JSX. You'll often use the `children` prop for visual wrappers: panels, grids, cards, etc.

---

## How props change over time

Props reflect a component's data **at any point in time**, not just at the beginning. However, **props are immutable** — a term from computer science meaning "unchangeable". When a component needs to change its props (for example, in response to a user interaction or new data), it will have to "ask" its parent component to pass it *different* props — a new object! Its old props will then be cast aside, and eventually the JavaScript engine will reclaim the memory taken by them.

**Don't try to "change props".** When you need to respond to user input (like changing the selected color), you will need to "set state", which you can learn about in *State: A Component's Memory*.

---

## Recap
- To pass props, add them to the JSX, just like you would with HTML attributes.
- To read props, use the `function Avatar({ person, size })` destructuring syntax.
- You can specify a default value like `size = 100`, which is used for missing and `undefined` props.
- You can forward all props with `<Avatar {...props} />` JSX spread syntax, but don't overuse it!
- Nested JSX like `<Card><Avatar /></Card>` will appear as `Card` component's `children` prop.
- Props are read-only snapshots in time: every render receives a new version of props.
- You can't change props. When you need interactivity, you'll need to set state.

**Next:** [Conditional Rendering](../conditional-rendering/).
