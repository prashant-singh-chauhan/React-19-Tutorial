# Extracting State Logic into a Reducer

> Source: https://react.dev/learn/extracting-state-logic-into-a-reducer · React 19.2

Components with many state updates spread across many event handlers can get overwhelming. For these cases, you can consolidate all the state update logic outside your component in a single function, called a **reducer**.

## What you'll learn
- What a reducer function is
- How to refactor `useState` to `useReducer`
- When to use a reducer
- How to write one well

---

## Consolidate state logic with a reducer

As your components grow in complexity, it can get harder to see at a glance all the different ways in which a component's state gets updated. For example, a task-list component holds an array of `tasks` in state and uses three different event handlers to add, remove, and edit tasks.

Each of its event handlers calls `setTasks` in order to update the state. As this component grows, so does the amount of state logic sprinkled throughout it. To reduce this complexity and keep all your logic in one easy-to-access place, you can move that state logic into a single function outside your component, called a **"reducer"**.

Reducers are a different way to handle state. You can migrate from `useState` to `useReducer` in three steps:

1. **Move** from setting state to dispatching actions.
2. **Write** a reducer function.
3. **Use** the reducer from your component.

### Step 1: Move from setting state to dispatching actions

Your event handlers currently specify *what to do* by setting state. Remove all the state setting logic. Instead of telling React "what to do" by setting state, you specify "what the user just did" by dispatching "actions" from your event handlers:

```jsx
function handleAddTask(text) {
  dispatch({
    type: 'added',
    id: nextId++,
    text: text,
  });
}

function handleChangeTask(task) {
  dispatch({
    type: 'changed',
    task: task,
  });
}

function handleDeleteTask(taskId) {
  dispatch({
    type: 'deleted',
    id: taskId,
  });
}
```

The object you pass to `dispatch` is called an **"action"**. It is a regular JavaScript object. You decide what to put in it, but generally it should contain the minimal information about *what happened*. (You will add the `dispatch` function itself in a later step.)

> **Note:** An action object can have any shape. By convention, it is common to give it a string `type` that describes what happened, and pass any additional information in other fields. The `type` is specific to a component, so in this example either `'added'` or `'added_task'` would be fine. Choose a name that says what happened!

### Step 2: Write a reducer function

A reducer function is where you will put your state logic. It takes two arguments, the current state and the action object, and it returns the next state:

```jsx
function tasksReducer(tasks, action) {
  switch (action.type) {
    case 'added': {
      return [...tasks, {
        id: action.id,
        text: action.text,
        done: false
      }];
    }
    case 'changed': {
      return tasks.map(t => {
        if (t.id === action.task.id) {
          return action.task;
        } else {
          return t;
        }
      });
    }
    case 'deleted': {
      return tasks.filter(t => t.id !== action.id);
    }
    default: {
      throw Error('Unknown action: ' + action.type);
    }
  }
}
```

React will set the state to what you return from the reducer.

> **Why are they called reducers?** Although reducers can "reduce" the amount of code inside your component, they are actually named after the `reduce()` operation that you can perform on arrays. The `reduce()` operation lets you take an array and "accumulate" a single value out of many. React reducers are an example of the same idea: they take the *state so far* and the *action*, and return the *next state*. In this way, they accumulate actions over time into state.

> **Note:** We recommend wrapping each `case` block into `{` and `}` curly braces so that variables declared inside of different `case`s don't clash with each other. Also, a `case` should usually end in a `return`.

### Step 3: Use the reducer from your component

Finally, hook up the `tasksReducer` to your component. Import the `useReducer` Hook from React:

```jsx
import { useReducer } from 'react';
```

Then you can replace `useState`:

```jsx
const [tasks, setTasks] = useState(initialTasks);
```

with `useReducer` like this:

```jsx
const [tasks, dispatch] = useReducer(tasksReducer, initialTasks);
```

The `useReducer` Hook is similar to `useState` — you must pass it an initial state and it returns a stateful value and a way to set state (in this case, the dispatch function). But it's a little different: the `useReducer` Hook takes two arguments:
1. A **reducer function**
2. An **initial state**

And it returns:
1. A **stateful value**
2. A **dispatch function** (to "dispatch" user actions to the reducer)

---

## Comparing `useState` and `useReducer`

Reducers are not without downsides! Here are a few ways you can compare them:

- **Code size:** Generally, with `useState` you have to write less code upfront. With `useReducer`, you have to write both a reducer function *and* dispatch actions. However, `useReducer` can help cut down on the code if many event handlers modify state in a similar way.
- **Readability:** `useState` is very easy to read when the state updates are simple. When they get more complex, they can bloat your component's code and make it difficult to scan. In this case, `useReducer` lets you cleanly separate the *how* of update logic from the *what happened* of event handlers.
- **Debugging:** When you have a bug with `useState`, it can be difficult to tell *where* the state was set incorrectly, and *why*. With `useReducer`, you can add a console log into your reducer to see every state update, and *why* it happened (due to which `action`). If each `action` is correct, you'll know that the mistake is in the reducer logic itself. However, you have to step through more code than with `useState`.
- **Testing:** A reducer is a pure function that doesn't depend on your component. This means that you can export and test it separately in isolation. While generally it's best to test components in a more realistic environment, for complex state update logic it can be useful to assert that your reducer returns a particular state for a particular initial state and action.
- **Personal preference:** Some people like reducers, others don't. That's okay. It's a matter of preference. You can always convert between `useState` and `useReducer` back and forth: they are equivalent!

**We recommend using a reducer if you often encounter bugs due to incorrect state updates in some component, and want to introduce more structure to its code.** You don't have to use reducers for everything: feel free to mix and match! You can even `useState` and `useReducer` in the same component.

---

## Writing reducers well

Keep these two tips in mind when writing reducers:

- **Reducers must be pure.** Similar to [state updater functions](../../adding-interactivity/queueing-a-series-of-state-updates/), reducers run during rendering! (Actions are queued until the next render.) This means that reducers must be pure — same inputs always result in the same output. They should not send requests, schedule timeouts, or perform any side effects (operations that impact things outside the component). They should update objects and arrays without mutations.
- **Each action describes a single user interaction, even if that leads to multiple changes in the data.** For example, if a user presses "Reset" on a form with five fields managed by a reducer, it makes more sense to dispatch one `reset_form` action rather than five separate `set_field` actions. If you log every action in a reducer, that log should be clear enough for you to reconstruct what interactions or responses happened in what order. This helps with debugging!

---

## Writing concise reducers with Immer

Just like with [updating objects](../../adding-interactivity/updating-objects-in-state/) and [arrays](../../adding-interactivity/updating-arrays-in-state/) in regular state, you can use the **Immer** library to make reducers more concise. Here, `useImmerReducer` lets you mutate the state with `push` or `arr[i] =` assignment:

```jsx
import { useImmerReducer } from 'use-immer';

function tasksReducer(draft, action) {
  switch (action.type) {
    case 'added': {
      draft.push({
        id: action.id,
        text: action.text,
        done: false
      });
      break;
    }
    case 'changed': {
      const index = draft.findIndex(t => t.id === action.task.id);
      draft[index] = action.task;
      break;
    }
    case 'deleted': {
      return draft.filter(t => t.id !== action.id);
    }
    default: {
      throw Error('Unknown action: ' + action.type);
    }
  }
}

// In the component:
const [tasks, dispatch] = useImmerReducer(tasksReducer, initialTasks);
```

Reducers must be pure, so they shouldn't mutate state. But Immer provides you with a special `draft` object which is safe to mutate. Under the hood, Immer will create a copy of your state with the changes you made to the `draft`.

---

## Recap
- To convert from `useState` to `useReducer`:
  1. Dispatch actions from event handlers.
  2. Write a reducer function that returns the next state for a given state and action.
  3. Replace `useState` with `useReducer`.
- Reducers require you to write a bit more code, but they help with debugging and testing.
- Reducers must be pure.
- Each action describes a single user interaction.
- Use Immer if you want to write reducers in a mutating style.

**Next:** [Passing Data Deeply with Context](../passing-data-deeply-with-context/).
