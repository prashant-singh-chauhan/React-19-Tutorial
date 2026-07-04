# Redux (with Redux Toolkit)

> Source: https://redux.js.org · Redux Toolkit 2.x · React-Redux 9.x
>
> **Not part of React itself.** Redux is a separate, third-party state-management library. This section is an add-on to the [React v19.2 Learn docs](../README.md).

Redux is a predictable state container for JavaScript apps. It gives you a single, centralized **store** for application state, with strict rules about how that state can be updated. **Redux Toolkit (RTK)** is the official, recommended way to write Redux logic today — it removes most of the boilerplate the original Redux was known for.

> ⚠️ **You often don't need Redux.** For most apps, React's built-in `useState`, `useReducer`, and Context are enough. Reach for Redux when you have a lot of app-wide state, updated frequently from many places, with complex update logic — and you want great debugging/time-travel tooling. See [Redux vs. Context + useReducer](./redux-vs-context/).

---

## Topics in this section

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Redux Overview & Why Redux](./redux/) | What Redux is and the problems it solves |
| 2 | [Core Concepts & Data Flow](./core-concepts/) | Store, actions, reducers, dispatch, immutability |
| 3 | [Redux Toolkit](./redux-toolkit/) | `configureStore`, `createSlice`, the modern way |
| 4 | [React-Redux](./react-redux/) | `Provider`, `useSelector`, `useDispatch` |
| 5 | [Async Logic & Thunks](./async-logic-and-thunks/) | `createAsyncThunk`, side effects |
| 6 | [RTK Query](./rtk-query/) | Data fetching & caching built into RTK |
| 7 | [Redux vs. Context + useReducer](./redux-vs-context/) | When to use which |
| 8 | [Redux DevTools](./redux-devtools/) | Time-travel debugging & tooling |

---

## Install

```bash
# Redux Toolkit + React bindings (recommended)
npm install @reduxjs/toolkit react-redux
```

You do **not** need to install the `redux` package separately — Redux Toolkit includes it.

---

## The 30-second mental model

```
   ┌─────────── UI (React components) ───────────┐
   │  useSelector(...) reads state               │
   │  useDispatch()(action) sends an update      │
   └──────────────┬──────────────────────────────┘
                  │ dispatch(action)
                  ▼
            ┌───────────┐   reducer(state, action) → newState
            │   STORE   │◄──────────────────────────────────┐
            │  (state)  │                                    │
            └─────┬─────┘                                    │
                  │ state updated                            │
                  ▼                                          │
        components re-render with new state ─────────────────┘
```

- **State is read-only.** The only way to change it is to **dispatch** an action.
- **Reducers are pure functions** `(state, action) => newState`.
- There is a **single source of truth**: one store for the whole app.

---

## Recap
- Redux is a third-party predictable state container, not part of React.
- **Redux Toolkit** is the official, batteries-included way to use Redux today.
- Install `@reduxjs/toolkit` and `react-redux`.
- Use it for large, frequently-updated, app-wide state — otherwise prefer React's built-ins.

**Next:** [Redux Overview & Why Redux](./redux/).
