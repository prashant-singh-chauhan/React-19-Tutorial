# React Compiler — Installation

> Source: https://react.dev/learn/react-compiler/installation · React 19.2

This page walks through installing and enabling React Compiler in your project.

## What you'll learn
- How to install the compiler
- How to enable it in common build tools
- How to verify it's working

---

## Install the package

React Compiler is distributed as a Babel plugin. Install it (and the ESLint plugin, which now includes the compiler's rules) as dev dependencies:

```bash
npm install --save-dev babel-plugin-react-compiler
npm install --save-dev eslint-plugin-react-hooks
```

> If you target **React 17 or 18**, also install the runtime and set the target (see below):
> ```bash
> npm install react-compiler-runtime
> ```

---

## Enable it in your build tool

### Babel

Add the plugin **first** in your Babel config so it runs before other transforms:

```js
// babel.config.js
module.exports = {
  plugins: [
    'babel-plugin-react-compiler', // must run first
    // ...other plugins
  ],
};
```

### Vite

Add the compiler to the Babel options of `@vitejs/plugin-react`:

```js
// vite.config.js
import { defineConfig } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig({
  plugins: [
    react({
      babel: {
        plugins: ['babel-plugin-react-compiler'],
      },
    }),
  ],
});
```

### Next.js

Enable it in `next.config.js`:

```js
// next.config.js
const nextConfig = {
  experimental: {
    reactCompiler: true,
  },
};

module.exports = nextConfig;
```

---

## Targeting React 17 / 18

If you're not on React 19, pass the `target` option and install `react-compiler-runtime`:

```js
plugins: [
  ['babel-plugin-react-compiler', { target: '18' }],
],
```

Valid targets include `'17'`, `'18'`, and `'19'` (the default).

---

## Set up the ESLint rule

`eslint-plugin-react-hooks` includes a rule that surfaces the same diagnostics the compiler uses. Enable the recommended config so you see, in your editor, which components the compiler can and cannot optimize:

```js
// eslint.config.js (flat config)
import reactHooks from 'eslint-plugin-react-hooks';

export default [
  reactHooks.configs['recommended-latest'],
];
```

---

## Verify it's working

1. Run your dev server and open **React Developer Tools**.
2. Components optimized by the compiler show a **"Memo ✨"** badge next to their name.
3. Check the build output or compiler logs for any files that were skipped (bailouts).

---

## Recap
- Install `babel-plugin-react-compiler` and `eslint-plugin-react-hooks`.
- Enable the plugin in Babel, Vite, or Next.js (`experimental.reactCompiler`).
- Use the `target` option + `react-compiler-runtime` for React 17/18.
- Verify via the **"Memo ✨"** badge in React DevTools.

**Next:** [Incremental Adoption](../incremental-adoption/).
