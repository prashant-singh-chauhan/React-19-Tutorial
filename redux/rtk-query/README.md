# RTK Query

> Source: https://redux.js.org/rtk-query/overview · Redux Toolkit 2.x

**RTK Query** is a powerful data fetching and caching tool built into Redux Toolkit. It's designed to eliminate the need to hand-write data fetching and caching logic yourself. If you find yourself writing lots of thunks + slices just to `fetch`, cache, and track loading state, RTK Query does all of that for you.

## What you'll learn
- What problems RTK Query solves
- Defining an API "slice" with endpoints
- Using auto-generated query & mutation hooks

---

## Why RTK Query?

Data fetching and caching is really a different set of concerns than state management. Writing it by hand means repeatedly implementing:
- Tracking loading state (`isLoading`, `isFetching`, `isError`).
- Avoiding duplicate requests for the same data.
- Caching responses and reusing them across components.
- Re-fetching / invalidating stale data after mutations.

**RTK Query handles all of this for you** with a small amount of configuration. It's included in `@reduxjs/toolkit` (no extra install) and is built on the same Redux store, so it integrates with DevTools and the rest of your state.

---

## Defining an API slice

You create a single **API slice** per base URL using `createApi`. Endpoints are either **queries** (reads) or **mutations** (writes).

```js
// features/api/apiSlice.js
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react';

export const apiSlice = createApi({
  reducerPath: 'api',                       // where the cache lives in state
  baseQuery: fetchBaseQuery({ baseUrl: '/api' }),
  tagTypes: ['Post'],                       // for cache invalidation
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => '/posts',
      providesTags: ['Post'],
    }),
    getPostById: builder.query({
      query: (postId) => `/posts/${postId}`,
      providesTags: (result, error, id) => [{ type: 'Post', id }],
    }),
    addNewPost: builder.mutation({
      query: (initialPost) => ({
        url: '/posts',
        method: 'POST',
        body: initialPost,
      }),
      invalidatesTags: ['Post'],            // refetch posts after adding
    }),
  }),
});

// RTK Query auto-generates hooks for each endpoint:
export const {
  useGetPostsQuery,
  useGetPostByIdQuery,
  useAddNewPostMutation,
} = apiSlice;
```

---

## Adding the API slice to the store

```js
// app/store.js
import { configureStore } from '@reduxjs/toolkit';
import { apiSlice } from '../features/api/apiSlice';

export const store = configureStore({
  reducer: {
    [apiSlice.reducerPath]: apiSlice.reducer,
  },
  // Adds caching, invalidation, polling, etc.
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(apiSlice.middleware),
});
```

---

## Using query hooks

The generated `useGetPostsQuery()` hook fetches data on mount, caches it, and returns rich status flags:

```jsx
import { useGetPostsQuery } from '../api/apiSlice';

function PostsList() {
  const {
    data: posts,
    isLoading,
    isSuccess,
    isError,
    error,
  } = useGetPostsQuery();

  if (isLoading) return <p>Loading…</p>;
  if (isError) return <p>{error.toString()}</p>;

  return (
    <ul>
      {posts.map(post => <li key={post.id}>{post.title}</li>)}
    </ul>
  );
}
```

If two components call `useGetPostsQuery()`, RTK Query makes **one** request and shares the cached result. Data is kept while in use and garbage-collected shortly after no component needs it.

---

## Using mutation hooks

Mutation hooks return a trigger function and a status object:

```jsx
import { useAddNewPostMutation } from '../api/apiSlice';

function AddPostForm() {
  const [addNewPost, { isLoading }] = useAddNewPostMutation();

  async function handleSubmit(e) {
    e.preventDefault();
    const title = e.target.title.value;
    await addNewPost({ title }).unwrap(); // .unwrap() surfaces errors as throws
  }

  return (
    <form onSubmit={handleSubmit}>
      <input name="title" />
      <button disabled={isLoading}>Save Post</button>
    </form>
  );
}
```

Because `addNewPost` was defined with `invalidatesTags: ['Post']`, RTK Query automatically **re-fetches** the posts list after a successful add — no manual cache updating required.

---

## Key features you get for free
- **Caching & deduplication** of requests.
- **Automatic re-fetching** via tag-based invalidation.
- **Loading/error flags** (`isLoading`, `isFetching`, `isSuccess`, `isError`).
- **Polling**, `refetchOnFocus`, `refetchOnReconnect`.
- **Optimistic updates** and manual cache manipulation when needed.
- **Prefetching** for snappier navigation.

---

## RTK Query vs. other data libraries

RTK Query plays a similar role to **TanStack Query (React Query)** or **SWR**. Choose RTK Query when you're already using Redux Toolkit and want your server cache integrated with your Redux store and DevTools. If you're *not* using Redux at all, TanStack Query or SWR may be a lighter choice.

---

## Recap
- **RTK Query** is Redux Toolkit's built-in data fetching & caching layer — no separate install.
- Define one **API slice** with `createApi`, containing **query** (read) and **mutation** (write) endpoints.
- It auto-generates typed hooks like `useGetPostsQuery` and `useAddNewPostMutation`.
- You get caching, request deduplication, loading/error flags, and tag-based auto re-fetching for free.
- Prefer it over hand-written thunks for server data when you're already using Redux.

**Next:** [Redux vs. Context + useReducer](../redux-vs-context/).
