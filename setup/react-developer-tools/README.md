# React Developer Tools

> Source: https://react.dev/learn/react-developer-tools · React 19.2

Use React Developer Tools to inspect React components, edit props and state, and identify performance problems.

## What you'll learn
- How to install React Developer Tools
- Using the Components tab
- Using the Profiler tab

---

## Browser extension

The easiest way to debug websites built with React is to install the React Developer Tools browser extension. It is available for several popular browsers:

- [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox](https://addons.mozilla.org/firefox/addon/react-devtools/)
- [Edge](https://microsoftedge.microsoft.com/addons/detail/react-developer-tools/gpphkfbcpidddadnkolkpfckpihlkkil)

Now, if you visit a website **built with React**, you will see the **Components** and **Profiler** panels added to your browser's developer tools.

### Components tab
Shows the tree of React components on the page. Select a component to inspect and edit its current **props**, **state**, and **hooks**. Search for components by name and jump to the corresponding source.

### Profiler tab
Records rendering performance. It shows which components re-rendered, why, and how long each render took — invaluable for finding performance bottlenecks.

---

## Safari and other browsers

For other browsers (for example, Safari), install the [`react-devtools`](https://www.npmjs.com/package/react-devtools) npm package:

```bash
npm install -g react-devtools
```

Next, open the developer tools from the terminal:

```bash
react-devtools
```

Then connect your website by adding the following `<script>` tag to the **beginning** of your website's `<head>`:

```html
<html>
  <head>
    <script src="http://localhost:8097"></script>
```

Reload your website in the browser now to view it in developer tools.

---

## Mobile (React Native)

To inspect apps built with **React Native**, use the built-in DevTools. Press `j` from the CLI (`npx react-native`) to open the debugger, which includes the React DevTools Components and Profiler panels. See the React Native docs for details.

---

## Recap
- Install the **React Developer Tools** browser extension for Chrome, Firefox, or Edge.
- Use the **Components** panel to inspect and edit props, state, and hooks live.
- Use the **Profiler** panel to record renders and find performance problems.
- For Safari or React Native, use the standalone `react-devtools` package.

**Next:** learn about the [React Compiler](../../react-compiler/react-compiler/).
