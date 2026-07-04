# Build a React App from Scratch

> Source: https://react.dev/learn/build-a-react-app-from-scratch · React 19.2

If your app has constraints not well-served by existing frameworks, you prefer to build your own framework, or you just want to learn the basics of a React app, you can build a React app from scratch.

> **Recommendation:** Most apps and sites eventually need routing, data fetching, and code-splitting. If that's you, consider [starting with a framework](../creating-a-react-app/) instead.

---

## Step 1: Install a build tool

The first step is to install a build tool like **Vite**, **Parcel**, or **RSBuild**. These tools provide features to package and run source code, a development server for local development, and build commands to deploy your app to a production server.

### Vite (recommended)
Vite is a fast build tool with sensible defaults for React.

```bash
npm create vite@latest my-app -- --template react
```

Vite is opinionated and has sensible defaults out of the box. It has a rich ecosystem of plugins to support fast refresh, JSX, Babel/SWC, and other common features. See Vite's [React plugin](https://vite.dev/guide/) docs.

### Parcel
Zero-configuration build tool that combines a fast dev experience with a scalable architecture.

```bash
npm install --save-dev parcel
```

### RSBuild
An Rspack-powered build tool with out-of-the-box support for React.

```bash
npx create-rsbuild --template react
```

> **React Native:** If you're building a native app, use **Expo** — you don't need a web build tool.

---

## Step 2: Build common application patterns

The build tools above start with a client-only, single-page app (SPA), but don't include further solutions for common needs. As your app grows, you'll likely want to add:

### Routing
Routing determines what content or pages to display when a user visits a particular URL. Add a routing library like **React Router** or **TanStack Router**. These enable nested routes, route-based code splitting, and integrate with data-fetching patterns.

### Data fetching
Fetching data from a server is a common need. Doing it well involves handling caching, loading states, and errors. Libraries like **React Query (TanStack Query)**, **SWR**, and **Apollo** provide this. You can also use the built-in **`use`** API with Suspense for reading promises during render.

### Code-splitting
Splitting your app into smaller bundles that load on demand improves startup time. Use `React.lazy` and `Suspense`, or your build tool's dynamic `import()` support.

### Improving application performance
Since the build tool you select only supports single page apps (SPAs), you'll need to implement other rendering patterns like server-side rendering (SSR), static site generation (SSG), and/or React Server Components (RSC) yourself if you want them. Even if you don't need these features now, they may require work in the future.

---

## Why this is harder than a framework

Building from scratch means you own the integration of routing, data-fetching, code-splitting, and rendering strategies. Frameworks have spent years solving these carefully. Choose "from scratch" deliberately, knowing the tradeoffs.

---

## Recap
- Start with a build tool: **Vite** (recommended), Parcel, or RSBuild.
- You get a client-side SPA — add routing, data fetching, and code-splitting yourself.
- Advanced rendering (SSR, SSG, RSC) requires additional custom work.
- If you'll need these features, a framework saves significant effort.

**Next:** learn about the React [Setup](../../setup/setup/) tools (editor, TypeScript, DevTools).
