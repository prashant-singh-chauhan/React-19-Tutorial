# Using TypeScript

> Source: https://react.dev/learn/typescript · React 19.2

TypeScript is a popular way to add type definitions to JavaScript codebases. Out of the box, TypeScript supports JSX and you can get full React Web support by adding `@types/react` and `@types/react-dom` to your project.

## What you'll learn
- TypeScript with React components
- Examples of typing with Hooks
- Common types from `@types/react`

---

## Installation

All production-grade React frameworks offer support for TypeScript. Follow the framework-specific guide for installation:

- **Next.js** — `npx create-next-app@latest --typescript`
- **React Router / Vite** — select the TypeScript template

### Adding TypeScript to an existing project

Install the latest version of React's type definitions:

```bash
npm install @types/react @types/react-dom
```

Set these compiler options in your `tsconfig.json`:
- `dom` must be included in `lib` (`"lib": ["dom", "dom.iterable", "esnext"]`).
- `jsx` must be set to a valid option, e.g. `"jsx": "preserve"`.

---

## TypeScript with React Components

> Every file containing JSX must use the `.tsx` file extension. This tells TypeScript that this file contains JSX.

Writing TypeScript with React is very similar to writing JavaScript with React. The key difference is that you can provide types for your component's props.

```tsx
function MyButton({ title }: { title: string }) {
  return (
    <button>{title}</button>
  );
}

export default function MyApp() {
  return (
    <div>
      <h1>Welcome to my app</h1>
      <MyButton title="I'm a button" />
    </div>
  );
}
```

For more complex props, define an `interface` or `type`:

```tsx
interface MyButtonProps {
  /** The text to display inside the button */
  title: string;
  /** Whether the button can be interacted with */
  disabled: boolean;
}

function MyButton({ title, disabled }: MyButtonProps) {
  return (
    <button disabled={disabled}>{title}</button>
  );
}
```

---

## Typing Hooks

The `@types/react` package includes types for the built-in Hooks, so you can use them in your components with no additional setup. They are built to take into account the code you write, so you get inferred types much of the time.

### `useState`

```tsx
// Type inferred as `boolean`
const [enabled, setEnabled] = useState(false);
```

To specify an explicit type (e.g. for a union or when the initial value is `null`):

```tsx
type Status = 'idle' | 'loading' | 'success' | 'error';
const [status, setStatus] = useState<Status>('idle');

const [user, setUser] = useState<User | null>(null);
```

### `useReducer`

```tsx
interface State { count: number; }
type CounterAction =
  | { type: 'reset' }
  | { type: 'setCount'; value: State['count'] };

function stateReducer(state: State, action: CounterAction): State {
  switch (action.type) {
    case 'reset': return { count: 0 };
    case 'setCount': return { ...state, count: action.value };
    default: throw new Error('Unknown action');
  }
}
```

### `useContext`

```tsx
const ThemeContext = createContext<Theme | null>(null);
const theme = useContext(ThemeContext);
```

### `useRef`

```tsx
const inputRef = useRef<HTMLInputElement>(null);
```

### `useMemo` / `useCallback`

```tsx
const visibleTodos = useMemo(() => filterTodos(todos, tab), [todos, tab]);
const handleClick = useCallback(() => { /* ... */ }, []);
```

---

## Useful types

### DOM events

```tsx
function handleChange(event: React.ChangeEvent<HTMLInputElement>) {
  setValue(event.target.value);
}
```

### Children

```tsx
interface ModalRendererProps {
  title: string;
  children: React.ReactNode;
}
```

`React.ReactNode` accepts any renderable content (strings, elements, arrays, etc.). Use `React.ReactElement` when you only accept JSX elements.

### Style props

```tsx
interface MyComponentProps {
  style: React.CSSProperties;
}
```

---

## Recap
- Use `.tsx` files, and install `@types/react` and `@types/react-dom`.
- Type props with inline annotations, `interface`, or `type`.
- Built-in Hooks are typed; provide explicit generics when inference isn't enough (`useState<T>`, `useRef<T>`).
- Reach for `React.ReactNode`, `React.CSSProperties`, and `React.ChangeEvent<...>` for common cases.

**Next:** [React Developer Tools](../react-developer-tools/).
