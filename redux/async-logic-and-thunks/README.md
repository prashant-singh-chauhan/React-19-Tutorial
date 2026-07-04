# Async Logic & Thunks

> Source: https://redux.js.org/tutorials/essentials/part-5-async-logic · Redux Toolkit 2.x

Reducers must be pure and synchronous — they can't do API calls, timers, or other side effects. So where does async logic (like data fetching) go in Redux? The answer is **middleware**, and the standard middleware for async logic is the **thunk**.

## What you'll learn
- What a thunk is
- Writing async logic with `createAsyncThunk`
- Handling pending/fulfilled/rejected states in a slice

---

## What is a thunk?

The word "thunk" means "a piece of code that does some delayed work". A **Redux thunk** is a function that you can dispatch, which contains async logic. It receives `dispatch` and `getState` as arguments, so it can dispatch actions before, during, and after the async work.

The **thunk middleware** is included and enabled by default when you use `configureStore`, so you can dispatch thunks right away.

```js
// A hand-written thunk
export const incrementIfOdd = amount => (dispatch, getState) => {
  const currentValue = getState().counter.value;
  if (currentValue % 2 === 1) {
    dispatch(incrementByAmount(amount));
  }
};

// Dispatch it like any action:
dispatch(incrementIfOdd(5));
```

Thunks let you write logic that needs to *read* current state or run *async* code, while keeping your reducers pure.

---

## `createAsyncThunk`

For the very common case of "fetch data, then store the result", Redux Toolkit provides `createAsyncThunk`. It abstracts the standard pattern of dispatching *pending / fulfilled / rejected* actions around an async request.

```js
// features/users/usersSlice.js
import { createAsyncThunk, createSlice } from '@reduxjs/toolkit';
import { client } from '../../api/client';

// 1. Define the async thunk
export const fetchUsers = createAsyncThunk(
  'users/fetchUsers',        // action type prefix
  async () => {
    const response = await client.get('/fakeApi/users');
    return response.data;    // becomes action.payload on "fulfilled"
  }
);

const usersSlice = createSlice({
  name: 'users',
  initialState: {
    entities: [],
    status: 'idle',   // 'idle' | 'loading' | 'succeeded' | 'failed'
    error: null,
  },
  reducers: {
    // ...synchronous reducers here
  },
  // 2. Handle the thunk's lifecycle actions
  extraReducers: (builder) => {
    builder
      .addCase(fetchUsers.pending, (state) => {
        state.status = 'loading';
      })
      .addCase(fetchUsers.fulfilled, (state, action) => {
        state.status = 'succeeded';
        state.entities = action.payload;
      })
      .addCase(fetchUsers.rejected, (state, action) => {
        state.status = 'failed';
        state.error = action.error.message;
      });
  },
});

export default usersSlice.reducer;
```

`createAsyncThunk` automatically generates three action types:
- `users/fetchUsers/pending` — dispatched when the async function starts.
- `users/fetchUsers/fulfilled` — dispatched when it resolves; the returned value becomes `action.payload`.
- `users/fetchUsers/rejected` — dispatched when it throws; error info is in `action.error`.

You handle these in **`extraReducers`** (for actions defined outside this slice), using the `builder` callback and `addCase`.

---

## Dispatching and reading it in a component

```jsx
import { useEffect } from 'react';
import { useSelector, useDispatch } from 'react-redux';
import { fetchUsers } from './usersSlice';

function UsersList() {
  const dispatch = useDispatch();
  const users = useSelector(state => state.users.entities);
  const status = useSelector(state => state.users.status);
  const error = useSelector(state => state.users.error);

  useEffect(() => {
    if (status === 'idle') {
      dispatch(fetchUsers());
    }
  }, [status, dispatch]);

  if (status === 'loading') return <p>Loading…</p>;
  if (status === 'failed') return <p>Error: {error}</p>;

  return (
    <ul>
      {users.map(user => <li key={user.id}>{user.name}</li>)}
    </ul>
  );
}
```

The `status` field guards against fetching more than once and drives the loading/error UI.

---

## Passing arguments and handling errors

You can pass a single argument to the thunk (destructure it as the first parameter), and use the `thunkAPI` (second parameter) for `dispatch`, `getState`, `rejectWithValue`, and more:

```js
export const fetchUserById = createAsyncThunk(
  'users/fetchById',
  async (userId, { rejectWithValue }) => {
    try {
      const response = await client.get(`/users/${userId}`);
      return response.data;
    } catch (err) {
      // Return a custom, serializable error payload
      return rejectWithValue(err.response.data);
    }
  }
);
```

Use `rejectWithValue` when you want the `rejected` action's `action.payload` to contain your own error details instead of the generic thrown error.

---

## Other async options

- **Hand-written thunks** — for logic that isn't a straightforward "fetch and store".
- **Listener middleware (`createListenerMiddleware`)** — RTK's built-in way to run logic *in response to* dispatched actions (a lighter-weight alternative to redux-saga/redux-observable).
- **RTK Query** — for data fetching and caching, this is the *recommended* approach and often replaces hand-written thunks entirely. See the [next page](../rtk-query/).

---

## Recap
- Reducers stay pure; async logic lives in **thunks** (enabled by default in `configureStore`).
- A thunk is a dispatchable function receiving `(dispatch, getState)`.
- `createAsyncThunk` handles the pending/fulfilled/rejected pattern for async requests.
- Handle those lifecycle actions in the slice's `extraReducers` with the `builder` API.
- Track a `status` field to drive loading/error UI and avoid duplicate fetches.
- For most data fetching, consider **RTK Query** instead of writing thunks by hand.

**Next:** [RTK Query](../rtk-query/).
