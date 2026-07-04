# Redux Toolkit

> Source: https://redux.js.org/tutorials/essentials/part-2-app-structure · Redux Toolkit 2.x

**Redux Toolkit (RTK)** is the official, opinionated, batteries-included toolset for efficient Redux development. It's the standard way to write Redux logic. RTK was built to solve three common concerns with the original Redux:
- *"Configuring a Redux store is too complicated."*
- *"I have to add a lot of packages to get Redux to do anything useful."*
- *"Redux requires too much boilerplate code."*

## What you'll learn
- `configureStore` — creating a store with good defaults
- `createSlice` — reducers + actions in one step (with Immer)
- How the pieces fit into a real app structure

---

## `configureStore`

`configureStore` wraps the core Redux `createStore` with helpful defaults. It automatically:
- Combines your slice reducers into the root reducer.
- Adds the **thunk** middleware for async logic.
- Adds development checks for accidental **mutations** and **non-serializable** values.
- Enables the **Redux DevTools Extension** integration.

```js
// app/store.js
import { configureStore } from '@reduxjs/toolkit';
import counterReducer from '../features/counter/counterSlice';
import usersReducer from '../features/users/usersSlice';

export const store = configureStore({
  reducer: {
    counter: counterReducer,
    users: usersReducer,
  },
});
```

The keys you pass to `reducer` define the shape of your state: `state.counter` and `state.users`.

---

## `createSlice`

`createSlice` is the heart of RTK. You give it a **name**, an **initial state**, and an object of **reducer functions**, and it automatically generates:
- An action creator for each reducer.
- Action type strings based on the slice name.
- The slice reducer itself.

```js
// features/counter/counterSlice.js
import { createSlice } from '@reduxjs/toolkit';

const initialState = { value: 0 };

const counterSlice = createSlice({
  name: 'counter',
  initialState,
  reducers: {
    increment(state) {
      // ✅ "Mutating" logic is safe here thanks to Immer
      state.value += 1;
    },
    decrement(state) {
      state.value -= 1;
    },
    incrementByAmount(state, action) {
      state.value += action.payload;
    },
  },
});

// Auto-generated action creators
export const { increment, decrement, incrementByAmount } = counterSlice.actions;

// The reducer to register in the store
export default counterSlice.reducer;
```

### Immer: "mutating" code that's actually immutable

Normally, mutating state in a reducer is a bug. But `createSlice` uses the **Immer** library internally. Immer gives your reducer a special *draft* version of the state that records your "mutations", then produces a correct, brand-new immutable state from them. This means you can write:

```js
state.value += 1;
state.items.push(newItem);
state.user.name = 'Ada';
```

...and Redux Toolkit turns it into safe immutable updates behind the scenes. This dramatically reduces the spread-operator boilerplate that plagued classic Redux.

> **Pitfall:** The "you can mutate" rule *only* applies inside `createSlice`/`createReducer` (i.e. where Immer is active). It does **not** apply to plain reducers you write yourself, or to state you touch outside of reducers. Also: don't both mutate the draft *and* return a new value from the same reducer — do one or the other.

---

## `createAction` and `createReducer` (lower level)

`createSlice` is built on two lower-level utilities you can also use directly:
- `createAction(type)` — returns an action creator for a given type string.
- `createReducer(initialState, builder => {...})` — builds a reducer with Immer support using a "builder callback".

You rarely need these directly; `createSlice` covers most cases. They're useful when actions are shared across slices.

---

## Typical feature-folder structure

RTK encourages a **"feature folder"** structure, where all the Redux logic for a given feature lives in a single "slice" file:

```
src/
├── app/
│   └── store.js            ← configureStore
├── features/
│   ├── counter/
│   │   ├── counterSlice.js ← createSlice (state + reducers + actions)
│   │   └── Counter.jsx     ← React component using the slice
│   └── users/
│       ├── usersSlice.js
│       └── UsersList.jsx
└── index.js                ← <Provider store={store}>
```

This co-locates state, update logic, and action creators, making features easy to find and reason about.

---

## Putting it together

```js
// index.js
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

Now any component in the app can read `state.counter.value` and dispatch `increment()`. How components connect to the store is covered next.

---

## Recap
- **Redux Toolkit** is the standard way to write Redux; it removes boilerplate.
- `configureStore` sets up the store with good defaults (thunk, DevTools, dev checks).
- `createSlice` generates a reducer plus matching action creators from one definition.
- RTK bundles **Immer**, so you can write "mutating" update code inside slice reducers.
- Organize code by **feature folders**, each with its own slice file.

**Next:** [React-Redux](../react-redux/).
