# React Compiler — Incremental Adoption

> Source: https://react.dev/learn/react-compiler/incremental-adoption · React 19.2

You don't have to enable React Compiler across your entire codebase at once. This page explains how to roll it out gradually so you can build confidence.

## What you'll learn
- How to opt in only specific directories
- How to use the `"use memo"` / `"use no memo"` directives
- A recommended rollout strategy

---

## Why adopt incrementally?

For large or older codebases, turning the compiler on everywhere at once can surface many Rules-of-React violations at the same time. Adopting gradually lets you:
- Validate correctness on a small, well-tested part of the app first.
- Fix rule violations a few at a time.
- Measure performance improvements before expanding.

---

## Opt in by directory

Use the compiler's `sources` option (or your bundler's include filter) to run the compiler only on selected paths:

```js
// babel.config.js
plugins: [
  ['babel-plugin-react-compiler', {
    sources: (filename) => {
      return filename.includes('src/components/');
    },
  }],
],
```

Only files under `src/components/` will be compiled. Expand the filter as you gain confidence.

---

## Opt in / out per file or function with directives

React Compiler supports **directives** — special strings at the top of a function — to control compilation at a fine granularity.

### `"use no memo"` — opt out

Add this directive to skip compilation for a specific component or hook. Useful as a temporary escape hatch while you fix a rule violation:

```jsx
function ProblematicComponent() {
  "use no memo";
  // ...compiler leaves this component alone
}
```

### `"use memo"` — opt in

When the compiler is configured in "annotation" / opt-in mode, only functions with this directive get compiled:

```jsx
function OptimizedComponent() {
  "use memo";
  // ...compiler optimizes this component
}
```

This "annotation" mode is a good way to start: nothing is compiled unless you explicitly opt each component in.

---

## Recommended rollout strategy

1. **Install and lint first.** Turn on the ESLint rule to see how many violations exist — without compiling anything yet.
2. **Fix the reported violations** in the areas you plan to compile.
3. **Enable annotation mode** and opt in a few well-tested components with `"use memo"`.
4. **Verify** with tests and the DevTools "Memo ✨" badge.
5. **Widen scope** by directory using the `sources` filter.
6. **Flip to global mode** once the whole app is clean, removing per-file directives.
7. **Clean up** now-unnecessary manual `useMemo`/`useCallback`/`memo`.

---

## Recap
- Adopt the compiler gradually: lint → fix → opt in → widen → go global.
- Limit compilation to specific paths with the `sources` option.
- Use `"use no memo"` to skip a troublesome function, and `"use memo"` to opt in under annotation mode.
- Verify each step before expanding.

**Next:** [Debugging and Troubleshooting](../debugging/).
