# You Might Not Need an Effect

> Source: https://react.dev/learn/you-might-not-need-an-effect · React 19.2

Effects are an escape hatch from the React paradigm. They let you "step outside" of React and synchronize your components with some external system. If there is no external system involved (for example, if you want to update a component's state when some props or state change), you shouldn't need an Effect. Removing unnecessary Effects will make your code easier to follow, faster to run, and less error-prone.

## What you'll learn
- Why and how to remove unnecessary Effects from your components
- How to cache expensive calculations without Effects
- How to reset and adjust component state without Effects
- How to share logic between event handlers
- Which logic should be moved to event handlers
- How to notify parent components about changes

---

## How to remove unnecessary Effects

There are two common cases in which you don't need Effects:

1. **You don't need Effects to transform data for rendering.** For example, suppose you want to filter a list before displaying it. You might feel tempted to write an Effect that updates a state variable when the list changes. However, this is inefficient. When you update the state, React will first call your component functions to calculate what should be on the screen. Then React will ["commit"](../../adding-interactivity/render-and-commit/) these changes to the DOM, updating the screen. Then React will run your Effects. If your Effect *also* immediately updates the state, this restarts the whole process from scratch! **To avoid the unnecessary render passes, transform all the data at the top level of your components. That code will automatically re-run whenever your props or state change.**
2. **You don't need Effects to handle user events.** For example, suppose you want to send an `/api/buy` POST request and show a notification when the user buys a product. In the Buy button click event handler, you know exactly what happened. By the time an Effect runs, you don't know *what* the user did (for example, which button was clicked). This is why you'll usually handle user events in the corresponding event handlers.

You *do* need Effects to [synchronize](../synchronizing-with-effects/) with external systems. For example, you can write an Effect that keeps a jQuery widget synchronized with the React state. You can also fetch data with Effects: for example, you can synchronize the search results with the current search query. Keep in mind that modern [frameworks](../../installation/creating-a-react-app/) provide more efficient built-in data fetching mechanisms than writing Effects directly in your components.

To help you gain the right intuition, let's look at some common concrete examples!

---

## Updating state based on props or state

When something can be calculated from the existing props or state, [don't put it in state.](../../managing-state/choosing-the-state-structure/) Instead, calculate it during rendering:

```jsx
function Form() {
  const [firstName, setFirstName] = useState('Taylor');
  const [lastName, setLastName] = useState('Swift');

  // 🔴 Avoid: redundant state and unnecessary Effect
  // const [fullName, setFullName] = useState('');
  // useEffect(() => {
  //   setFullName(firstName + ' ' + lastName);
  // }, [firstName, lastName]);

  // ✅ Good: calculated during rendering
  const fullName = firstName + ' ' + lastName;
  // ...
}
```

**When something can be calculated from the existing props or state, don't put it in state. Instead, calculate it during rendering.** This makes your code faster (you avoid the extra "cascading" updates), simpler (you remove some code), and less error-prone (you avoid bugs caused by different state variables getting out of sync with each other).

---

## Caching expensive calculations

This component computes `visibleTodos` by taking the `todos` it receives by props and filtering them according to the `filter` prop. You might feel tempted to store the result in state and update it from an Effect. This is unnecessary. Usually, this code is fine! But maybe `getFilteredTodos()` is slow, or you have a lot of `todos`. In that case you don't want to recalculate `getFilteredTodos()` if some unrelated state variable like `newTodo` has changed.

You can cache (or ["memoize"](https://en.wikipedia.org/wiki/Memoization)) an expensive calculation by wrapping it in a `useMemo` Hook:

```jsx
import { useMemo, useState } from 'react';

function TodoList({ todos, filter }) {
  const [newTodo, setNewTodo] = useState('');
  // ✅ Does not re-run getFilteredTodos() unless todos or filter change
  const visibleTodos = useMemo(() => getFilteredTodos(todos, filter), [todos, filter]);
  // ...
}
```

This tells React that you don't want the inner function to re-run unless either `todos` or `filter` have changed. React will remember the return value of `getFilteredTodos()` during the initial render. During the next renders, it will check if `todos` or `filter` are different. If they're the same as last time, `useMemo` will return the last result it has stored. But if they are different, React will call the inner function again (and store its result).

> **Note:** With the [React Compiler](../../react-compiler/react-compiler/) enabled, most of this memoization is done for you automatically, so you often won't need to write `useMemo` by hand.

> **How to tell if a calculation is expensive?** In general, unless you're creating or looping over thousands of objects, it's probably not expensive. If you want to get more confidence, you can add a console log to measure the time spent in a piece of code:
> ```js
> console.time('filter array');
> const visibleTodos = getFilteredTodos(todos, filter);
> console.timeEnd('filter array');
> ```
> If the overall logged time adds up to a significant amount (say, `1ms` or more), it might make sense to memoize that calculation.

---

## Resetting all state when a prop changes

This `ProfilePage` component receives a `userId` prop. The page contains a comment input, and you use a `comment` state variable to hold its value. One day, you notice a problem: when you navigate from one profile to another, the `comment` state does not get reset. As a result, it's easy to accidentally post a comment on a wrong user's profile. To fix the issue, you want to clear out the `comment` state variable whenever the `userId` changes.

Instead of an Effect, you can tell React that each user's profile is conceptually a *different* profile by giving it an explicit `key`:

```jsx
export default function ProfilePage({ userId }) {
  return (
    <Profile
      userId={userId}
      key={userId}
    />
  );
}

function Profile({ userId }) {
  // ✅ This and any other state below will reset on key change automatically
  const [comment, setComment] = useState('');
  // ...
}
```

Normally, React preserves the state when the same component is rendered in the same spot. **By passing `userId` as a `key` to the `Profile` component, you're asking React to treat two `Profile` components with different `userId` as two different components that should not share any state.** Whenever the key (which you've set to `userId`) changes, React will recreate the DOM and [reset the state](../../managing-state/preserving-and-resetting-state/) of the `Profile` component and all of its children.

---

## Adjusting some state when a prop changes

Sometimes, you might want to reset or adjust a part of the state on a prop change, but not all of it. In the rare case that you can't find a better solution, you can update the state *during rendering*:

```jsx
function List({ items }) {
  const [isReverse, setIsReverse] = useState(false);
  const [selection, setSelection] = useState(null);

  // Better: Adjust the state while rendering
  const [prevItems, setPrevItems] = useState(items);
  if (items !== prevItems) {
    setPrevItems(items);
    setSelection(null);
  }
  // ...
}
```

When you update the state during rendering, React will re-render that component immediately after your component exits with a `return` statement, and before rendering the children. This way, children don't need to render twice. Storing information from previous renders like this can be hard to understand, but it's better than updating the same state in an Effect. Although this pattern is more efficient than an Effect, most components shouldn't need it either. **No matter how you do it, adjusting state based on props or other state makes your data flow more difficult to understand and debug.** Always check whether you can [reset all state with a key](#resetting-all-state-when-a-prop-changes) or [calculate everything during rendering](#updating-state-based-on-props-or-state) instead.

---

## Sharing logic between event handlers

Suppose you have a product page with two buttons (Buy and Checkout) that both let you buy that product. You want to show a notification whenever the user puts a product in the cart. Adding the notification call to both buttons' click handlers feels repetitive, so you might be tempted to place this logic in an Effect. But this Effect is unnecessary — and it will likely cause bugs. For example, if your app "remembers" the shopping cart between page reloads, the notification will appear again when the page loads. **When you're not sure whether some code should be in an Effect or in an event handler, ask yourself *why* this code needs to run. Use Effects only for code that should run *because* the component was displayed to the user.** Because adding to the cart is caused by the user *clicking a button*, the notification should be in a shared function called from both handlers:

```jsx
function buyProduct() {
  addToCart(product);
  showNotification(`Added ${product.name} to the shopping cart!`);
}

function handleBuyClick() {
  buyProduct();
}

function handleCheckoutClick() {
  buyProduct();
  navigateTo('/checkout');
}
```

---

## Sending a POST request

This `Form` component sends two kinds of POST requests. It sends an analytics event when it mounts. And when you fill in the form and click the Submit button, it sends a POST request to the `/api/register` endpoint. The analytics POST request should remain in an Effect (it should fire *because* the form was displayed). However, the `/api/register` POST request is not caused by the form being *displayed* — you only want to send the request at one specific moment: when the user presses the button. It should only happen *on that particular interaction*. Keep it in the event handler:

```jsx
function Form() {
  const [firstName, setFirstName] = useState('');
  const [lastName, setLastName] = useState('');

  // ✅ Good: This logic should run because the component was displayed
  useEffect(() => {
    post('/analytics/event', { eventName: 'visit_form' });
  }, []);

  function handleSubmit(e) {
    e.preventDefault();
    // ✅ Good: Event-specific logic is in the event handler
    post('/api/register', { firstName, lastName });
  }
  // ...
}
```

---

## Chains of computations

Sometimes you might feel tempted to chain Effects that each adjust a piece of state based on other state. There are two problems with this approach. The first problem is that it is very inefficient: the component (and its children) have to re-render between each `set` call in the chain. The second, even worse problem is that it makes your code very fragile. Whenever possible, calculate what you can during rendering, and adjust the state in the event handler.

---

## Initializing the application

Some logic should only run once when the app loads. You might be tempted to place it in an Effect in the top-level component. However, in development it will run twice, which can cause problems (e.g. it might invalidate an authentication token). To ensure some logic runs only once per app load, add a top-level variable to track whether it has already executed, or run it at the module level (outside of components entirely):

```jsx
if (typeof window !== 'undefined') {
  // ✅ Only runs once per app load
  checkAuthToken();
  loadDataFromLocalStorage();
}
```

---

## Notifying parent components about state changes

Instead of updating a child's state and telling the parent about it in an Effect, do both things in the same event handler and [lift the state up](../../managing-state/sharing-state-between-components/) if the parent needs to control it:

```jsx
function Toggle({ onChange }) {
  const [isOn, setIsOn] = useState(false);

  function updateToggle(nextIsOn) {
    // ✅ Good: Perform all updates during the event that caused them
    setIsOn(nextIsOn);
    onChange(nextIsOn);
  }

  function handleClick() {
    updateToggle(!isOn);
  }
  // ...
}
```

This ensures that both the child component and its parent component update their state within the same event. React [batches updates](../../adding-interactivity/queueing-a-series-of-state-updates/) from different components together, so there will only be a single render pass.

---

## Passing data to the parent

Data should flow **down** in React. When child components fetch data and pass it up to a parent in an Effect, the data flow becomes very difficult to trace. Instead, if the parent needs the data, let the parent fetch it and pass it down to the child. It keeps the data flow straightforward and predictable.

---

## Subscribing to an external store

Sometimes, your components may need to subscribe to some data outside of the React state. This data could be from a third-party library or a built-in browser API. Since this data can change without React's knowledge, you need to manually subscribe your components to it. Although it's common to do this with an Effect, React has a purpose-built Hook for subscribing to an external store that is preferred instead: `useSyncExternalStore`.

```jsx
import { useSyncExternalStore } from 'react';

function subscribe(callback) {
  window.addEventListener('online', callback);
  window.addEventListener('offline', callback);
  return () => {
    window.removeEventListener('online', callback);
    window.removeEventListener('offline', callback);
  };
}

function useOnlineStatus() {
  return useSyncExternalStore(
    subscribe,               // React won't resubscribe as long as you pass the same function
    () => navigator.onLine,  // How to get the value on the client
    () => true               // How to get the value on the server
  );
}
```

This approach is less error-prone than manually syncing mutable data to React state with an Effect.

---

## Fetching data

Many apps use Effects to kick off data fetching. If you use an Effect for this, remember to add a cleanup function to ignore stale responses and avoid [race conditions](../synchronizing-with-effects/):

```jsx
useEffect(() => {
  let ignore = false;
  fetchResults(query, page).then(json => {
    if (!ignore) {
      setResults(json);
    }
  });
  return () => {
    ignore = true;
  };
}, [query, page]);
```

Writing fetching logic in Effects gets repetitive and makes it easy to miss optimizations like caching and server rendering. **It's easier to use a [custom Hook](../reusing-logic-with-custom-hooks/) — or, even better, your framework's data-fetching mechanism.**

---

## Recap
- If you can calculate something during render, you don't need an Effect.
- To cache expensive calculations, add `useMemo` instead of `useEffect`.
- To reset the state of an entire component tree, pass a different `key` to it.
- To reset a particular bit of state in response to a prop change, set it during rendering.
- Code that runs because a component was *displayed* should be in Effects, the rest should be in events.
- If you need to update the state of several components, it's better to do it during a single event.
- Whenever you try to synchronize state variables in different components, consider lifting state up.
- You can fetch data with Effects, but you need to implement cleanup to avoid race conditions.

**Next:** [Lifecycle of Reactive Effects](../lifecycle-of-reactive-effects/).
