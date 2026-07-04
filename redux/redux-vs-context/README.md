# Redux vs. Context + useReducer

> Source: https://redux.js.org/faq/general · https://react.dev/learn/passing-data-deeply-with-context

A very common question: *"Do I need Redux, or can I just use React Context with `useReducer`?"* This page compares them so you can choose deliberately.

## What you'll learn
- What Context and Redux each actually do
- Why they are **not** direct competitors
- A decision checklist

---

## They solve different problems

**React Context is not a state management tool — it's a *dependency injection* tool.** Context lets a parent pass a value down to any descendant without prop drilling. It doesn't manage or update that value; whatever you put in it (often `useState`/`useReducer` state) is what manages it.

**Redux is a state management pattern + library.** It manages *how* state is stored and updated (single store, actions, reducers, middleware), and comes with tooling (DevTools, time-travel), middleware for side effects, and an ecosystem (RTK Query, selectors).

So a fairer comparison is:

| Concern | React's answer | Redux's answer |
|---------|---------------|----------------|
| Avoid prop drilling | **Context** | React-Redux `<Provider>` (uses Context internally) |
| Store & update logic | `useState` / `useReducer` | store + reducers |
| Side effects (async) | Effects, event handlers | thunks / listener middleware / RTK Query |
| Debugging / time-travel | (none built in) | Redux DevTools |

**"Context + useReducer"** roughly approximates the *distribution + update* part of Redux, but not the middleware, DevTools, or performance model.

---

## Context + useReducer

Good for **small-to-medium shared state** that doesn't change too often:

```jsx
const StateContext = createContext(null);
const DispatchContext = createContext(null);

function reducer(state, action) { /* ... */ }

function AppProvider({ children }) {
  const [state, dispatch] = useReducer(reducer, initialState);
  return (
    <StateContext value={state}>
      <DispatchContext value={dispatch}>
        {children}
      </DispatchContext>
    </StateContext>
  );
}
```

(This is exactly the pattern in the React docs' [Scaling Up with Reducer and Context](../../managing-state/scaling-up-with-reducer-and-context/).)

### The performance caveat
When a Context value changes, **every** component that consumes that context re-renders — Context has no built-in way to subscribe to *part* of the value. For frequently-updated state read by many components, this can cause performance problems. Redux + React-Redux solves this: `useSelector` only re-renders a component when the *specific* selected value changes.

---

## When to prefer each

### Prefer Context (+ useState/useReducer) when:
- The state is relatively **simple** or **static** (theme, current user, locale, auth).
- It **doesn't update frequently**.
- Only a **small part** of the tree needs it.
- You want **zero extra dependencies**.

### Prefer Redux (Toolkit) when:
- You have **large amounts** of app state used in **many places**.
- State is **updated frequently**, from many components.
- Update logic is **complex** and you want it centralized & testable.
- You need **great debugging** (time-travel, action logs) via DevTools.
- You need **middleware** for async/side effects, or built-in **data caching** (RTK Query).
- The codebase is **medium/large** and worked on by **many people**.

---

## You can use both

These aren't mutually exclusive. Many apps use **Redux for global app/server state** and **Context for narrowly-scoped, rarely-changing values** (like a theme or a form's config). Use the lightest tool that fits each piece of state:

1. Local, component-only state → `useState` / `useReducer`.
2. Shared but simple/static → **Context**.
3. Large, frequently-updated, complex, app-wide → **Redux Toolkit**.
4. Server/cache data → **RTK Query** (or TanStack Query).

---

## Decision checklist

Ask, in order:
1. Can this state be **local**? → Use `useState`. Stop.
2. Is it needed by a few nearby components? → **Lift state up** and pass props. Stop.
3. Is it simple, app-wide, rarely-changing? → **Context**. Stop.
4. Is it large / frequently-updated / complex, or do you want DevTools & middleware? → **Redux Toolkit**.
5. Is it server data you fetch and cache? → **RTK Query** / TanStack Query.

---

## Recap
- Context is **dependency injection**, not state management; Redux is **state management** with tooling.
- "Context + useReducer" covers distribution + updates, but not middleware, DevTools, or fine-grained subscriptions.
- Context re-renders **all** consumers on change; Redux's `useSelector` re-renders only when the selected value changes.
- Use Context for simple, static, app-wide values; use Redux for large, complex, frequently-updated state.
- They can coexist — pick the lightest tool per piece of state.

**Next:** [Redux DevTools](../redux-devtools/).
