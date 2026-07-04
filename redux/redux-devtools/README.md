# Redux DevTools

> Source: https://github.com/reduxjs/redux-devtools · Redux Toolkit 2.x

One of Redux's biggest advantages is its debugging story. The **Redux DevTools Extension** shows you a live, replayable history of every action and every state change in your app — something that's hard to get with plain React state.

## What you'll learn
- Installing the DevTools extension
- What it shows you
- Time-travel debugging

---

## Installing the extension

Install the browser extension:
- [Chrome Web Store](https://chrome.google.com/webstore/detail/redux-devtools/lmhkpmbekcpmknklioeibfkpmmfibljd)
- [Firefox Add-ons](https://addons.mozilla.org/firefox/addon/reduxdevtools/)
- [Edge Add-ons](https://microsoftedge.microsoft.com/addons/detail/redux-devtools/)

**No code setup is needed with Redux Toolkit.** `configureStore` automatically enables the DevTools integration (in development) for you. If you were using plain Redux, you'd wire it up manually; with RTK it just works.

Open your browser's developer tools and select the **Redux** tab while your app is running.

---

## What the DevTools show you

- **Action log:** Every dispatched action, in order, with its `type` and `payload`.
- **State inspector:** The full store state after each action — as a tree, chart, or raw view.
- **Diff view:** Exactly which parts of the state changed as a result of each action.
- **Action details:** The action object, the state before/after, and the state diff.

This makes it obvious *what happened*, *what changed*, and *why* — a huge help when tracking down bugs.

---

## Time-travel debugging

Because Redux state updates are pure and immutable, the DevTools can move backward and forward through your action history:

- **Jump** to any past action to see the app in that exact state.
- **Skip** individual actions to see what the state would be without them.
- **Replay** the whole session.
- **Pause** recording, or **commit** to reset the baseline.

This "time-travel" ability is only possible *because* Redux enforces immutable, action-driven updates — the same discipline that can feel like overhead is what unlocks the tooling.

---

## Other useful tooling

- **Automatic dev checks (RTK):** `configureStore` adds middleware in development that warns you if you **accidentally mutate** state outside Immer, or put **non-serializable** values (like Promises, functions, class instances) into the store or actions. These catch common mistakes early.
- **Action creators are self-describing:** Because RTK generates action types like `counter/increment`, the DevTools log reads clearly without extra work.
- **Tracing:** You can enable action stack traces to see *where* in your code an action was dispatched.

---

## A note on production

The DevTools integration is intended for **development**. `configureStore` disables it automatically in production builds (when `process.env.NODE_ENV === 'production'`), so you don't leak your state history to end users. You don't need to do anything special.

---

## Recap
- Install the **Redux DevTools** browser extension; RTK's `configureStore` wires it up automatically.
- It shows a full log of actions, the resulting state, and a diff of what changed.
- **Time-travel debugging** lets you jump, skip, and replay actions — enabled by Redux's immutable design.
- RTK also adds dev-only checks for accidental **mutations** and **non-serializable** values.
- DevTools are disabled automatically in production builds.

---

🎉 **That completes the Redux section.** For deeper reference, see the official docs at [redux.js.org](https://redux.js.org) and the [Redux Toolkit docs](https://redux-toolkit.js.org). To revisit React's built-in state tools, see [Managing State](../../managing-state/managing-state/).

**Back to:** [Redux section index](../README.md) · [Documentation home](../../README.md).
