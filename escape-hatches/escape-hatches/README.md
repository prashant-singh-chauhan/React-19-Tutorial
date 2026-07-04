# Escape Hatches

> Source: https://react.dev/learn/escape-hatches · React 19.2

Some of your components may need to control and synchronize with systems outside of React. For example, you might need to focus an input using the browser API, play and pause a video player implemented without React, or connect and listen to messages from a remote server. In this chapter, you'll learn the **escape hatches** that let you "step outside" React and connect to external systems. Most of your application logic and data flow should not rely on these features.

## Topics in this chapter

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Referencing Values with Refs](../referencing-values-with-refs/) | Remember data without re-rendering |
| 2 | [Manipulating the DOM with Refs](../manipulating-the-dom-with-refs/) | Access DOM nodes directly |
| 3 | [Synchronizing with Effects](../synchronizing-with-effects/) | Sync with external systems |
| 4 | [You Might Not Need an Effect](../you-might-not-need-an-effect/) | Remove unnecessary Effects |
| 5 | [Lifecycle of Reactive Effects](../lifecycle-of-reactive-effects/) | Effects sync, they don't "mount" |
| 6 | [Separating Events from Effects](../separating-events-from-effects/) | Non-reactive logic with Effect Events |
| 7 | [Removing Effect Dependencies](../removing-effect-dependencies/) | Fix dependency-related bugs |
| 8 | [Reusing Logic with Custom Hooks](../reusing-logic-with-custom-hooks/) | Share stateful logic |

---

## Key ideas at a glance

- **Refs** let a component "remember" some information that isn't used for rendering — and read/write DOM nodes.
- **Effects** let you synchronize a component with an external system (network, browser API, third-party widget).
- **Most logic doesn't need Effects.** Prefer calculating during render or handling in events; use Effects only for synchronization.
- Effects **synchronize** — they run to *set up* and *clean up*, not as "lifecycle" callbacks.
- **Effect Events** (`useEffectEvent`) let you read the latest props/state from an Effect without making them dependencies.
- **Custom Hooks** let you extract and reuse stateful logic between components.

---

## A warning before you dive in

Effects are an escape hatch from the React paradigm. They let you "step outside" of React and synchronize your components with some external system. If there is no external system involved (for example, if you want to update a component's state when some props or state change), you shouldn't need an Effect. Removing unnecessary Effects will make your code easier to follow, faster to run, and less error-prone.

---

## Recap
This chapter covers the tools for interacting with systems *outside* React's declarative model — refs and Effects — plus how to reuse logic with custom Hooks. Reach for these deliberately; the majority of your app should stay within props, state, and events.

**Next:** [Referencing Values with Refs](../referencing-values-with-refs/).
