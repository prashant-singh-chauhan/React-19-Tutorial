# React-Redux

> Source: https://react-redux.js.org · React-Redux 9.x · React 19.2

Redux itself is UI-agnostic. **React-Redux** is the official package that lets your React components interact with a Redux store: read state, and dispatch actions. It's maintained by the Redux team and kept in sync with React's latest features.

## What you'll learn
- Making the store available with `<Provider>`
- Reading state with `useSelector`
- Dispatching actions with `useDispatch`
- Performance considerations

---

## Providing the store: `<Provider>`

Wrap your app (usually at the very top) in `<Provider>` and pass it the store. This makes the store available to every component below via React Context — without prop drilling.

```jsx
import { createRoot } from 'react-dom/client';
import { Provider } from 'react-redux';
import { store } from './app/store';
import App from './App';

createRoot(document.getElementById('root')).render(
  <Provider store={store}>
    <App />
  </Provider>
);
```

---

## Reading state: `useSelector`

The `useSelector` Hook lets a component extract data from the Redux store state, using a selector function.

```jsx
import { useSelector } from 'react-redux';

function CounterValue() {
  const count = useSelector(state => state.counter.value);
  return <div>{count}</div>;
}
```

Key behaviors:
- The selector runs whenever the component renders, and also every time an action is dispatched.
- **React-Redux compares the previous and new selector return value.** If they're different, the component re-renders. If they're the same (by reference `===`), the component does **not** re-render.
- Prefer selecting the *smallest* piece of data you need. Selecting `state.counter.value` (a number) is better than selecting `state.counter` (a new object could cause extra renders).

> **Pitfall — new references cause extra re-renders.** If a selector returns a *new* object/array every time (e.g. `state => state.items.filter(...)` or `state => ({ a, b })`), React-Redux will see it as "changed" on every dispatch and re-render needlessly. Fix this by:
> - Selecting primitives separately with multiple `useSelector` calls, **or**
> - Using a **memoized selector** (e.g. `createSelector` from Reselect, which is re-exported by Redux Toolkit), **or**
> - Passing a custom equality function like `shallowEqual` as the second argument: `useSelector(selectItems, shallowEqual)`.

### Memoized selectors with `createSelector`

```jsx
import { createSelector } from '@reduxjs/toolkit';

const selectItems = state => state.todos.items;
const selectFilter = state => state.todos.filter;

export const selectVisibleTodos = createSelector(
  [selectItems, selectFilter],
  (items, filter) => items.filter(item => item.status === filter)
);
```

`createSelector` only recomputes (and returns a new reference) when its inputs change, avoiding wasted renders.

---

## Dispatching actions: `useDispatch`

The `useDispatch` Hook returns the store's `dispatch` function. Use it to dispatch actions in event handlers.

```jsx
import { useDispatch, useSelector } from 'react-redux';
import { increment, decrement, incrementByAmount } from './counterSlice';

function Counter() {
  const count = useSelector(state => state.counter.value);
  const dispatch = useDispatch();

  return (
    <div>
      <button onClick={() => dispatch(decrement())}>-</button>
      <span>{count}</span>
      <button onClick={() => dispatch(increment())}>+</button>
      <button onClick={() => dispatch(incrementByAmount(5))}>+5</button>
    </div>
  );
}
```

Note you call the action creator (`increment()`) and dispatch its result. `dispatch` has a stable identity across renders, so it's safe to omit from `useEffect` dependency arrays (though including it is harmless).

---

## The full loop, end to end

```jsx
// counterSlice.js
import { createSlice } from '@reduxjs/toolkit';
const counterSlice = createSlice({
  name: 'counter',
  initialState: { value: 0 },
  reducers: {
    increment: state => { state.value += 1; },
    decrement: state => { state.value -= 1; },
  },
});
export const { increment, decrement } = counterSlice.actions;
export default counterSlice.reducer;

// Counter.jsx
import { useSelector, useDispatch } from 'react-redux';
import { increment, decrement } from './counterSlice';

export function Counter() {
  const value = useSelector(state => state.counter.value);
  const dispatch = useDispatch();
  return (
    <>
      <button onClick={() => dispatch(decrement())}>-</button>
      {value}
      <button onClick={() => dispatch(increment())}>+</button>
    </>
  );
}
```

Clicking a button → dispatches an action → the slice reducer updates state → React-Redux notices the selected value changed → the component re-renders with the new value.

---

## TypeScript: typed hooks

With TypeScript, create pre-typed versions of the hooks once and reuse them, so you don't repeat type annotations:

```ts
// app/hooks.ts
import { useDispatch, useSelector } from 'react-redux';
import type { RootState, AppDispatch } from './store';

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

Where `RootState` and `AppDispatch` are inferred from the store:

```ts
export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

---

## The old `connect` API

Before hooks, components connected to the store using the `connect()` higher-order component with `mapStateToProps`/`mapDispatchToProps`. It still works and appears in older codebases, but **the hooks API (`useSelector`/`useDispatch`) is now the recommended approach** for new code — it's simpler and works better with function components.

---

## Recap
- `<Provider store={store}>` makes the store available to the whole component tree.
- `useSelector(selectorFn)` reads a slice of state and re-renders when that value changes.
- `useDispatch()` returns `dispatch`; call it with an action creator's result to update state.
- Select the smallest data possible; use `createSelector` or `shallowEqual` to avoid extra renders.
- Create pre-typed `useAppSelector`/`useAppDispatch` hooks in TypeScript projects.
- The `connect` HOC still works but hooks are preferred for new code.

**Next:** [Async Logic & Thunks](../async-logic-and-thunks/).
