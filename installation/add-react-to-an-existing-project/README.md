# Add React to an Existing Project

> Source: https://react.dev/learn/add-react-to-an-existing-project · React 19.2

If you want to add some interactivity to your existing project, you don't have to rewrite it in React. Add React to your existing stack, and render interactive React components anywhere.

---

## Using a subroute of your existing website

If your existing site is built with another server technology (like Rails, Django, or PHP) but you want a fully React-powered section under a specific path (e.g. `example.com/some-app/`):

1. **Build the React part** using a React-based framework such as **Next.js** or **React Router**.
2. Specify a **base path / basename** in the framework's config (e.g. `/some-app`).
3. Configure your server or a proxy so that all requests under that path are handled by your React app.

This ensures the React part of your app can benefit from the best practices baked into those frameworks.

---

## Using React for a part of your existing page

If you have an existing page built with another technology (a server-side one like Rails, or a client-side one like Backbone), and you want to render interactive React components somewhere on that page, that's a very common way to use React. In fact, this is how most React usage looked at Meta for many years!

You can do this in two steps.

### Step 1: Set up a modular JavaScript environment

A modular JavaScript environment lets you write your React components in individual files, as opposed to writing all of your code in a single file. It also lets you use all the wonderful packages published on the npm registry — including React itself.

- If you already have a bundler (like **Vite**, **webpack**, or **Parcel**) and an npm setup, skip to Step 2.
- Otherwise, set up a bundler. **Vite** works well and integrates with many backend frameworks.

Run the dev server and add the bundled script to your page's HTML.

### Step 2: Render React components anywhere on the page

Suppose your existing page's HTML has a `<div>` somewhere:

```html
<!-- ... somewhere in your html ... -->
<nav id="navigation"></nav>
<!-- ... more html ... -->
```

Add an `id` attribute so you can find that DOM node from JavaScript. Then create a React component and mount it into that node:

```jsx
import { createRoot } from 'react-dom/client';

// Clear the existing HTML content
document.getElementById('navigation').innerHTML = '';

// Render your React component instead
const root = createRoot(document.getElementById('navigation'));
root.render(<NavigationBar />);
```

Now your React component `NavigationBar` renders inside the `#navigation` DOM node, while the rest of the page stays as it was.

You can call `createRoot` and `render` on as many DOM nodes as you like, sprinkling React across your existing page.

---

## Using React Native in an existing native mobile app

**React Native** can also be added to your existing native app incrementally. If you have an existing native app for Android (Java/Kotlin) or iOS (Objective-C/Swift), follow the React Native guide to add a React Native screen to it.

---

## Recap
- You don't need to rewrite an existing app to adopt React.
- Render a React-powered *section* using a framework with a base path.
- Or mount individual React components into existing DOM nodes with `createRoot(...).render(...)`.
- React Native can be added incrementally to existing native mobile apps.

**Next:** configure your [Editor Setup](../../setup/editor-setup/) and tooling.
