# Creating a React App

> Source: https://react.dev/learn/creating-a-react-app · React 19.2

If you want to build a new app or website with React, the React team recommends **starting with a framework**. These frameworks handle common needs — routing, data fetching, and server rendering — so you can focus on your product.

> **Note:** Create React App (CRA) has been **deprecated**. New apps should start with one of the frameworks below or a build tool like Vite.

---

## Full-stack frameworks

These recommended frameworks support everything you need to deploy and scale your app in production. They have adopted React's latest features.

### Next.js (App Router)
Maintained by Vercel. A full-stack React framework with file-based routing, Server Components, and flexible rendering.

```bash
npx create-next-app@latest
```

### React Router (v7 / framework mode)
The most popular routing library for React, paired with Vite. Formerly known as Remix.

```bash
npx create-react-router@latest
```

### Expo (for native apps)
Build universal apps for Android, iOS, and web using truly native UI.

```bash
npx create-expo-app@latest
```

### TanStack Start
A full-stack React framework powered by TanStack Router with full-document SSR, streaming, and server functions.

```bash
npx create-start-app@latest
```

---

## Which features do frameworks provide?

Frameworks solve problems that every growing app eventually faces:

- **Routing** — mapping URLs to pieces of your UI, including nested routes and layouts.
- **Data fetching** — coordinated loading with support for waterfalls, caching, and Suspense.
- **Code-splitting** — automatically splitting your app into bundles that load on demand.
- **Server rendering / Static generation** — producing HTML on the server for faster first loads and SEO.

Implementing these well yourself is hard; frameworks give you battle-tested solutions.

---

## Do you have to use a framework?

No. You can [build a React app from scratch](../build-a-react-app-from-scratch/) with a build tool like Vite, Parcel, or RSBuild. This is a good choice if:
- You're learning how the pieces fit together.
- Your app has unusual constraints not served by existing frameworks.
- You want to build your own framework.

---

## Bleeding-edge React features

Some React features (like React Server Components) require deep integration with a bundler and server. The recommended frameworks above already support these. If you build from scratch, you'll need to implement them yourself.

---

## Recap
- The React team recommends starting new apps with a framework.
- Popular choices: **Next.js**, **React Router (v7)**, **Expo**, **TanStack Start**.
- Create React App is deprecated; use a framework or Vite instead.
- Frameworks give you routing, data fetching, code-splitting, and server rendering out of the box.

**Next:** [Build a React App from Scratch](../build-a-react-app-from-scratch/) if you'd rather not use a framework.
