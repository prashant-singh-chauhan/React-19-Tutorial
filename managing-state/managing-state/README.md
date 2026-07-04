# Managing State

> Source: https://react.dev/learn/managing-state · React 19.2

As your application grows, it helps to be more intentional about how your state is organized and how the data flows between your components. Redundant or duplicate state is a common source of bugs. In this chapter, you'll learn how to structure your state well, how to keep your state update logic maintainable, and how to share state between distant components.

## Topics in this chapter

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Reacting to Input with State](../reacting-to-input-with-state/) | Think declaratively about UI states |
| 2 | [Choosing the State Structure](../choosing-the-state-structure/) | Avoid redundant & contradictory state |
| 3 | [Sharing State Between Components](../sharing-state-between-components/) | Lift state up to a common parent |
| 4 | [Preserving and Resetting State](../preserving-and-resetting-state/) | How React ties state to tree position |
| 5 | [Extracting State Logic into a Reducer](../extracting-state-logic-into-a-reducer/) | Consolidate updates with `useReducer` |
| 6 | [Passing Data Deeply with Context](../passing-data-deeply-with-context/) | Avoid prop drilling with Context |
| 7 | [Scaling Up with Reducer and Context](../scaling-up-with-reducer-and-context/) | Combine both for large apps |

---

## Key ideas at a glance

- **Declarative UI:** Describe the different visual states of your UI, rather than manipulating it step by step.
- **Structure state well:** Group related state, avoid redundant/duplicated/contradictory state, and don't put in state what you can compute during render.
- **Lift state up:** When two components need the same state, move it to their closest common parent.
- **State & position:** React preserves state as long as a component is rendered at the same position in the UI tree; move it or change its `key` to reset it.
- **Reducers:** Consolidate complex state update logic into a single function outside your component.
- **Context:** Pass data deeply without threading props through every level.
- **Reducer + Context:** A scalable pattern for managing state in large apps.

---

## Recap
This chapter is about *organizing* state as complexity grows. You'll learn to think declaratively, structure state to avoid bugs, share it between components, control when it's preserved or reset, and scale your update logic with reducers and Context.

**Next:** [Reacting to Input with State](../reacting-to-input-with-state/).
