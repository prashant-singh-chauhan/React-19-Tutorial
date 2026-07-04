# Core Concepts & Data Flow

> Source: https://redux.js.org/tutorials/essentials/part-1-overview-concepts · Redux Toolkit 2.x

## What you'll learn
- The core vocabulary: state, action, reducer, store, dispatch, selector
- The rules reducers must follow (purity + immutability)
- The one-way Redux data flow

---

## The building blocks

### State
The single object that holds all the data your app needs globally. In Redux, this is the **single source of truth**.

```js
const initialState = { value: 0 };
```

### Actions
An **action** is a plain JavaScript object that describes *what happened*. It has a `type` field (a descriptive string, conventionally `"domain/eventName"`) and may carry data in a `payload` field.

```js
const incrementAction = { type: 'counter/incremented' };
const addByAmount = { type: 'counter/addedAmount', payload: 5 };
```

An **action creator** is a function that creates and returns an action object (Redux Toolkit generates these for you):

```js
const addByAmount = amount => ({ type: 'counter/addedAmount', payload: amount });
```

### Reducers
A **reducer** is a function that receives the current `state` and an `action`, decides how to update the state if necessary, and returns the new state: `(state, action) => newState`. You can think of it as an event listener which handles events based on the received action type.

> **Reducer rules — reducers must:**
> 1. Only calculate the new state value based on the `state` and `action` arguments.
> 2. **Not modify the existing state.** Instead, they must make *immutable updates*, by copying the existing state and making changes to the copied values.
> 3. **Not do any asynchronous logic, calculate random values, or cause other "side effects".**

```js
function counterReducer(state = initialState, action) {
  switch (action.type) {
    case 'counter/incremented':
      return { ...state, value: state.value + 1 };
    default:
      return state;
  }
}
```

> With **Redux Toolkit's `createSlice`**, you can write "mutating" logic (`state.value += 1`) because it uses **Immer** under the hood to convert it into safe immutable updates. More on that in [Redux Toolkit](../redux-toolkit/).

### Store
The **store** is the object that brings actions and reducers together. It holds the current application state, and is created by passing in a reducer. Its `getState()` method returns the current state value.

```js
import { configureStore } from '@reduxjs/toolkit';
const store = configureStore({ reducer: counterReducer });
console.log(store.getState()); // { value: 0 }
```

### Dispatch
The only way to update the state is to call `store.dispatch()` and pass in an action object. The store runs its reducer function and saves the new state value. **Dispatching an action is like "triggering an event"** in the application.

```js
store.dispatch({ type: 'counter/incremented' });
console.log(store.getState()); // { value: 1 }
```

### Selectors
**Selectors** are functions that know how to extract specific pieces of information from a store state value. As an application grows bigger, this can help avoid repeating logic as different parts of the app need to read the same data.

```js
const selectCounterValue = state => state.value;
const currentValue = selectCounterValue(store.getState()); // 1
```

---

## The Redux data flow

Redux uses a **"one-way data flow"** app structure:

1. **State describes the condition of the app** at a specific point in time.
2. The **UI is rendered** based on that state.
3. When something happens (such as a user clicking a button), the **state is updated** based on what occurred.
4. The **UI re-renders** based on the new state.

```
   ┌──────────────── Initial setup ────────────────┐
   │  Store created with a root reducer             │
   │  UI first renders from store.getState()        │
   └────────────────────────────────────────────────┘

   ┌──────────────────── Updates ───────────────────┐
   │  1. User interacts (e.g. clicks a button)       │
   │  2. dispatch(action)                            │
   │  3. store runs reducer(state, action)→newState  │
   │  4. store notifies subscribers                  │
   │  5. UI reads new state and re-renders           │
   └─────────────────────────────────────────────────┘
```

Specifically, for Redux:
- The store runs the root **reducer** function with the current `state` and the dispatched `action`.
- It saves the new `state` value inside.
- The store notifies all subscribed parts of the UI that the store has been updated.
- Each UI component that needs data checks whether the parts of the state they need have changed.
- Each component that sees its data changed forces a re-render with the new data.

---

## Why immutability matters

Redux expects that **all state updates are done immutably** — you never modify existing state objects/arrays; you copy them and change the copy. This is because:
- Redux (and React-Redux) detect changes by comparing object references. If you mutate the same object, the reference is unchanged and updates may be missed.
- Immutability enables time-travel debugging, undo/redo, and reliable render optimizations.

Writing immutable updates by hand (with spreads) is error-prone — which is exactly why Redux Toolkit bundles **Immer** so you can write simpler code. See the next page.

---

## Recap
- **Action:** a plain object describing *what happened* (`type` + optional `payload`).
- **Reducer:** a pure function `(state, action) => newState` that updates state immutably.
- **Store:** holds state, created from a reducer; exposes `getState()`, `dispatch()`, `subscribe()`.
- **Dispatch:** the only way to trigger a state update.
- **Selector:** a function that reads a specific slice of state.
- Redux is a strict **one-way data flow**: state → UI → action → reducer → new state → UI.
- All updates must be **immutable**.

**Next:** [Redux Toolkit](../redux-toolkit/).
