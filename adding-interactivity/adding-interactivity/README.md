# Adding Interactivity

> Source: https://react.dev/learn/adding-interactivity · React 19.2

Some things on the screen update in response to user input. For example, clicking an image gallery switches the active image. In React, data that changes over time is called **state**. You can add state to any component, and update it as needed. In this chapter, you'll learn how to write components that handle interactions, update their state, and display different output over time.

## Topics in this chapter

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Responding to Events](../responding-to-events/) | Run code in response to user actions |
| 2 | [State: A Component's Memory](../state-a-components-memory/) | Remember information between renders |
| 3 | [Render and Commit](../render-and-commit/) | How React renders your UI in phases |
| 4 | [State as a Snapshot](../state-as-a-snapshot/) | Why state looks "fixed" within a render |
| 5 | [Queueing a Series of State Updates](../queueing-a-series-of-state-updates/) | Batching and updater functions |
| 6 | [Updating Objects in State](../updating-objects-in-state/) | Update state objects immutably |
| 7 | [Updating Arrays in State](../updating-arrays-in-state/) | Update state arrays immutably |

---

## Key ideas at a glance

- **Event handlers** are functions triggered by user interactions like clicks, hovers, and form input.
- **State** is a component's memory. Add it with the `useState` Hook.
- A component's **render** produces a snapshot of the UI; setting state schedules a *new* render.
- State behaves like a **snapshot** — within one render, its value doesn't change.
- Multiple state updates can be **batched**; use **updater functions** (`setN(n => n + 1)`) to base updates on the latest value.
- Treat state as **read-only / immutable** — replace objects and arrays instead of mutating them.

---

## Recap
This chapter is about making the UI respond to input. You'll wire up events, give components memory with `useState`, and learn React's mental model for how and when the screen updates — including the crucial rule that state is immutable and behaves like a snapshot for each render.

**Next:** [Responding to Events](../responding-to-events/).
