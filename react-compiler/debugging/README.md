# React Compiler — Debugging and Troubleshooting

> Source: https://react.dev/learn/react-compiler/debugging · React 19.2

This page helps you diagnose problems after enabling React Compiler.

## What you'll learn
- How to tell whether a component was compiled
- Common reasons the compiler skips (bails out on) code
- How to fix Rules-of-React violations

---

## Is my component being compiled?

- **React DevTools** shows a **"Memo ✨"** badge next to components the compiler optimized.
- The compiler emits diagnostics (via the build log and the ESLint rule) for files it skipped.

If a component you expected to be optimized has no badge, the compiler likely **bailed out** because it couldn't guarantee the code is safe.

---

## Common reasons the compiler bails out

The compiler only optimizes code that follows the [Rules of React](https://react.dev/reference/rules). It safely skips (rather than breaks) code that might violate them. Frequent causes:

### 1. Mutating values during render
```jsx
function Component({ items }) {
  items.push('new'); // ❌ mutating a prop during render
  // ...
}
```
Fix: treat props and state as immutable. Create a copy instead of mutating.

### 2. Mutating state directly
```jsx
function Component() {
  const [state, setState] = useState({ count: 0 });
  state.count = 1; // ❌ mutating state object
}
```
Fix: use the setter with a new object: `setState({ count: 1 })`.

### 3. Reading refs during render
```jsx
function Component() {
  const ref = useRef(0);
  return <div>{ref.current}</div>; // ❌ reading a ref during render
}
```
Fix: read/write refs in event handlers or Effects, not during render.

### 4. Calling components as functions
```jsx
const content = MyComponent(props); // ❌ don't call components directly
```
Fix: render them as JSX — `<MyComponent {...props} />`.

### 5. Conditional or nested Hook calls
Hooks must be called unconditionally at the top level of a component/hook.

---

## Debugging behavior changes

If your app behaves differently after enabling the compiler, it almost always means the code was **already** relying on behavior the Rules of React forbid (for example, memoization masking a mutation bug).

Steps to isolate:
1. Add `"use no memo"` to the suspect component. If the bug disappears, the component has a hidden rule violation.
2. Look for mutation-during-render, state mutation, or effects depending on unstable references.
3. Fix the underlying violation, then remove the directive.

---

## Reporting compiler bugs

If you believe the compiler produced incorrect output for code that *does* follow the rules:
- Reproduce it in the **React Compiler Playground**.
- File an issue on the React repository with the minimal reproduction.

---

## Recap
- Check the **"Memo ✨"** badge to confirm compilation.
- Bailouts usually mean a Rules-of-React violation: render-time mutation, direct state mutation, reading refs in render, calling components as functions, or conditional Hooks.
- Behavior changes after enabling the compiler typically reveal pre-existing bugs — fix the root cause.
- Use `"use no memo"` to bisect and the Playground to report genuine compiler bugs.

**Next:** start the core curriculum at [Describing the UI](../../describing-the-ui/describing-the-ui/).
