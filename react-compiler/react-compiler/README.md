# React Compiler

> Source: https://react.dev/learn/react-compiler · React 19.2

React Compiler is a build-time tool that automatically optimizes your React app. It works with plain JavaScript, and understands the [Rules of React](https://react.dev/reference/rules), so you don't need to rewrite any code to use it.

## Section overview

| Page | What it covers |
|------|----------------|
| [Introduction](../introduction/) | What the compiler does and why it exists |
| [Installation](../installation/) | Adding the compiler to your build |
| [Incremental Adoption](../incremental-adoption/) | Rolling it out gradually |
| [Debugging and Troubleshooting](../debugging/) | Diagnosing issues |

---

## What is React Compiler?

React Compiler automatically **memoizes** your components and hooks so that React re-renders only what's necessary. Traditionally, you'd do this by hand with `useMemo`, `useCallback`, and `React.memo`. The compiler does it for you at build time.

The compiler ships as a **Babel plugin** and can be integrated into your existing build pipeline (Vite, Next.js, etc.). As of React 19.x it is stable and recommended for most apps.

## Why use it?

- **Less boilerplate** — you can remove most manual `useMemo`/`useCallback`/`memo`.
- **Fewer bugs** — hand-written memoization is easy to get wrong (missing/stale dependencies).
- **Better performance by default** — the compiler applies fine-grained memoization consistently.

## Requirements

- **React 19** is recommended. The compiler can also target React 17 and 18 with the `react-compiler-runtime` package.
- Your code must follow the **Rules of React** (pure components, no mutation during render, correct Hook usage). The compiler validates this and safely **skips** code it can't guarantee is safe.

## How it works (high level)

The compiler analyzes your components, tracks which values are used to produce which parts of the output, and inserts memoization so that a re-render reuses previous results whenever the relevant inputs haven't changed. Because it understands data flow, its memoization is often **more granular** than what you'd write by hand.

---

## Recap
- React Compiler auto-memoizes components/hooks at build time — no code rewrites needed.
- It reduces the need for manual `useMemo`, `useCallback`, and `React.memo`.
- It requires code that follows the Rules of React; it safely skips anything it can't prove is safe.
- Recommended with React 19; a runtime package enables React 17/18.

**Next:** [Introduction](../introduction/).
