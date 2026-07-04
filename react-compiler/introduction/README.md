# React Compiler — Introduction

> Source: https://react.dev/learn/react-compiler/introduction · React 19.2

This page introduces React Compiler and explains the problem it solves.

## What you'll learn
- What problem React Compiler solves
- What the compiler optimizes
- What the compiler does *not* do

---

## The problem: unnecessary re-renders

By default, when a component's state changes, React re-renders that component **and all of its children**. Usually this is fast enough. But in larger apps, re-rendering expensive subtrees on every keystroke or interaction can cause noticeable lag.

Historically, you optimized this manually:

```jsx
// Manual memoization — easy to get wrong
const visibleTodos = useMemo(() => filterTodos(todos, tab), [todos, tab]);
const handleClick = useCallback(() => onSelect(id), [id, onSelect]);

const MemoChild = React.memo(function Child(props) { /* ... */ });
```

This works, but it:
- Adds a lot of boilerplate.
- Is error-prone — a missing dependency causes stale values; an extra dependency defeats the optimization.
- Spreads performance concerns throughout your components.

---

## The solution: automatic memoization

React Compiler applies memoization for you at build time. You write idiomatic React:

```jsx
function TodoList({ todos, tab }) {
  const visibleTodos = filterTodos(todos, tab);
  return (
    <ul>
      {visibleTodos.map(todo => <Todo key={todo.id} todo={todo} />)}
    </ul>
  );
}
```

...and the compiler transforms it to cache `filterTodos(todos, tab)` and the resulting elements so they're only recomputed when `todos` or `tab` actually change. You get the performance of hand-tuned memoization without writing it.

---

## What the compiler optimizes

- **Component re-renders** — skips re-rendering a component when its inputs (props/state/context) are unchanged.
- **Expensive calculations** — caches derived values inside components.
- **Referential stability** — keeps object/function/JSX references stable across renders so children don't re-render needlessly.

---

## What the compiler does *not* do

- It does **not** fix code that breaks the Rules of React — instead it detects violations and **skips** optimizing that code (bailout).
- It does **not** replace good data-fetching, code-splitting, or algorithmic choices.
- It is **not** a way to mutate state during render or bypass React's model.

---

## Should you still write `useMemo` / `useCallback`?

For most code, no — the compiler handles it. You can gradually remove existing manual memoization once the compiler is enabled and verified. There are still rare cases (e.g. very specific referential-identity requirements for external libraries) where explicit memoization is clearer, but they're the exception.

---

## Recap
- React re-renders components and their children by default; large trees can get slow.
- Manual memoization solves this but is verbose and bug-prone.
- React Compiler automates memoization at build time, letting you write plain React.
- It only optimizes code that follows the Rules of React, skipping anything unsafe.

**Next:** [Installation](../installation/).
