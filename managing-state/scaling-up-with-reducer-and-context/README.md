# Scaling Up with Reducer and Context

> Source: https://react.dev/learn/scaling-up-with-reducer-and-context · React 19.2

Reducers let you consolidate a component's state update logic. Context lets you pass information deep down to other components. You can combine reducers and context together to manage state of a complex screen.

## What you'll learn
- How to combine a reducer with context
- How to avoid passing state and dispatch through props
- How to keep context and state logic in a separate file

---

## Combining a reducer with context

In the [reducer introduction](../extracting-state-logic-into-a-reducer/), a `TaskApp` component holds the state in a reducer:

```jsx
const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);
```

Each child component then reads the `tasks` state and receives the `dispatch` function through props:

```jsx
<TaskList tasks={tasks} onChangeTask={handleChangeTask} onDeleteTask={handleDeleteTask} />
```

Passing `tasks` and `dispatch` down through props works for a small example, but as the app grows you may have dozens of components between the top and the ones that need this data. This is a common cause of **prop drilling**. A natural solution is to put both the `tasks` state and the `dispatch` function into [context](../passing-data-deeply-with-context/). This way, any component below `TaskApp` in the tree can read the tasks and dispatch actions without the repetitive "prop drilling".

Here is how you can combine a reducer with context:

### Step 1: Create the context

The `useReducer` Hook returns the current `tasks` and the `dispatch` function that lets you update them:

```jsx
const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);
```

To pass them down the tree, you will create *two* separate contexts:
- `TasksContext` provides the current list of tasks.
- `TasksDispatchContext` provides the function that lets components dispatch actions.

```jsx
// TasksContext.js
import { createContext } from 'react';

export const TasksContext = createContext(null);
export const TasksDispatchContext = createContext(null);
```

Here, you're passing `null` as the default value to both contexts. The actual values will be provided by the `TaskApp` component.

### Step 2: Put state and dispatch into context

Now you can import both contexts in your `TaskApp` component. Take the `tasks` and `dispatch` returned by `useReducer` and provide them to the entire tree below:

```jsx
import { TasksContext, TasksDispatchContext } from './TasksContext.js';

export default function TaskApp() {
  const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);
  return (
    <TasksContext value={tasks}>
      <TasksDispatchContext value={dispatch}>
        <h1>Day off in Kyoto</h1>
        <AddTask />
        <TaskList />
      </TasksDispatchContext>
    </TasksContext>
  );
}
```

For now, you pass the information both via props and in context. In the next step, you will remove prop passing.

### Step 3: Use context anywhere in the tree

Now you don't need to pass the list of tasks or the event handlers down the tree. Instead, any component that needs the task list can read it from the `TasksContext`:

```jsx
export default function TaskList() {
  const tasks = useContext(TasksContext);
  // ...
}
```

To update the list of tasks, any component can read the `dispatch` function from context and call it:

```jsx
export default function AddTask() {
  const [text, setText] = useState('');
  const dispatch = useContext(TasksDispatchContext);
  return (
    <>
      <input
        placeholder="Add task"
        value={text}
        onChange={e => setText(e.target.value)}
      />
      <button onClick={() => {
        setText('');
        dispatch({
          type: 'added',
          id: nextId++,
          text: text,
        });
      }}>Add</button>
    </>
  );
}
```

The `TaskApp` component does not pass any event handlers down, and the `TaskList` does not pass any event handlers to the `Task` component either. Each component reads the context that it needs.

**The state still "lives" in the top-level `TaskApp` component, managed with `useReducer`. But its `tasks` and `dispatch` are now available to every component below in the tree by importing and using these contexts.**

---

## Moving all wiring into a single file

You don't have to do this, but you could further declutter the components by moving both the reducer and the contexts into a single file. Currently, `TasksContext.js` contains only two context declarations. This file is about to get more crowded! You'll move the reducer into this file. Then you'll declare a new `TasksProvider` component in the same file. This component will tie all the pieces together:

```jsx
// TasksContext.js
import { createContext, useReducer } from 'react';

export const TasksContext = createContext(null);
export const TasksDispatchContext = createContext(null);

export function TasksProvider({ children }) {
  const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);

  return (
    <TasksContext value={tasks}>
      <TasksDispatchContext value={dispatch}>
        {children}
      </TasksDispatchContext>
    </TasksContext>
  );
}

function tasksReducer(tasks, action) {
  switch (action.type) {
    case 'added': {
      return [...tasks, { id: action.id, text: action.text, done: false }];
    }
    case 'changed': {
      return tasks.map(t => (t.id === action.task.id ? action.task : t));
    }
    case 'deleted': {
      return tasks.filter(t => t.id !== action.id);
    }
    default: {
      throw Error('Unknown action: ' + action.type);
    }
  }
}

const initialTasks = [
  { id: 0, text: 'Philosopher's Path', done: true },
  { id: 1, text: 'Visit the temple', done: false },
  { id: 2, text: 'Drink matcha', done: false },
];
```

This makes the `TaskApp` component simpler and cleaner:

```jsx
import { TasksProvider } from './TasksContext.js';

export default function TaskApp() {
  return (
    <TasksProvider>
      <h1>Day off in Kyoto</h1>
      <AddTask />
      <TaskList />
    </TasksProvider>
  );
}
```

You can also export functions that *use* the context from `TasksContext.js`, giving you custom Hooks:

```jsx
export function useTasks() {
  return useContext(TasksContext);
}

export function useTasksDispatch() {
  return useContext(TasksDispatchContext);
}
```

When a component needs to read the context, it can do it through these custom Hooks:

```jsx
const tasks = useTasks();
const dispatch = useTasksDispatch();
```

This doesn't change the behavior in any way, but it lets you later split these contexts further or add some logic to these functions. **Now all of the context and reducer wiring is in `TasksContext.js`. This keeps the components clean and uncluttered, focused on what they display rather than where they get the data.** You can think of `TasksProvider` as a part of the screen that knows how to deal with tasks, `useTasks` as a way to read them, and `useTasksDispatch` as a way to update them from any component below in the tree.

> **Note:** Functions like `useTasks` and `useTasksDispatch` are called **Custom Hooks.** Your function is considered a custom Hook if its name starts with `use`. This lets you use other Hooks, like `useContext`, inside of it.

---

## Recap
- You can combine a reducer with context to let any component read and update state above it.
- To provide state and dispatch to components below:
  1. Create two contexts (for state and for dispatch functions).
  2. Provide both contexts from the component that uses the reducer.
  3. Use either context from components that need to read them.
- You can further declutter the components by moving all wiring into one file.
  - You can export a `TasksProvider` component that provides context.
  - You can also export custom Hooks like `useTasks` and `useTasksDispatch` to read it.
- You can have many context-reducer pairs like this in your app.

**Next chapter:** [Escape Hatches](../../escape-hatches/escape-hatches/).
