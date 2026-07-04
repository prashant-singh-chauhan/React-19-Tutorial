# The Complete React Syllabus — Every Topic (2026)

An exhaustive index of React topics, from language prerequisites to framework internals and the full ecosystem. This is a **reference map**, not a learning order — use the React 19.2 Roadmap for a sequenced path. Topics reflect React 19.2 and the 2026 ecosystem. Items marked *(legacy)* are for reading/maintaining old code, not for new projects.

---

## Part 1 — Prerequisites

**JavaScript (ES2023+)**
- Variables (`let`, `const`), scope, hoisting, the temporal dead zone
- Data types, coercion, equality (`==` vs `===`)
- Functions, arrow functions, closures, `this` binding, `call`/`apply`/`bind`
- Objects, prototypes, classes, inheritance
- Arrays & methods: `map`, `filter`, `reduce`, `forEach`, `find`, `some`, `every`, `flatMap`, `sort`
- Destructuring, spread/rest, default parameters
- Template literals, tagged templates
- Optional chaining `?.`, nullish coalescing `??`, logical assignment
- Modules: `import`/`export`, default vs named, dynamic `import()`
- Async: callbacks, Promises, `async`/`await`, `Promise.all`/`allSettled`/`race`, microtasks
- Immutability patterns, pure functions
- The event loop, `fetch`, `AbortController`
- Iterators, generators, `Symbol`, `Map`/`Set`/`WeakMap`

**TypeScript**
- Basic & advanced types, unions, intersections, literals
- Interfaces vs type aliases, generics, utility types (`Partial`, `Pick`, `Omit`, `Record`, `ReturnType`)
- Discriminated unions, type narrowing, type guards
- Typing React (see Part 12)

**Tooling foundations**
- Node.js, npm / pnpm / yarn / bun, `package.json`, semver
- Git basics; the terminal
- Browser DevTools

---

## Part 2 — React Core Fundamentals

- What React is; declarative UI; the component model
- **JSX**: syntax, expressions `{}`, attributes, `className`, self-closing tags, comments
- JSX compilation (the new JSX transform), `React.createElement`
- **Elements vs Components**
- **Function components** (the standard)
- **Props**: passing, destructuring, default values, `children`, prop drilling
- **Rendering**: the render → commit cycle, re-render triggers
- **Lists & keys**: why stable keys matter, index-as-key pitfalls
- **Conditional rendering**: `&&`, ternary, early return, element variables
- **Fragments** (`<>...</>`, `<Fragment key>`)
- **Events**: synthetic events, handlers, passing arguments, `event.preventDefault`, event pooling history
- **State** concept: what state is, immutability, batching of updates
- **Lifting state up**; single source of truth
- Composition over inheritance
- **Portals** (`createPortal`) — modals, tooltips outside the DOM tree
- **Refs** basics (`useRef`, callback refs, `ref` as a prop in React 19)
- **Strict Mode** and double-invocation in dev
- **`key` for resetting state**

---

## Part 3 — Hooks (Complete)

**Rules of Hooks** — top-level only, from React functions only; the ESLint plugin

**State hooks**
- `useState`
- `useReducer` — reducer pattern, actions, dispatch

**Context hooks**
- `useContext` — consuming context

**Ref hooks**
- `useRef`
- `useImperativeHandle` — customizing exposed ref handles
- `useDebugValue` — labeling custom hooks in DevTools

**Effect hooks**
- `useEffect` — dependencies, cleanup, when *not* to use it
- `useLayoutEffect` — synchronous, pre-paint
- `useInsertionEffect` — for CSS-in-JS libraries
- `useEffectEvent` *(React 19.2)* — non-reactive logic in effects

**Performance hooks**
- `useMemo` — memoize values
- `useCallback` — memoize functions
- `useTransition` — non-urgent updates, `isPending`
- `useDeferredValue` — deferred re-rendering

**Concurrent / external hooks**
- `useSyncExternalStore` — subscribing to external stores
- `useId` — stable unique IDs for a11y/SSR

**React 19 async & form hooks**
- `use()` — read Promises and Context during render
- `useActionState` — action state (data + pending + error)
- `useOptimistic` — optimistic UI updates
- `useFormStatus` — pending state of a parent form

**Custom hooks**
- Extracting logic, composition of hooks, naming conventions
- Common patterns: `useToggle`, `useLocalStorage`, `useFetch`, `useDebounce`, `useMediaQuery`, `usePrevious`, `useEventListener`, `useIntersectionObserver`

---

## Part 4 — Component Patterns & Design

- Controlled vs uncontrolled components
- Container / presentational (smart/dumb) components
- **Compound components** (e.g. `<Tabs><Tab/></Tabs>`)
- **Render props**
- **Higher-Order Components (HOCs)**
- Provider pattern
- **Headless components** / hooks-as-logic
- Slots / composition via `children` and named props
- The "children as a prop" server/client boundary pattern
- Polymorphic components (`as` prop)
- State reducer pattern
- Prop getters
- Component-driven development (Storybook)
- Error boundaries as a pattern

---

## Part 5 — State Management

**Built-in**
- Local state (`useState`/`useReducer`)
- Lifting state, derived state
- **Context API** — providers, `<Context>` as provider (React 19), avoiding re-renders, splitting contexts, memoizing values
- Context + `useReducer` as a store

**Client-state libraries**
- **Redux** + **Redux Toolkit (RTK)** — store, slices, `createSlice`, actions, selectors, `useSelector`/`useDispatch`, Immer, `createAsyncThunk`, middleware (Thunk, Saga, Listener), Redux DevTools, time-travel debugging, **RTK Query**
- **Zustand** — `create`, selectors, `persist`/`devtools`/`immer` middleware, slices pattern
- **Jotai** — atoms, derived atoms, atom families, provider-less
- **Recoil** *(archived — legacy)*
- **MobX** — observables, actions, reactions, computed
- **Valtio** — proxy-based state
- **Nanostores** — tiny, framework-agnostic
- **XState** — state machines & statecharts, actors
- **TanStack Store**

**Server-state libraries**
- **TanStack Query (React Query)** — `useQuery`, `useMutation`, `useInfiniteQuery`, caching, stale/GC time, invalidation, optimistic updates, prefetching, pagination
- **SWR**
- **RTK Query** (Redux's data layer)
- **Apollo Client** (GraphQL)

**Concepts**
- Server state vs client state vs URL state vs form state (the 2026 mental model)
- Choosing the right tool by data origin & update frequency

---

## Part 6 — Forms & Validation

- Controlled vs uncontrolled inputs
- `FormData`, native form validation
- **React Hook Form** — register, `useForm`, `Controller`, minimal re-renders
- **Formik** *(older, still common)*
- Validation schemas: **Zod**, **Yup**, **Valibot**
- React 19 form primitives: `<form action>`, `useActionState`, `useFormStatus`, `useOptimistic`
- Field arrays, dynamic/multi-step forms, wizards
- File uploads, accessibility in forms, error UX

---

## Part 7 — Routing

**Libraries**
- **React Router (v7)** — routes, nested routes, `<Outlet>`, dynamic segments, loaders & actions (data APIs), `useNavigate`, params, search params, lazy routes; Framework mode (formerly Remix)
- **TanStack Router** — type-safe routing, search-param state, loaders
- **Wouter** — minimal router
- Framework routers: Next.js App Router, TanStack Start, Astro

**Concepts**
- Nested layouts, dynamic & catch-all routes, route groups
- Data loading per route, route guards / protected routes
- Code splitting per route
- Search params as state; scroll restoration
- Client-side vs server-side navigation, prefetching

---

## Part 8 — Data Fetching & Async

- `fetch`, `AbortController`, cancellation, race conditions
- **Suspense** — boundaries, fallbacks, nesting, SSR streaming
- **`use()`** for reading Promises
- **Actions** — async transitions with pending/error/optimistic
- **Error boundaries** — `getDerivedStateFromError`, `componentDidCatch`, `react-error-boundary`
- Loading/empty/error states; skeletons
- Optimistic updates, retries, exponential backoff
- Polling, real-time (WebSockets, SSE), subscriptions
- Caching strategies, request deduplication
- **GraphQL**: Apollo, Relay, urql; queries, mutations, fragments, cache
- **tRPC** — end-to-end type-safe APIs
- REST clients (Axios, ky), OpenAPI codegen

---

## Part 9 — Performance Optimization

- How rendering works; identifying wasted re-renders
- **Memoization**: `React.memo`, `useMemo`, `useCallback`
- **React Compiler** *(stable 1.0)* — automatic memoization; when it helps and its limits
- **Code splitting**: `React.lazy` + Suspense, dynamic `import()`, route-based splitting
- **List virtualization**: TanStack Virtual, react-window, react-virtuoso
- **Concurrent features**: `useTransition`, `useDeferredValue`, priority
- Bundle analysis & tree-shaking; reducing bundle size
- Image/asset optimization, lazy loading
- Avoiding prop-drilling-induced re-renders; state colocation
- Profiling: React DevTools Profiler, **Performance Tracks** *(19.2)*, `why-did-you-render`
- Web Vitals (LCP, INP, CLS), lighthouse
- Debouncing/throttling, `startTransition`

---

## Part 10 — React 19 / 19.2 Modern Features

- **Actions** & async transitions
- **Server Components (RSC)** — server-only rendering, zero client JS
- **Server Functions / Server Actions** (`"use server"`)
- **Asset loading** — preloading, `preload`/`preinit` APIs, stylesheet/script ordering
- **Document metadata** — native `<title>`/`<meta>`/`<link>` hoisting
- `ref` as a prop (no more `forwardRef` needed)
- **Context as a provider** (`<Context>` instead of `<Context.Provider>`)
- Cleanup functions for refs
- `useActionState`, `useOptimistic`, `useFormStatus`, `use()`
- **`<Activity>`** *(19.2)* — hide/restore UI + state, pre-render hidden parts
- **`useEffectEvent`** *(19.2)*
- **`cacheSignal`** *(19.2, RSC)*
- **Partial Pre-rendering** *(19.2)* — `prerender` + `resume`
- **Performance Tracks** *(19.2)* in browser devtools
- **View Transitions** & `<ViewTransition>` — animated route/state transitions
- Batching of Suspense boundary reveals
- Web Streams SSR support
- Hydration error improvements, better error messages

---

## Part 11 — Server-Side React & Rendering

- **CSR** (client-side rendering) vs **SSR** vs **SSG** vs **ISR**
- **Hydration** — how it works, hydration mismatches, selective/progressive hydration
- **Streaming SSR** — flushing HTML progressively
- **React Server Components** architecture; the server/client boundary
- **Partial Prerendering (PPR)**
- **Meta-frameworks**:
  - **Next.js** (App Router, RSC, Server Actions)
  - **React Router v7 / Remix** (framework mode)
  - **TanStack Start**
  - **Astro** (islands architecture)
  - **Gatsby** *(legacy-leaning)*
  - **RedwoodJS**
- SEO for React apps; metadata; sitemaps; Open Graph
- Edge vs Node runtimes

---

## Part 12 — TypeScript with React

- Typing props (interfaces, optional, `children` as `ReactNode`)
- Typing `useState`, `useReducer`, `useRef`, `useContext`
- Typing events (`React.ChangeEvent`, `MouseEvent`, etc.)
- Generic components & hooks
- Discriminated unions for component variants
- `React.FC` debate; return types
- Typing HOCs, render props, polymorphic `as` props
- Utility types for React; `ComponentProps<typeof X>`
- Typing context, reducers, and Redux/Zustand stores
- `satisfies`, const assertions, template literal types in props

---

## Part 13 — Styling

**Approaches**
- Plain CSS, CSS Modules
- **Tailwind CSS** (v4) — utility-first, config, `@apply`, design tokens
- **CSS-in-JS**: styled-components, Emotion, `useInsertionEffect`
- **Zero-runtime CSS-in-JS**: vanilla-extract, Linaria, PandaCSS, StyleX
- Sass/SCSS, PostCSS, CSS variables, container queries
- CSS reset/normalize; theming (dark mode)

**Component libraries / design systems**
- **shadcn/ui** (Radix + Tailwind, copy-in)
- **Radix UI** / **Headless UI** / **React Aria** — headless/accessible primitives
- **Material UI (MUI)**, **Chakra UI**, **Ant Design**, **Mantine**, **Bootstrap (React-Bootstrap)**
- Building your own design system; tokens; theming

---

## Part 14 — Testing

- Testing philosophy: behavior over implementation; the testing trophy
- **Vitest** / **Jest** — unit tests, mocking, snapshots
- **React Testing Library (RTL)** — queries by role, `user-event`, `screen`, async utilities
- **Enzyme** *(legacy)*
- **MSW (Mock Service Worker)** — network mocking
- **Playwright** / **Cypress** — end-to-end tests
- **Storybook** — component isolation, interaction & visual tests
- Testing hooks, context, reducers; testing Server Components
- Accessibility testing (axe), visual regression
- Coverage, CI integration

---

## Part 15 — Build Tooling & Dev Environment

- **Vite** — the SPA standard; config, plugins, HMR
- **Webpack** *(legacy but widespread)*
- **Turbopack** (Next.js default), **esbuild**, **Rollup**, **Parcel**, **Rspack**
- Transpilers: **Babel**, **SWC**, the JSX transform
- **ESLint** (incl. `eslint-plugin-react-hooks` v6), **Prettier**, **Biome**
- **Create React App** *(deprecated — don't use)*
- Environment variables, `.env`, path aliases
- Monorepos: **Turborepo**, **Nx**, pnpm workspaces
- Module federation / micro-frontends

---

## Part 16 — Accessibility (a11y)

- Semantic HTML first
- ARIA roles, states, properties (and when *not* to use ARIA)
- Keyboard navigation, focus management, focus traps
- Screen reader behavior, live regions
- Color contrast, reduced motion, WCAG 2.1/2.2 AA
- Accessible forms, modals, menus; `useId` for labels
- Tools: axe DevTools, eslint-plugin-jsx-a11y, React Aria

---

## Part 17 — Animation

- CSS transitions/animations in React
- **Motion** (formerly Framer Motion) — `motion` components, variants, gestures, layout animations
- **React Spring** — physics-based
- **GSAP** with React
- **View Transitions API** / React `<ViewTransition>`
- **AutoAnimate**, **React Transition Group**
- **Lottie** (After Effects animations)
- Scroll-linked animations, `react-intersection-observer`

---

## Part 18 — Data Viz, Tables & Rich UI Ecosystem

- **Charts**: Recharts, visx, nivo, Victory, Chart.js (react-chartjs-2), ECharts
- **Tables/Data grids**: TanStack Table, AG Grid, MUI DataGrid
- **Drag & drop**: dnd-kit, react-dnd, @hello-pangea/dnd
- **Virtualization**: TanStack Virtual, react-window, react-virtuoso
- **Rich text editors**: Lexical, Slate, TipTap, ProseMirror
- **Maps**: react-leaflet, react-map-gl (Mapbox), Google Maps React
- **3D**: react-three-fiber + drei (Three.js), react-babylonjs
- **Date pickers**, **command palettes** (cmdk), **carousels** (Embla), toasts (Sonner), **file uploads**
- **Icons**: lucide-react, react-icons, heroicons

---

## Part 19 — Cross-Platform React

- **React Native** — core components, styling, navigation (React Navigation), platform APIs
- **Expo** — managed workflow, EAS build/update, Expo Router
- **React Native Web** — sharing code with web
- **Tauri** / **Electron** (React desktop apps)
- New Architecture (Fabric, TurboModules, Hermes), React 19.2 in RN
- Other renderers: React PDF, Ink (CLI), react-three-fiber

---

## Part 20 — Advanced Concepts & Internals

- **Virtual DOM** & diffing
- **Reconciliation** & the **Fiber** architecture
- Render phase vs commit phase
- **Concurrent rendering**, lanes, interruptibility, priority
- Automatic batching
- How Suspense works internally
- The rules of React (purity, idempotency, no side effects in render)
- Reactivity model; why immutability matters
- Bailing out of renders
- The React runtime & scheduler
- Writing a custom renderer (react-reconciler)
- The React Compiler's internals (build-time memoization)

---

## Part 21 — Full-Stack & Integrations

- **Authentication**: Auth.js (NextAuth v5), Clerk, Firebase Auth, Supabase Auth, Lucia; sessions vs JWT, OAuth, RBAC
- **Databases/ORMs** (via server): Prisma, Drizzle, Kysely
- **Backends-as-a-service**: Supabase, Firebase, Appwrite
- **API layers**: tRPC, GraphQL, REST, OpenAPI
- **Payments**: Stripe React components
- **Real-time**: WebSockets, Server-Sent Events, Pusher, Ably, Liveblocks
- **File/media**: uploads, image CDNs, UploadThing

---

## Part 22 — Internationalization (i18n)

- **react-i18next** / i18next
- **FormatJS / react-intl**
- **Lingui**
- Pluralization, number/date/currency formatting (`Intl`)
- RTL support, locale routing

---

## Part 23 — Architecture & Patterns at Scale

- Folder structures: feature-based, **Feature-Sliced Design**, **Atomic Design**
- Separation of concerns; domain-driven structure
- **Micro-frontends** (Module Federation, single-spa)
- **Monorepos** (Turborepo, Nx)
- Dependency injection, service layers
- Clean architecture in React
- Error handling & logging strategy
- Feature flags, A/B testing
- **PWAs** — service workers, offline, installability, Workbox
- Design tokens & shared component libraries across teams

---

## Part 24 — Security

- XSS and `dangerouslySetInnerHTML` (sanitization, DOMPurify)
- CSRF considerations, Server Action security
- Auth token storage (cookies vs localStorage tradeoffs)
- Content Security Policy (CSP), nonces
- Dependency vulnerabilities, supply-chain hygiene
- Handling secrets (server-only), avoiding leaking env vars to the client

---

## Part 25 — Developer Tooling & Debugging

- **React DevTools** — components & profiler panels
- **Performance Tracks** *(19.2)* in browser devtools
- `why-did-you-render`
- Source maps, breakpoints, debugging hydration
- Redux DevTools, TanStack Query Devtools, Zustand devtools
- AI-assisted dev; framework MCP servers (e.g. Next.js DevTools MCP)

---

## Part 26 — Legacy Topics *(for reading/maintaining old code)*

- **Class components** — `render`, constructor, `this.state`, `this.setState`
- **Lifecycle methods** — `componentDidMount`, `componentDidUpdate`, `componentWillUnmount`, `shouldComponentUpdate`, `getDerivedStateFromProps`, `getSnapshotBeforeUpdate`
- Legacy lifecycle (`componentWillMount`/`ReceiveProps`/`Update` — `UNSAFE_`)
- **`forwardRef`** (superseded by ref-as-prop in React 19)
- Legacy Context API
- **PropTypes** (runtime prop validation)
- **Mixins**, `createReactClass`
- **Recoil** (archived)
- **Create React App** (deprecated)
- Enzyme (testing)
- Higher-order components as the primary reuse mechanism (pre-hooks)
- String refs; `ReactDOM.render` (pre-`createRoot`)

---

## How to navigate this syllabus

You don't learn these linearly or all at once. For a sequenced path with a timeline, use the **React 19.2 Roadmap**. As a rough priority:

1. **Must-know core:** Parts 1–4, 6, and the essential hooks in Part 3
2. **Real-app skills:** Parts 5, 7, 8, 12, 13, 14
3. **Modern & advanced:** Parts 9, 10, 11
4. **Specialize as needed:** Parts 16–25 depending on your work
5. **Reference only:** Part 26 (legacy) — read, don't write

No single developer knows all of this deeply — seniority is knowing the core cold and knowing *which* ecosystem tool to reach for when a problem appears.
