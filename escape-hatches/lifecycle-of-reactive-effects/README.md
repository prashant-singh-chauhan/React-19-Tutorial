# Lifecycle of Reactive Effects

> Source: https://react.dev/learn/lifecycle-of-reactive-effects · React 19.2

Effects have a different lifecycle from components. Components may mount, update, or unmount. An Effect can only do two things: to start synchronizing something, and later to stop synchronizing it. This cycle can happen multiple times if your Effect depends on props and state that change over time. React provides a linter rule to check that you've specified your Effect's dependencies correctly. This keeps your Effect synchronized to the latest props and state.

## What you'll learn
- How an Effect's lifecycle is different from a component's lifecycle
- How to think about each individual Effect in isolation
- When your Effect needs to re-synchronize, and why
- How your Effect's dependencies are determined
- What it means for a value to be reactive

---

## The lifecycle of an Effect

Every React component goes through the same lifecycle:
- A component *mounts* when it's added to the screen.
- A component *updates* when it receives new props or state, usually in response to an interaction.
- A component *unmounts* when it's removed from the screen.

**It's a good way to think about components, but *not* about Effects.** Instead, try to think about each Effect independently from your component's lifecycle. An Effect describes how to [synchronize an external system](../synchronizing-with-effects/) to the current props and state. As your code changes, synchronization will need to happen more or less often.

Consider a `ChatRoom` component that connects to a chat server:

```jsx
const serverUrl = 'https://localhost:1234';

function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => {
      connection.disconnect();
    };
  }, [roomId]);
  // ...
}
```

The body of your Effect specifies how to **start synchronizing**:

```jsx
const connection = createConnection(serverUrl, roomId);
connection.connect();
```

The cleanup function returned by your Effect specifies how to **stop synchronizing**:

```jsx
return () => {
  connection.disconnect();
};
```

Intuitively, you might think that React would **start synchronizing** when your component mounts and **stop synchronizing** when your component unmounts. However, this is not the end of the story! Sometimes, it may also be necessary to **start and stop synchronizing multiple times** while the component remains mounted.

---

## Why synchronization may need to happen more than once

Imagine this `ChatRoom` component receives a `roomId` prop that the user picks in a dropdown. Initially the user picks the `"general"` room. Your app displays the `"general"` chat room. When your component mounts, your Effect connects to `"general"`.

But later the user picks a different room in the dropdown, say `"travel"`. React needs to update the UI. **How would you keep the external chat server connection synchronized?** You'd want to:
1. **Stop** synchronizing with the old `roomId` (disconnect from `"general"`).
2. **Start** synchronizing with the new `roomId` (connect to `"travel"`).

Luckily, you've already taught React how to do both of these things! Your Effect's body specifies how to start synchronizing, and your cleanup function specifies how to stop synchronizing. All that React needs to do now is to call them in the correct order and with the correct props and state. Let's see how exactly that happens.

---

## How React re-synchronizes your Effect

Recall that your `ChatRoom` component has received a new value for its `roomId` prop. It used to be `"general"`, and now it is `"travel"`. React needs to re-synchronize your Effect to reconnect you to a different room.

To **stop synchronizing,** React will call the cleanup function that your Effect returned after connecting to the `"general"` room. Since `roomId` was `"general"`, the cleanup function disconnects from `"general"`. And then React will run the Effect that you've provided during this render. This time, `roomId` is `"travel"` so it will **start synchronizing** to the `"travel"` chat room (until its cleanup function is eventually called too). Thanks to this, you're now connected to the same room that the user chose in the UI. Every time after your component re-renders with a different `roomId`, your Effect will re-synchronize.

For example, say the user changes `roomId` from `"travel"` to `"music"`. React will again stop synchronizing your Effect by calling its cleanup function (disconnecting you from the `"travel"` room). Then it will start synchronizing again by running its body with the new `roomId` prop (connecting you to the `"music"` room). Finally, when the user goes to a different screen, `ChatRoom` unmounts. Now there is no need to stay connected at all. React will stop synchronizing your Effect one last time and disconnect you from the `"music"` chat room.

---

## Thinking from the Effect's perspective

Let's recap everything that's happened from the `ChatRoom` component's perspective:
1. `ChatRoom` mounted with `roomId` set to `"general"`.
2. `ChatRoom` updated with `roomId` set to `"travel"`.
3. `ChatRoom` updated with `roomId` set to `"music"`.
4. `ChatRoom` unmounted.

During each of these points in the component's lifecycle, your Effect did different things:
1. Your Effect connected to the `"general"` room.
2. Your Effect disconnected from the `"general"` room and connected to the `"travel"` room.
3. Your Effect disconnected from the `"travel"` room and connected to the `"music"` room.
4. Your Effect disconnected from the `"music"` room.

Now let's think about what happened from the perspective of the Effect itself. It's easier to just focus on **one start/stop cycle at a time.** You don't need to think about whether the component is mounting or updating. All you need to do is to describe how to start synchronization and how to stop it. If you do it well, your Effect will be resilient to being started and stopped as many times as it's needed.

**This might remind you of how you don't think about whether a component is mounting or updating when you write the rendering logic. You describe what should be on the screen, and React [figures out the rest.](../../adding-interactivity/render-and-commit/)**

---

## How React verifies that your Effect can re-synchronize

React verifies that your Effect can re-synchronize by forcing it to do so immediately in development if Strict Mode is on. This might remind you of opening a door and closing it an extra time to check that the door lock works. React starts and stops your Effect one extra time in development to check [you've implemented its cleanup well.](../synchronizing-with-effects/)

The main reason your Effect will re-synchronize in practice is if some data it uses has changed. In the sandbox above, change the selected chat room. Notice how, when the `roomId` changes, your Effect re-synchronizes.

---

## How React knows that it needs to re-synchronize the Effect

You might be wondering how React knew that your Effect needed to re-synchronize after `roomId` changes. It's because *you told React* that its code depends on `roomId` by including it in the [list of dependencies](../synchronizing-with-effects/):

```jsx
function ChatRoom({ roomId }) { // The roomId prop may change over time
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId); // This Effect reads roomId
    connection.connect();
    return () => {
      connection.disconnect();
    };
  }, [roomId]); // So you tell React that this Effect "depends on" roomId
  // ...
}
```

Here's how this works:
1. You knew `roomId` is a prop, which means it can change over time.
2. You knew that your Effect reads `roomId` (so its logic depends on a value that may change later).
3. This is why you specified it as your Effect's dependency (so that it re-synchronizes when `roomId` changes).

Every time after your component re-renders, React will look at the array of dependencies that you have passed. If any of the values in the array is different from the value at the same spot that you passed during the previous render, React will re-synchronize your Effect. Conversely, if all the values are the same, React will skip re-synchronizing your Effect.

---

## Each Effect represents a separate synchronization process

Resist adding unrelated logic to your Effect only because this logic needs to run at the same time as an Effect you already wrote. For example, imagine you want to send an analytics event when the user visits the room. You already have an Effect that depends on `roomId`, so you might feel tempted to add the analytics call there. But imagine you later add another dependency to this Effect that needs to re-establish the connection. Then, if this Effect re-synchronizes, it will also call `logVisit(roomId)` for the same room, which you did not intend. Logging the visit **is a separate process** from connecting. Write them as two separate Effects:

```jsx
function ChatRoom({ roomId }) {
  useEffect(() => {
    logVisit(roomId);
  }, [roomId]);

  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);
  // ...
}
```

**Each Effect in your code should represent a separate and independent synchronization process.** Deleting one Effect wouldn't break the other Effect's logic. This is a good sign that they synchronize different things, and so it made sense to split them up.

---

## Effects "react" to reactive values

Your Effect reads two variables (`serverUrl` and `roomId`), but you only specified `roomId` as a dependency:

```jsx
const serverUrl = 'https://localhost:1234'; // declared outside, never changes

function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);
  // ...
}
```

Why doesn't `serverUrl` need to be a dependency? This is because the `serverUrl` never changes due to a re-render. It's always the same no matter how many times the component re-renders and why. Since `serverUrl` is never reactive, it doesn't make sense to specify it as a dependency. After all, dependencies only do something when they change over time!

On the other hand, `roomId` may be different on a re-render. **Props, state, and other values declared inside the component are *reactive* because they're calculated during rendering and participate in the React data flow.** If `serverUrl` were a state variable, it would be reactive. Reactive values must be included in dependencies.

```jsx
function ChatRoom({ roomId, serverUrl }) { // Both are reactive props
  useEffect(() => {
    const connection = createConnection(serverUrl, roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId, serverUrl]); // ✅ Both listed as dependencies
  // ...
}
```

By including `serverUrl` as a dependency, you ensure that the Effect re-synchronizes after it changes.

> **Deep dive — Can global or mutable values be dependencies?** Mutable values (including global variables) aren't reactive. **A mutable value like `location.pathname` can't be a dependency.** It's mutable, so it can change at any time completely outside of the React rendering data flow. Changing it wouldn't trigger a re-render of your component. Therefore, even if you specified it in the dependencies, React *wouldn't know* to re-synchronize the Effect when it changes. This also breaks the rules of React because reading mutable data during rendering (which is when you calculate the dependencies) breaks [purity of rendering.](../../describing-the-ui/keeping-components-pure/) Instead, you should read and subscribe to an external mutable value with [`useSyncExternalStore`.](../you-might-not-need-an-effect/) **A mutable value like `ref.current` or things you read from it also can't be a dependency.** The ref object returned by `useRef` itself can be a dependency, but its `current` property is intentionally mutable. It lets you [keep track of something without triggering a re-render.](../referencing-values-with-refs/) But since changing it doesn't trigger a re-render, it's not a reactive value, and React won't know to re-run your Effect when it changes.

---

## What to do when you don't want to re-synchronize

You can *prove* to the linter that these values aren't reactive values, i.e. that they *can't* change as a result of a re-render. For example, if `serverUrl` and `roomId` don't depend on rendering and always have the same values, you can move them outside the component. Now they don't need to be dependencies. **You can't "choose" your dependencies. Your dependencies must include every [reactive value](#effects-react-to-reactive-values) you read in the Effect.** The linter enforces this. Sometimes this may lead to problems like infinite loops and to your Effect re-synchronizing too often. Don't fix these problems by suppressing the linter! Here's what to try instead:
- **Check that your Effect represents an independent synchronization process.** If your Effect doesn't synchronize anything, [it might be unnecessary.](../you-might-not-need-an-effect/) If it synchronizes several independent things, [split it up.](#each-effect-represents-a-separate-synchronization-process)
- **If you want to read the latest value of props or state without "reacting" to it and re-synchronizing the Effect,** you can split your Effect into a reactive part (which you'll keep in the Effect) and a non-reactive part (which you'll extract into something called an [*Effect Event*](../separating-events-from-effects/)).
- **Avoid relying on objects and functions as dependencies.** If you create objects and functions during rendering and then read them from an Effect, they will be different on every render. This will cause your Effect to re-synchronize every time. [Read more about removing unnecessary dependencies from Effects.](../removing-effect-dependencies/)

> **Pitfall:** The linter is your friend, but its powers are limited. The linter only knows when the dependencies are *wrong*. It doesn't know *the best* way to solve each case. If the linter suggests a dependency, but adding it causes a loop, it doesn't mean the linter should be ignored. It means you need to change the code inside (or outside) the Effect so that that value isn't reactive and doesn't *need* to be a dependency.

---

## Recap
- Components can mount, update, and unmount.
- Each Effect has a separate lifecycle from the surrounding component.
- Each Effect describes a separate synchronization process that can *start* and *stop*.
- When you write and read Effects, think from each individual Effect's perspective (how to start and stop synchronization) rather than from the component's perspective (how it mounts, updates, or unmounts).
- Values declared inside the component body are "reactive".
- Reactive values should re-synchronize the Effect because they can change over time.
- The linter verifies that all reactive values used inside the Effect are specified as dependencies.
- All errors flagged by the linter are legitimate. There's always a way to fix the code to not break the rules.

**Next:** [Separating Events from Effects](../separating-events-from-effects/).
