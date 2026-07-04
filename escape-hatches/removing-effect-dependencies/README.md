# Removing Effect Dependencies

> Source: https://react.dev/learn/removing-effect-dependencies · React 19.2

When you write an Effect, the linter will verify that you've included every reactive value (like props and state) that the Effect reads in the list of your Effect's dependencies. This ensures that your Effect remains synchronized with the latest props and state of your component. Unnecessary dependencies may cause your Effect to run too often, or even create an infinite loop. Follow this guide to review and remove unnecessary dependencies from your Effects.

## What you'll learn
- How to fix infinite Effect dependency loops
- What to do when you want to remove a dependency
- How to read a value from your Effect without "reacting" to it
- How and why to avoid object and function dependencies
- Why suppressing the dependency linter is dangerous, and what to do instead

---

## Dependencies should match the code

When you write an Effect, you first specify how to [start and stop](../lifecycle-of-reactive-effects/) whatever you want your Effect to be doing:

```jsx
useEffect(() => {
  const connection = createConnection(serverUrl, roomId);
  connection.connect();
  return () => connection.disconnect();
}, []); // 🔴 linter error: React Hook useEffect has a missing dependency: 'roomId'
```

Then, if you leave the Effect dependencies empty (`[]`), but the Effect reads `roomId` (a reactive value), the linter will suggest the right dependencies. Fill them in:

```jsx
}, [roomId]); // ✅ All dependencies declared
```

**Effects "react" to reactive values.** Since `roomId` is a reactive value (it can change due to a re-render), the linter verifies that you've specified it as a dependency. If `roomId` receives a different value, React will re-synchronize your Effect. This ensures that the chat stays connected to the selected room and "reacts" to the dropdown.

> **Pitfall — To remove a dependency, prove that it's not a dependency.** Notice that you can't "choose" the dependencies of your Effect. Every reactive value used by your Effect's code must be declared in your dependency list. To remove a dependency, you need to "prove" to the linter that it *doesn't need* to be a dependency. For example, you can move `roomId` out of your component to prove that it's not reactive and won't change on re-renders.

---

## To remove a dependency, prove that it's not a dependency

You can't choose the dependencies. If you want to change the dependencies, change the surrounding code. Think of it this way: **the dependency list is not written by you — it is *determined* by the code inside the Effect.** To change the dependency list, change the code.

This might feel like solving an equation. You might start with a goal (for example, to remove a dependency), and you need to "find" the code matching that goal. Not everyone finds solving equations fun, and the same thing could be said about writing Effects! Luckily, there's a list of common recipes that you can try below.

> **Pitfall — Suppressing the linter leads to very confusing bugs.** You might have seen code that suppresses the linter like this:
> ```jsx
> useEffect(() => {
>   // ...
>   // 🔴 Avoid suppressing the linter like this:
>   // eslint-disable-next-line react-hooks/exhaustive-deps
> }, []);
> ```
> When dependencies don't match the code, there is a very high risk of introducing bugs. By suppressing the linter, you "lie" to React about the values your Effect depends on. **Instead, use the techniques below.**

---

## Should this code move to an event handler?

The first thing you should think about is whether this code should be an Effect at all. Imagine a form. On submit, you set the `submitted` state variable to `true`. You need to send a POST request and show a notification. You've put this logic inside an Effect that "reacts" to `submitted` being `true`. When you later read the theme in this Effect, the linter tells you to add `theme` as a dependency. But this causes a bug: if `theme` changes, the notification shows again! The problem is that this shouldn't be an Effect in the first place. You want to send this POST request and show the notification in response to *submitting the form*, which is a particular interaction. To run some code in response to a particular interaction, put that logic directly into the corresponding event handler:

```jsx
function handleSubmit() {
  post('/api/register');
  showNotification('Successfully registered!', theme);
}
```

Now that the code is in an event handler, it's not reactive — so it will only run when the user submits the form. Read more about [choosing between event handlers and Effects](../separating-events-from-effects/).

---

## Is your Effect doing several unrelated things?

The next question you should ask yourself is whether your Effect is doing several unrelated things. Imagine an Effect that fetches two things (a list of cities based on country, and a list of areas based on city) in a single Effect. Because the Effect uses both `country` and `city`, changing the `city` refetches the cities list unnecessarily. **Each Effect should represent an independent synchronization process.** Split them into two Effects, each with its own dependencies:

```jsx
useEffect(() => {
  // fetch cities based on country
}, [country]);

useEffect(() => {
  // fetch areas based on city
}, [city]);
```

Now deleting one Effect won't break the logic of the other. This is a good sign that they synchronize different things, so it made sense to split them.

---

## Are you reading some state to calculate the next state?

Imagine a chat that appends every received message to a list of messages:

```jsx
function ChatRoom({ roomId }) {
  const [messages, setMessages] = useState([]);
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    connection.on('message', (receivedMessage) => {
      setMessages([...messages, receivedMessage]); // 🔴 reads messages
    });
    return () => connection.disconnect();
  }, [roomId, messages]); // 🔴 reconnects on every new message!
  // ...
}
```

Since `messages` is a reactive value read by an Effect, it must be a dependency. But that causes the Effect to re-synchronize on every message. To fix it, don't read `messages` inside the Effect. Instead, pass an [updater function](../../adding-interactivity/queueing-a-series-of-state-updates/) to `setMessages`:

```jsx
connection.on('message', (receivedMessage) => {
  setMessages(msgs => [...msgs, receivedMessage]); // ✅ doesn't read messages
});
// ...
}, [roomId]); // ✅ messages no longer a dependency
```

Notice how your Effect does not read the `messages` variable at all now. You only need to pass an updater function like `msgs => [...msgs, receivedMessage]`. React puts your updater function in a queue and will provide the `msgs` argument to it during the next render. This is why the Effect itself doesn't need to depend on `messages` anymore.

---

## Do you want to read a value without "reacting" to its changes?

Suppose that you want to play a sound when the user receives a new message, unless `isMuted` is `true`. Since `isMuted` is reactive, it would have to be a dependency, causing a reconnection when it changes. You *don't* want your chat to reconnect every time you mute/unmute. To keep this logic non-reactive, extract an [Effect Event](../separating-events-from-effects/):

```jsx
import { useEffect, useEffectEvent } from 'react';

function ChatRoom({ roomId, isMuted }) {
  const [messages, setMessages] = useState([]);

  const onMessage = useEffectEvent(receivedMessage => {
    setMessages(msgs => [...msgs, receivedMessage]);
    if (!isMuted) {
      playSound();
    }
  });

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    connection.on('message', (receivedMessage) => {
      onMessage(receivedMessage);
    });
    return () => connection.disconnect();
  }, [roomId]); // ✅ isMuted is read non-reactively, so it isn't a dependency
  // ...
}
```

Effect Events let you split an Effect into reactive parts (which should re-run in response to reactive values and their changes) and non-reactive parts (which only read their latest values).

---

## Does some reactive value change unintentionally?

Sometimes, you *do* want your Effect to "react" to a certain value, but that value changes more often than you'd like — and might not reflect any actual change from the user's perspective. For example, imagine that you create an `options` object in the body of your component, and then read that object from inside your Effect:

```jsx
function ChatRoom({ roomId }) {
  const [message, setMessage] = useState('');
  const options = { // 🔴 A new object created on every render
    serverUrl: serverUrl,
    roomId: roomId
  };

  useEffect(() => {
    const connection = createConnection(options);
    connection.connect();
    return () => connection.disconnect();
  }, [options]); // 🔴 This dependency changes on every render
  // ...
}
```

This object is declared in the component body, so it's a [reactive value](../lifecycle-of-reactive-effects/). When you read it inside an Effect, you have to declare it as a dependency. But since **objects are compared by identity** (not by their contents), and a new `options` object is created on *every* render, React thinks the dependency changed *every time*. This makes the Effect re-synchronize after every re-render — even a re-render caused by typing into the message input, which shouldn't reconnect the chat!

**To fix this, avoid using an object created during rendering as a dependency. Instead, move the object creation *inside* the Effect:**

```jsx
useEffect(() => {
  const options = { // ✅ Created inside the Effect
    serverUrl: serverUrl,
    roomId: roomId
  };
  const connection = createConnection(options);
  connection.connect();
  return () => connection.disconnect();
}, [roomId]); // ✅ Only reactive primitive values
```

Now that `options` is declared inside your Effect, it is no longer a dependency of your Effect. Instead, the only reactive value used by your Effect is `roomId`. Since `roomId` is not an object or function, you can be sure that it won't be *unintentionally* different. This is why it can be a dependency.

### The same applies to functions

The same principle applies to functions created during rendering. There's nothing wrong with creating functions during rendering; you just need to avoid making them dependencies. To avoid a function being a dependency, either move it inside the Effect or move it outside the component. If it needs to read reactive values, wrap the non-reactive parts in an Effect Event.

> **Deep dive — Reading primitive values from objects:** Sometimes, you may receive an object from props. If a parent component creates the object during rendering, your Effect will depend on it and re-synchronize on every parent re-render. To avoid this, read the necessary information out of the object *outside* the Effect, and specify those primitive values as dependencies:
> ```jsx
> function ChatRoom({ options }) {
>   const { roomId, serverUrl } = options; // ✅ Read primitives
>   useEffect(() => {
>     const connection = createConnection({ roomId, serverUrl });
>     connection.connect();
>     return () => connection.disconnect();
>   }, [roomId, serverUrl]); // ✅ Primitive dependencies
> }
> ```
> This might feel a bit repetitive (reading some values from an object outside an Effect, and then creating an object with the same values inside the Effect). But it makes it very explicit what information your Effect *actually* depends on. Reading `options.roomId` and `options.serverUrl` too late (i.e. during render) is fine because they are primitives.

---

## Recap
- Dependencies should always match the code.
- When you're not happy with your dependencies, what you need to edit is the *code*.
- Suppressing the linter leads to very confusing bugs, and you should always avoid it.
- To remove a dependency, you need to "prove" to the linter that it's not necessary.
- If some code should run in response to a specific interaction, move that code to an event handler.
- If different parts of your Effect should re-run for different reasons, split it into several Effects.
- If you want to update some state based on the previous state, pass an updater function.
- If you want to read the latest value without "reacting" to it, extract an Effect Event from your Effect.
- In JavaScript, objects and functions are considered different if they were created at different times.
- Try to avoid object and function dependencies. Move them outside the component or inside the Effect.

**Next:** [Reusing Logic with Custom Hooks](../reusing-logic-with-custom-hooks/).
