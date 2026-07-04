# Reusing Logic with Custom Hooks

> Source: https://react.dev/learn/reusing-logic-with-custom-hooks · React 19.2

React comes with several built-in Hooks like `useState`, `useContext`, and `useEffect`. Sometimes, you'll wish that there was a Hook for some more specific purpose: for example, to fetch data, to keep track of whether the user is online, or to connect to a chat room. You might not find these Hooks in React, but you can create your own Hooks for your application's needs.

## What you'll learn
- What custom Hooks are, and how to write your own
- How to reuse logic between components
- How to name and structure your custom Hooks
- When and why to extract custom Hooks

---

## Custom Hooks: Sharing logic between components

Imagine you're developing an app that heavily relies on the network (as most apps do). You want to warn the user if their network connection has accidentally gone off while they were using your app. How would you go about it? It seems like you'll need two things in your component:
1. A piece of state that tracks whether the network is online.
2. An Effect that subscribes to the global [`online`](https://developer.mozilla.org/docs/Web/API/Window/online_event) and [`offline`](https://developer.mozilla.org/docs/Web/API/Window/offline_event) events, and updates that state.

```jsx
import { useState, useEffect } from 'react';

export default function StatusBar() {
  const [isOnline, setIsOnline] = useState(true);
  useEffect(() => {
    function handleOnline() { setIsOnline(true); }
    function handleOffline() { setIsOnline(false); }
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);

  return <h1>{isOnline ? '✅ Online' : '❌ Disconnected'}</h1>;
}
```

Now imagine you *also* want to use the same logic in a different component. You want to implement a "Save" button that will become disabled and show "Reconnecting..." instead of "Save" while the network is off. To start, you can copy and paste the `isOnline` state and the Effect into `SaveButton`. But now you have two components with duplicated logic. **Even though these components are different, you want to reuse the logic between them.**

---

## Extracting your own custom Hook from a component

Imagine for a moment that, similar to `useState` and `useEffect`, there was a built-in `useOnlineStatus` Hook. Then both of these components could be simplified and you could remove the duplication between them:

```jsx
function StatusBar() {
  const isOnline = useOnlineStatus();
  return <h1>{isOnline ? '✅ Online' : '❌ Disconnected'}</h1>;
}

function SaveButton() {
  const isOnline = useOnlineStatus();
  function handleSaveClick() {
    console.log('✅ Progress saved');
  }
  return (
    <button disabled={!isOnline} onClick={handleSaveClick}>
      {isOnline ? 'Save progress' : 'Reconnecting...'}
    </button>
  );
}
```

Although there is no such built-in Hook, you can write it yourself. Declare a function called `useOnlineStatus` and move all the duplicated code into it from the components you wrote earlier:

```jsx
import { useState, useEffect } from 'react';

export function useOnlineStatus() {
  const [isOnline, setIsOnline] = useState(true);
  useEffect(() => {
    function handleOnline() { setIsOnline(true); }
    function handleOffline() { setIsOnline(false); }
    window.addEventListener('online', handleOnline);
    window.addEventListener('offline', handleOffline);
    return () => {
      window.removeEventListener('online', handleOnline);
      window.removeEventListener('offline', handleOffline);
    };
  }, []);
  return isOnline;
}
```

At the end of the function, return `isOnline`. This lets your components read that value. Now your components don't have as much repetitive logic. **More importantly, the code inside them describes *what they want to do* (use the online status!) rather than *how to do it* (by subscribing to the browser events).**

When you extract logic into custom Hooks, you can hide the gnarly details of how you deal with some external system or a browser API. The code of your components expresses your intent, not the implementation.

---

## Hook names always start with `use`

React applications are built from components. Components are built from Hooks, whether built-in or custom. You'll likely often use custom Hooks created by others, but occasionally you might write one yourself! You must follow these naming conventions:

1. **React component names must start with a capital letter,** like `StatusBar` and `SaveButton`. React components also need to return something that React knows how to display, like a piece of JSX.
2. **Hook names must start with `use` followed by a capital letter,** like `useState` (built-in) or `useOnlineStatus` (custom). Hooks may return arbitrary values.

This convention guarantees that you can always look at a component and know where its state, Effects, and other React features might "hide". For example, if you see a `getColor()` function call inside your component, you can be sure that it can't possibly contain React state inside because its name doesn't start with `use`. However, a function call like `useOnlineStatus()` will most likely contain calls to other Hooks inside!

> **Should all functions called during rendering start with the `use` prefix?** No. Functions that don't *call* Hooks don't need to *be* Hooks. If your function doesn't call any Hooks, avoid the `use` prefix and write it as a regular function *without* the `use` prefix. On the other hand, if a function uses some Hook inside of it, it *must* be a Hook.

---

## Custom Hooks let you share stateful logic, not state itself

In the earlier example, when you turned the network on and off, both components updated together. However, it's wrong to think that a single `isOnline` state variable is shared between them. **Custom Hooks let you share *stateful logic*, but not *state itself*. Each call to a Hook is completely independent from every other call to the same Hook.** This is why two `SaveButton`s would each have their own independent `isOnline` state.

Custom Hooks are also a way to share logic that involves state, but the state itself is created fresh for each component. When you call a custom Hook, all state and Effects inside of it are fully isolated for each call. This works because each call to a Hook gets isolated state.

---

## Passing reactive values between Hooks

The code inside your custom Hooks will re-run during every re-render of your component. This is why, like components, custom Hooks [need to be pure.](../../describing-the-ui/keeping-components-pure/) Think of custom Hooks' code as part of your component's body!

Because custom Hooks re-render together with your component, they always receive the latest props and state. Consider a `useChatRoom` Hook that takes `serverUrl` and `roomId`:

```jsx
export function useChatRoom({ serverUrl, roomId }) {
  useEffect(() => {
    const options = { serverUrl, roomId };
    const connection = createConnection(options);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId, serverUrl]);
}
```

Now a component can use it declaratively:

```jsx
function ChatRoom({ roomId }) {
  const [serverUrl, setServerUrl] = useState('https://localhost:1234');
  useChatRoom({
    roomId: roomId,
    serverUrl: serverUrl
  });
  // ...
}
```

Notice that you're taking the return value of one Hook (`serverUrl`, `roomId` — which are reactive values) and passing it as the input to another Hook (`useChatRoom`). When `serverUrl` or `roomId` changes as a result of an interaction, the custom Hook will "react" to those changes and re-synchronize its Effect. This is the power of composing Hooks together.

### Passing event handlers to custom Hooks

If you use `useChatRoom` in more components, you might want to let components customize its behavior — for example, to decide what happens when a message arrives. You can pass an event handler as an argument. To keep the connection from re-synchronizing when the handler prop changes, wrap it into an [Effect Event](../separating-events-from-effects/):

```jsx
import { useEffect, useEffectEvent } from 'react';

export function useChatRoom({ serverUrl, roomId, onReceiveMessage }) {
  const onMessage = useEffectEvent(onReceiveMessage);

  useEffect(() => {
    const options = { serverUrl, roomId };
    const connection = createConnection(options);
    connection.connect();
    connection.on('message', (msg) => {
      onMessage(msg);
    });
    return () => connection.disconnect();
  }, [roomId, serverUrl]); // ✅ All dependencies declared
}
```

Now the chat won't re-connect every time the component re-renders with a different `onReceiveMessage`.

---

## When to use custom Hooks

You don't need to extract a custom Hook for every little duplicated bit of code. Some duplication is fine. But whenever you write an Effect, consider whether it would be clearer to also wrap it in a custom Hook. **You shouldn't need Effects very often, so if you're writing one, it means that you need to "step outside React" to synchronize with some external system or to do something that React doesn't have a built-in API for. Wrapping it into a custom Hook lets you precisely communicate your intent and how the data flows through it.**

For example, consider a `ShippingForm` component that displays two dropdowns: one shows the list of cities, and another shows the list of areas in the selected city. You might start with two Effects. It's a good idea to extract them into `useData(url)`. Then you can simplify the component by replacing the two Effects with calls to `useData`:

```jsx
function ShippingForm({ country }) {
  const cities = useData(`/api/cities?country=${country}`);
  const [city, setCity] = useState(null);
  const areas = useData(city ? `/api/areas?city=${city}` : null);
  // ...
}
```

Extracting a custom Hook makes the data flow explicit. You feed the `url` in and you get the `data` out. By "hiding" your Effect inside `useData`, you also prevent someone working on the `ShippingForm` component from adding [unnecessary dependencies](../removing-effect-dependencies/) to it.

With time, most of your app's Effects will be inside custom Hooks. **Keep your custom Hooks focused on concrete high-level use cases.** Start by choosing your custom Hook's name. If you struggle to pick a clear name, it might mean that your Effect is too coupled to the rest of your component's logic, and is not yet ready to be extracted. Ideally, your custom Hook's name should be clear enough that even a person who doesn't write code often could have a good guess about what your custom Hook does, what it takes, and what it returns.

Good custom Hook names read like `useData(url)`, `useImpressionLog(eventName, extraData)`, or `useChatRoom(options)`. Avoid abstract, generic names like `useMount(fn)` that risk being misused:

```jsx
// 🔴 Avoid: lifecycle Hooks
function useMount(fn) {
  useEffect(() => {
    fn();
  }, []); // 🔴 React Hook useEffect has a missing dependency: 'fn'
}
```

**Bad custom Hooks, like `useMount`, don't fit the React paradigm well.** A custom "lifecycle" Hook like `useMount` doesn't fit the React paradigm because it makes the linter unable to catch bugs. Prefer Hooks that express a synchronization *process* rather than a lifecycle moment.

---

## There is more than one way to do it

Say you want to implement a fade-in animation using the browser [`requestAnimationFrame`](https://developer.mozilla.org/docs/Web/API/window/requestAnimationFrame) API. You might start with an Effect that sets up the animation loop. To make the code more readable, you might extract the logic into a `useFadeIn` custom Hook. You could keep the `useFadeIn` code as it is, but you could also refactor it more. For example, you could extract the logic for setting up the animation loop out of `useFadeIn` into a new custom Hook called `useAnimationLoop`. **Composing Hooks like `useFadeIn` out of other Hooks like `useAnimationLoop` is the primary way to reuse and organize logic.** However, "good" and "bad" custom Hooks is subjective. Choosing whether or not to extract a piece of code into a Hook, and how many Hooks to have, is often up to you.

Custom Hooks let you:
- Make data flow between components very explicit.
- Encourage components to focus on their intent rather than the exact implementation of Effects.
- When React adds new features, you can remove those Effects without changing any of your components. This is similar to how a [design system](https://uxdesign.cc/everything-you-need-to-know-about-design-systems-54b109851969) might benefit from extracting common styles from your components into reusable CSS classes.

---

## Recap
- Custom Hooks let you share logic between components.
- Custom Hooks must be named starting with `use` followed by a capital letter.
- Custom Hooks only share stateful logic, not state itself.
- You can pass reactive values from one Hook to another, and they stay up-to-date.
- All Hooks re-run every time your component re-renders.
- The code of your custom Hooks should be pure, like your component's code.
- Wrap event handlers received by custom Hooks into Effect Events.
- Don't create custom Hooks like `useMount`. Keep their purpose specific.
- It's up to you how and where to choose the boundaries of your custom Hooks.

---

🎉 **Congratulations!** You've completed the React "Learn" curriculum. From here, explore the [API Reference](https://react.dev/reference/react) for detailed docs on every Hook and component, and start building!

**Back to:** [Documentation Index](../../README.md).
