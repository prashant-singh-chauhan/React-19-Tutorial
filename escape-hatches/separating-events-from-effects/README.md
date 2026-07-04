# Separating Events from Effects

> Source: https://react.dev/learn/separating-events-from-effects · React 19.2

Event handlers only re-run when you perform the same interaction again. Unlike event handlers, Effects re-synchronize if some value they read, like a prop or a state variable, is different from what it was during the last render. Sometimes, you also want a mix of both behaviors: an Effect that re-runs in response to some values but not others. This page will teach you how to do that.

> **React 19.2:** The `useEffectEvent` Hook described here is now **stable**. In older versions it was available as `experimental_useEffectEvent`.

## What you'll learn
- How to choose between an event handler and an Effect
- Why Effects are reactive, and event handlers are not
- What to do when you want a part of your Effect's code to not be reactive
- What Effect Events are, and how to extract them from your Effects
- How to read the latest props and state from Effects using Effect Events

---

## Choosing between event handlers and Effects

First, let's recap the difference between event handlers and Effects. Imagine you're implementing a chat room component. Your requirements look like this:
1. Your component should automatically connect to the selected chat room.
2. When you click the "Send" button, it should send a message to the chat.

Let's say you've already implemented the code for them, but you're not sure where to put it. Should you use event handlers or Effects? Every time you need to answer this question, consider [*why* the code needs to run.](../you-might-not-need-an-effect/)

### Event handlers run in response to specific interactions

From the user's perspective, sending a message should happen *because* the particular "Send" button was clicked. The user would be rather upset if you sent their message at any other time or for any other reason. This is why sending a message should be an event handler. Event handlers let you handle specific interactions:

```jsx
function handleSendClick() {
  sendMessage(message);
}
```

With an event handler, you can be sure that `sendMessage(message)` will *only* run if the user presses the button.

### Effects run whenever synchronization is needed

Recall that you also need to keep the component connected to the chat room. Where does that code go? The *reason* to run this code is not some particular interaction. It doesn't matter why or how the user navigated to the chat room screen. Now that they're looking at it and could interact with it, the component needs to stay connected to the selected chat server. Even if the chat room component was the initial screen of your app, and the user has not performed any interactions at all, you would *still* need to connect. This is why it's an Effect:

```jsx
useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.connect();
  return () => {
    connection.disconnect();
  };
}, [roomId]);
```

With this code, you can be sure that there is always an active connection to the currently selected chat server, *regardless* of the specific interactions performed by the user.

---

## Reactive values and reactive logic

Intuitively, you could say that event handlers are always triggered "manually", for example by clicking a button. Effects, on the other hand, are "automatic": they run and re-run as often as it's needed to stay synchronized. There is a more precise way to think about this. Props, state, and variables declared inside your component's body are called **reactive values.**

```jsx
function ChatRoom({ roomId }) { // roomId is reactive
  const [message, setMessage] = useState(''); // message is reactive
  // ...
}
```

Reactive values like `roomId` and `message` can change due to a re-render. **Event handlers and Effects respond to changes differently:**
- **Logic inside event handlers is *not reactive*.** It will not run again unless the user performs the same interaction (e.g. a click) again. Event handlers can read reactive values without "reacting" to their changes.
- **Logic inside Effects is *reactive*.** If your Effect reads a reactive value, [you have to specify it as a dependency.](../lifecycle-of-reactive-effects/) Then, if a re-render causes that value to change, React will re-run your Effect's logic with the new value.

---

## Extracting non-reactive logic out of Effects

Things get more tricky when you want to mix reactive logic with non-reactive logic. For example, imagine that you want to show a notification when the user connects to the chat. You read the current theme (dark or light) from the props so that you can show the notification in the correct color:

```jsx
function ChatRoom({ roomId, theme }) {
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on('connected', () => {
      showNotification('Connected!', theme);
    });
    connection.connect();
    return () => connection.disconnect();
  }, [roomId, theme]); // ✅ All dependencies declared
  // ...
}
```

But `theme` is a reactive value, so it must be specified as a dependency. This means that **the chat re-connects every time you switch between the dark and the light theme!** This isn't a great user experience. In other words, you *don't* want the reconnection logic to be reactive with respect to `theme`. You need a way to separate this non-reactive logic from the reactive Effect around it.

### Declaring an Effect Event

Use a special Hook called `useEffectEvent` to extract this non-reactive logic out of your Effect:

```jsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, theme }) {
  const onConnected = useEffectEvent(() => {
    showNotification('Connected!', theme);
  });

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.on('connected', () => {
      onConnected();
    });
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]); // ✅ All dependencies declared — theme is NOT a dependency
  // ...
}
```

Here, `onConnected` is called an **Effect Event.** It's a part of your Effect logic, but it behaves a lot more like an event handler. **The logic inside it is not reactive, and it always "sees" the latest values of your props and state.** Now that the call to `showNotification` is inside `onConnected`, you can remove `theme` from your Effect's dependencies. It's no longer reactive, so a change to `theme` will not make the chat reconnect. As a result, the chat won't re-connect when you change the theme, but the notification will still show in the correct color.

### Reading latest props and state with Effect Events

Effect Events let you fix many patterns where you might be tempted to suppress the dependency linter. For example, say you have an Effect to log the page visits. You want to include `numberOfItems` in the log, but you don't want the visit to be logged again every time `numberOfItems` changes:

```jsx
function Page({ url }) {
  const { items } = useContext(ShoppingCartContext);
  const numberOfItems = items.length;

  const onVisit = useEffectEvent(visitedUrl => {
    logVisit(visitedUrl, numberOfItems); // reads latest numberOfItems, non-reactively
  });

  useEffect(() => {
    onVisit(url);
  }, [url]); // ✅ Only re-runs when url changes
  // ...
}
```

Here, `url` is reactive (a new visit should be logged each time it changes), but `numberOfItems` should only be *read* at the latest value, not "reacted to". By moving `numberOfItems` into an Effect Event, the visit is only logged when the `url` changes.

> **Note:** You could try to call `onVisit()` with no argument, and read `url` inside it. This would work, but it's better to pass `url` to the Effect Event explicitly. **By passing `url` as an argument to your Effect Event, you are saying that visiting a page with a different `url` constitutes a separate "event" from the user's perspective.** The `visitedUrl` is a *part* of the event that happened. Its dependencies also make the intent clearer.

---

## Limitations of Effect Events

Effect Events are very limited in how you can use them:
- **Only call them from inside Effects.**
- **Never pass them to other components or Hooks.**

For example, don't declare and pass an Effect Event like this:

```jsx
function Timer() {
  const [count, setCount] = useState(0);

  const onTick = useEffectEvent(() => {
    setCount(count + 1);
  });

  useTimer(onTick, 1000); // 🔴 Avoid: Passing Effect Events

  return <h1>{count}</h1>;
}
```

Instead, always declare Effect Events directly next to the Effects that use them:

```jsx
function Timer() {
  const [count, setCount] = useState(0);
  useTimer(() => {
    setCount(count + 1);
  }, 1000);
  return <h1>{count}</h1>;
}

function useTimer(callback, delay) {
  const onTick = useEffectEvent(() => {
    callback();
  });

  useEffect(() => {
    const id = setInterval(() => {
      onTick(); // ✅ Good: Only called locally inside an Effect
    }, delay);
    return () => clearInterval(id);
  }, [delay]); // No need to specify "onTick" (an Effect Event) as a dependency
}
```

Effect Events are non-reactive "pieces" of your Effect code. They should be next to the Effect using them.

---

## Recap
- Event handlers run in response to specific interactions.
- Effects run whenever synchronization is needed.
- Logic inside event handlers is not reactive.
- Logic inside Effects is reactive.
- You can move non-reactive logic from Effects into Effect Events.
- Only call Effect Events from inside Effects.
- Don't pass Effect Events to other components or Hooks.

**Next:** [Removing Effect Dependencies](../removing-effect-dependencies/).
