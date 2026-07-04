# Updating Arrays in State

> Source: https://react.dev/learn/updating-arrays-in-state · React 19.2

Arrays are mutable in JavaScript, but you should treat them as immutable when you store them in state. Just like with objects, when you want to update an array stored in state, you need to create a new one (or make a copy of an existing one), and then set state to use the new array.

## What you'll learn
- How to add, remove, or change items in an array in React state
- How to update an object inside of an array
- How to make array copying less repetitive with Immer

---

## Updating arrays without mutation

In JavaScript, arrays are just another kind of object. Like with objects, **you should treat arrays in React state as read-only.** This means that you shouldn't reassign items inside an array like `arr[0] = 'bird'`, and you also shouldn't use methods that mutate the array, such as `push()` and `pop()`.

Instead, every time you want to update an array, you'll want to pass a *new* array to your state setting function. To do that, you can create a new array from the original array in your state by calling its non-mutating methods like `filter()` and `map()`. Then you can set your state to the resulting new array.

Here is a reference table of common array operations:

|          | avoid (mutates the array)         | prefer (returns a new array)       |
|----------|-----------------------------------|------------------------------------|
| adding   | `push`, `unshift`                 | `concat`, `[...arr]` spread syntax |
| removing | `pop`, `shift`, `splice`          | `filter`, `slice`                  |
| replacing| `splice`, `arr[i] = ...` assignment| `map`                             |
| sorting  | `reverse`, `sort`                 | copy the array first               |

Alternatively, you can [use Immer](#write-concise-update-logic-with-immer) which lets you use methods from both columns.

> **Pitfall:** Unfortunately, `slice` and `splice` are named similarly but are very different:
> - `slice` lets you copy an array or a part of it (non-mutating).
> - `splice` **mutates** the array (to insert or delete items).
> In React, you will be using `slice` (no `p`!) a lot more often because you don't want to mutate objects or arrays in state.

---

## Adding to an array

`push()` mutates an array, which you don't want. Instead, create a *new* array which contains the existing items *and* a new item at the end. Use the `...` array spread syntax:

```jsx
setArtists([
  ...artists, // Put old items first
  { id: nextId++, name: name } // then the new one at the end
]);
```

The array spread syntax also lets you *prepend* an item by placing it *before* the original `...artists`:

```jsx
setArtists([
  { id: nextId++, name: name },
  ...artists // Put old items at the end
]);
```

In this way, spread can do the job of both `push()` (adding to the end) and `unshift()` (adding to the beginning).

---

## Removing from an array

The easiest way to remove an item from an array is to *filter it out*. In other words, you will produce a new array that will not contain that item. To do this, use the `filter` method:

```jsx
setArtists(
  artists.filter(a => a.id !== artist.id)
);
```

This means "create an array that consists of those `artists` whose IDs are different from `artist.id`". In other words, each artist's "Delete" button will filter *that* artist out of the array, and then request a re-render with the resulting array. Note that `filter` does not modify the original array.

---

## Transforming an array

If you want to change some or all items of the array, you can use `map()` to create a **new** array. The function you pass to `map` can decide what to do with each item, based on its data or its index (or both):

```jsx
const nextShapes = shapes.map(shape => {
  if (shape.type === 'square') {
    return shape; // No change
  } else {
    return { ...shape, y: shape.y + 50 }; // Return a new circle 50px below
  }
});
setShapes(nextShapes);
```

---

## Replacing items in an array

It is particularly common to want to replace one or more items in an array. Assignments like `arr[0] = 'bird'` are mutating the original array, so instead you'll want to use `map` for this as well. To replace an item, create a new array with `map`. Inside your `map` call, you will receive the item index as the second argument. Use it to decide whether to return the original item (the first argument) or something else:

```jsx
const nextCounters = counters.map((c, i) => {
  if (i === index) {
    return c + 1; // Increment the clicked counter
  } else {
    return c; // The rest haven't changed
  }
});
setCounters(nextCounters);
```

---

## Inserting into an array

Sometimes, you may want to insert an item at a particular position that's neither at the beginning nor at the end. To do this, you can use the `...` array spread syntax together with the `slice()` method. The `slice()` method lets you cut a "slice" of the array. To insert an item, create an array that spreads the slice *before* the insertion point, then the new item, and then the rest of the original array:

```jsx
const insertAt = 1; // Could be any index
const nextArtists = [
  ...artists.slice(0, insertAt), // Items before the insertion point
  { id: nextId++, name: name },  // New item
  ...artists.slice(insertAt)     // Items after the insertion point
];
setArtists(nextArtists);
```

---

## Making other changes to an array

There are some things you can't do with the spread syntax and non-mutating methods like `map()` and `filter()` alone. For example, you may want to reverse or sort an array. The JavaScript `reverse()` and `sort()` methods are mutating the original array, so you can't use them directly.

**However, you can copy the array first, and then make changes to it.** For example:

```jsx
const nextList = [...list]; // Copy first
nextList.reverse();         // Then mutate the copy
setList(nextList);
```

Here, you use the `[...list]` spread syntax to create a copy of the original array first. Now that you have a copy, you can use mutating methods like `nextList.reverse()` or `nextList.sort()`, or even assign individual items with `nextList[0] = "something"`.

However, **even if you copy an array, you can't mutate existing items *inside* of it directly.** This is because copying is shallow — the new array will contain the same items as the original one. So if you modify an object inside the copied array, you are mutating the existing state. To update nested objects inside arrays, use `map` to make copies (see below).

---

## Updating objects inside arrays

Objects are not *really* located "inside" arrays. They might appear to be "inside" in the code, but each object in an array is a separate value, to which the array "points". When updating nested state, you need to create copies from the point where you want to update, and all the way up to the top level.

To change an object nested in an array, use `map` to create a new array, and inside the callback create a **new** object for the item you want to change:

```jsx
setMyList(myList.map(artwork => {
  if (artwork.id === artworkId) {
    return { ...artwork, seen: nextSeen }; // Create a *new* object with changes
  } else {
    return artwork; // No changes
  }
}));
```

Don't do `artwork.seen = nextSeen` — that mutates the original state object.

---

## Write concise update logic with Immer

Updating nested arrays without mutation can get a little repetitive. **Immer** lets you write "mutating" code that it converts to immutable updates for you:

```jsx
import { useImmer } from 'use-immer';

const [myList, updateMyList] = useImmer(initialList);

updateMyList(draft => {
  const artwork = draft.find(a => a.id === artworkId);
  artwork.seen = nextSeen; // Immer records this and produces a new array
});
```

Because Immer's `draft` is a special Proxy object, you can freely use mutating methods like `push()` and `pop()` and assignment inside the recipe. Behind the scenes, Immer always constructs the next state from scratch according to the changes that you've made to the `draft`.

---

## Recap
- You can put arrays into state, but you can't change them.
- Instead of mutating an array, create a *new* version of it, and update the state to it.
- You can use the `[...arr, newItem]` array spread syntax to create arrays with new items.
- You can use `filter()` and `map()` to create new arrays with filtered or transformed items.
- You can use **Immer** to keep your code concise.

**Next chapter:** [Managing State](../../managing-state/managing-state/).
