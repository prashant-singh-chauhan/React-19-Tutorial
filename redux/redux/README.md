# Redux Overview & Why Redux

> Source: https://redux.js.org/introduction/getting-started · Redux Toolkit 2.x

## What you'll learn
- What Redux is
- What problems it solves
- When you should (and shouldn't) use it

---

## What is Redux?

**Redux is a pattern and library for managing and updating global application state,** where the UI triggers events called "actions" to describe what happened, and separate update logic called "reducers" updates the state in response. It acts as a centralized store for state that needs to be used across your entire application, with rules ensuring that the state can only be updated in a predictable fashion.

Redux is not tied to React — you can use it with any UI framework, or on its own. But it's most commonly used with React via the **React-Redux** bindings.

---

## Why should I use Redux?

Redux helps you manage "global" state — state that is needed across many parts of your application. **The patterns and tools provided by Redux make it easier to understand when, where, why, and how the state in your application is being updated, and how your application logic will behave when those changes occur.** Redux guides you towards writing code that is predictable and testable, which helps give you confidence that your application will work as expected.

### Problems Redux solves
- **Prop drilling / scattered state:** Sharing state between distant components without threading props through every level.
- **Unpredictable updates:** In large apps, it can be unclear *where* and *why* state changed. Redux centralizes and constrains updates.
- **Hard-to-trace bugs:** Redux's strict one-way data flow plus DevTools give you a full, replayable history of every state change.

---

## When should I use Redux?

Redux is more useful when:
- You have large amounts of application state that are needed in many places in the app.
- The app state is updated frequently over time.
- The logic to update that state may be complex.
- The app has a medium or large-sized codebase, and might be worked on by many people.
- You need to see how that state is being updated over time.

> **Not all apps need Redux.** Take some time to think about the kind of app you're building. Redux is a trade-off: it asks you to follow certain restrictions (describe app state as plain objects/arrays, describe changes as plain-object actions, write reducer logic that updates state immutably). These restrictions require effort, but come with predictability and tooling benefits. **If your state is simple or mostly local, React's `useState`, `useReducer`, and Context are usually a better fit.** See [Redux vs. Context + useReducer](../redux-vs-context/).

---

## Redux libraries and tools

Redux is a small standalone JS library, but it's commonly used with several other packages:

- **Redux Toolkit (`@reduxjs/toolkit`)** — The official, recommended approach for writing Redux logic. It contains packages and functions essential for building a Redux app, wraps around the core Redux, and includes the most widely used addons. **RTK is how you should write Redux code today.**
- **React-Redux (`react-redux`)** — The official bindings that let your React components read data from, and dispatch actions to, a Redux store.
- **Redux DevTools Extension** — Shows a history of the changes to the state in your Redux store over time, enabling powerful debugging.

---

## A brief history: why "modern Redux"

Original ("hand-written") Redux was known for a lot of boilerplate: manually declaring action type constants, action creators, giant `switch` reducers, immutable spread logic, and `applyMiddleware` setup. **Redux Toolkit was created to solve those pain points.** It eliminates the boilerplate with helpers like `configureStore` and `createSlice`, includes Immer so you can write "mutating" update code safely, and ships with sensible defaults (DevTools, thunk middleware, immutability checks).

Throughout this section, all examples use **modern Redux with Redux Toolkit**. Avoid old tutorials that show `createStore`, hand-written action types, and manual spread reducers — that style is legacy.

---

## Recap
- Redux is a predictable state container for JavaScript apps, usable with any UI (commonly React).
- It centralizes "global" state and enforces a strict, traceable one-way update flow.
- Use it for large apps with lots of frequently-updated, widely-shared, complex state.
- Small or mostly-local state usually doesn't need Redux — use React's built-ins.
- Always write modern Redux with **Redux Toolkit**; the old boilerplate style is legacy.

**Next:** [Core Concepts & Data Flow](../core-concepts/).
