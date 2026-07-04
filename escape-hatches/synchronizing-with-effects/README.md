# Synchronizing with Effects

> Source: https://react.dev/learn/synchronizing-with-effects · React 19.2

Some components need to synchronize with external systems. For example, you might want to control a non-React component based on the React state, set up a server connection, or send an analytics log when a component appears on the screen. **Effects** let you run some code after rendering so that you can synchronize your component with some system outside of React.

## What you'll learn
- What Effects are
- How Effects are different from events
- How to declare an Effect in your component
- How to skip re-running an Effect unnecessarily
- Why Effects run twice in development and how to fix them

---

## What are Effects and how are they different from events?

Before getting to Effects, you need to be familiar with two types of logic inside React components:

- **Rendering code** (introduced in [Describing the UI](../../describing-the-ui/describing-the-ui/)) lives at the top level of your component. This is where you take the props and state, transform them, and return the JSX you want to see on the screen. [Rendering code must be pure.](../../describing-the-ui/keeping-components-pure/) Like a math formula, it should only *calculate* the result, but not do anything else.
- **Event handlers** (introduced in [Adding Interactivity](../../adding-interactivity/responding-to-events/)) are nested functions inside your components that *do* things rather than just calculate them. An event handler might update an input field, submit an HTTP POST request to buy a product, or navigate the user to another screen. Event handlers contain "side effects" (they change the program's state) caused by a specific user action (for example, a button click or typing).

Sometimes this isn't enough. Consider a `ChatRoom` component that must connect to the chat server whenever it's visible on the screen. Connecting to a server is not a pure calculation (it's a side effect) so it can't happen during rendering. However, there is no single particular event like a click that causes `ChatRoom` to be displayed.

**Effects let you specify side effects that are caused by rendering itself, rather than by a particular event.** Sending a message in the chat is an *event* because it is directly caused by the user clicking a specific button. However, setting up a server connection is an *Effect* because it should happen no matter which interaction caused the component to appear. Effects run at the end of a [commit](../../adding-interactivity/render-and-commit/) after the screen updates. This is a good time to synchronize the React components with some external system (like network or a third-party library).

> **Note:** Here and later in this text, capitalized "Effect" refers to the React-specific definition above, i.e. a side effect caused by rendering. To refer to the broader programming concept, we'll say "side effect".

---

## You might not need an Effect

**Don't rush to add Effects to your components.** Keep in mind that Effects are typically used to "step out" of your React code and synchronize with some *external* system. This includes browser APIs, third-party widgets, network, and so on. If your Effect only adjusts some state based on other state, [you might not need an Effect.](../you-might-not-need-an-effect/)

---

## How to write an Effect

To write an Effect, follow these three steps:

### Step 1: Declare an Effect

To declare an Effect in your component, import the `useEffect` Hook from React:

```jsx
import { useEffect } from 'react';
```

Then, call it at the top level of your component and put some code inside your Effect:

```jsx
function MyComponent() {
  useEffect(() => {
    // Code here will run after *every* render
  });
  return <div />;
}
```

Every time your component renders, React will update the screen *and then* run the code inside `useEffect`. In other words, **`useEffect` "delays" a piece of code from running until that render is reflected on the screen.**

> **Pitfall:** By default, Effects run after *every* render. This is why code like the following will produce an infinite loop:
> ```jsx
> const [count, setCount] = useState(0);
> useEffect(() => {
>   setCount(count + 1); // 🔴 sets state → re-render → runs Effect → sets state...
> });
> ```
> Effects run as a *result* of rendering. Setting state *triggers* rendering. Doing it immediately in an Effect without dependencies is like plugging a power strip into itself.

### Step 2: Specify the Effect dependencies

By default, Effects run after *every* render. Often, this is **not what you want:**
- Sometimes, it's slow. Synchronizing with an external system is not always instant, so you might want to skip doing it unless it's necessary.
- Sometimes, it's wrong. For example, you don't want to trigger a component fade-in animation on every keystroke.

You can tell React to **skip unnecessarily re-running the Effect** by specifying an array of *dependencies* as the second argument to the `useEffect` call:

```jsx
useEffect(() => {
  // ...
}, [dependency1, dependency2]);
```

React will only re-run the Effect if all the dependencies you specify have exactly the same values as they had during the previous render. React compares the dependency values using the [`Object.is`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/is) comparison.

The behavior depends on what you pass as the dependency array:
- **No dependency array at all:** the Effect runs *after every render.*
- **Empty array `[]`:** the Effect runs *only after the initial render* (and cleanup on unmount).
- **`[a, b]`:** the Effect runs after the initial render *and* whenever `a` or `b` change.

> **Pitfall:** Notice that you can't "choose" your dependencies. You will get a lint error if the dependencies you specified don't match what React expects based on the code inside your Effect. This helps catch many bugs in your code. If you don't want some code to re-run, [*edit the Effect code itself* to not "need" that dependency.](../removing-effect-dependencies/)

> **Why was the ref omitted from the dependency array?** Both refs and state setter functions have a *stable identity*: React guarantees they won't change between re-renders. So it's fine to omit them; including them wouldn't cause the Effect to re-run.

### Step 3: Add cleanup if needed

Consider a `ChatRoom` component that needs to connect to the chat server when it appears:

```jsx
useEffect(() => {
  const connection = createConnection();
  connection.connect();
});
```

Imagine the `ChatRoom` component appears, disappears, and reappears. Each time, it will `connect()` again — but you never `disconnect()`! Connections keep piling up. To fix this, **return a cleanup function from your Effect:**

```jsx
useEffect(() => {
  const connection = createConnection();
  connection.connect();
  return () => {
    connection.disconnect();
  };
}, []);
```

React will call your cleanup function each time before the Effect runs again, and one final time when the component unmounts (gets removed). This ensures that you always tear down the previous side effect before setting up the next one.

---

## How to handle the Effect firing twice in development

React intentionally **remounts your components in development** (in Strict Mode) to find bugs. The right question isn't "how to run an Effect once", but **"how to fix my Effect so that it works after remounting"**. Usually, the answer is to implement the cleanup function. The cleanup function should stop or undo whatever the Effect was doing. The rule of thumb is that the user shouldn't be able to distinguish between the Effect running once (as in production) and a *setup → cleanup → setup* sequence (as you'd see in development).

Most of the Effects you'll write will fit into one of the common patterns below.

### Controlling non-React widgets

Sometimes you need to add UI widgets that aren't written in React. For example, adding a map component to your page. If it has a `setZoomLevel()` method, and you'd like to keep the zoom level in sync with a `zoomLevel` state variable, your Effect would look similar to this:

```jsx
useEffect(() => {
  const map = mapRef.current;
  map.setZoomLevel(zoomLevel);
}, [zoomLevel]);
```

Note that there is no cleanup needed in this case. In development, React will call the Effect twice, but this is not a problem because calling `setZoomLevel` twice with the same value does not do anything. Some APIs may not allow you to call them twice in a row. For example, the [`showModal`](https://developer.mozilla.org/en-US/docs/Web/API/HTMLDialogElement/showModal) method of the built-in `<dialog>` element throws if you call it twice. Implement the cleanup function and make it close the dialog.

### Subscribing to events

If your Effect subscribes to something, the cleanup function should unsubscribe:

```jsx
useEffect(() => {
  function handleScroll(e) {
    console.log(window.scrollX, window.scrollY);
  }
  window.addEventListener('scroll', handleScroll);
  return () => window.removeEventListener('scroll', handleScroll);
}, []);
```

### Triggering animations

If your Effect animates something in, the cleanup function should reset the animation to the initial values:

```jsx
useEffect(() => {
  const node = ref.current;
  node.style.opacity = 1; // Trigger the animation
  return () => {
    node.style.opacity = 0; // Reset to the initial value
  };
}, []);
```

### Fetching data

If your Effect fetches something, the cleanup function should either [abort the fetch](https://developer.mozilla.org/en-US/docs/Web/API/AbortController) or ignore its result:

```jsx
useEffect(() => {
  let ignore = false;

  async function startFetching() {
    const json = await fetchTodos(userId);
    if (!ignore) {
      setTodos(json);
    }
  }

  startFetching();

  return () => {
    ignore = true;
  };
}, [userId]);
```

You can't "undo" a network request that already happened, but your cleanup function should ensure that the fetch that's *not relevant anymore* does not keep affecting your application. If the `userId` changes from `'Alice'` to `'Bob'`, cleanup ensures that the `'Alice'` response is ignored even if it arrives after the `'Bob'` one. This prevents a common **race condition** bug.

> **What are good alternatives to data fetching in Effects?** Writing `fetch` calls inside Effects is a [popular way to fetch data](https://www.robinwieruch.de/react-hooks-fetch-data/), especially in fully client-side apps. This is, however, a very manual approach and it has significant downsides (no preloading/caching, network waterfalls, not ergonomic). To address these, consider using or building a client-side cache such as **React Query**, **useSWR**, or **React Router 6.4+**. If you use a framework, use its built-in data fetching mechanism. Modern React also supports reading promises with the [`use`](https://react.dev/reference/react/use) API and Suspense.

### Sending analytics

Consider logging a page visit:

```jsx
useEffect(() => {
  logVisit(url); // Sends a POST request
}, [url]);
```

In development, `logVisit` will be called twice for every URL, so you might be tempted to try to fix that. **We recommend keeping this code as it is.** Its output isn't user-visible, and in production it will only run once. To debug problems, run it against a staging environment, or [temporarily] remove Strict Mode; but don't add cleanup to defeat the double-invocation, because you'd lose the value it provides.

### Not an Effect: initializing the application

Some logic should only run *once* when the application starts. You can put it *outside* your components:

```jsx
if (typeof window !== 'undefined') {
  checkAuthToken();
  loadDataFromLocalStorage();
}

function App() { /* ... */ }
```

### Not an Effect: buying a product

Sometimes, even if you write a cleanup function, there's no way to prevent user-visible consequences of running the Effect twice. For example, maybe your Effect sends a POST request like buying a product. **You wouldn't want to buy the product twice.** This is exactly why this logic *should not* be in an Effect. What if the user goes to another page and then presses Back? Your Effect would run again — you don't want to buy the product when the user *visits* a page; you want to buy it when the user *clicks* the Buy button. Buying is caused by a specific interaction. **When you're having trouble finding a good cleanup, consider whether your logic should be an event handler instead.**

---

## Putting it all together

Effects run after each render. So, in the following code, there are three separate synchronizations happening as you type — but React batches them and only re-runs the Effect when the input actually changes it. The key insight: **each render has its own Effect** with its own dependency snapshot.

---

## Recap
- Unlike events, Effects are caused by rendering itself rather than a particular interaction.
- Effects let you synchronize a component with some external system (third-party API, network, etc.).
- By default, Effects run after every render (including the initial one).
- React will skip the Effect if all of its dependencies have the same values as during the last render.
- You can't "choose" your dependencies. They are determined by the code inside the Effect.
- An empty dependency array (`[]`) corresponds to the component "mounting", i.e. being added to the screen.
- In Strict Mode, React mounts components twice (in development only!) to stress-test your Effects.
- If your Effect breaks because of remounting, you need to implement a cleanup function.
- React will call your cleanup function before the Effect runs next time, and during the unmount.

**Next:** [You Might Not Need an Effect](../you-might-not-need-an-effect/).
