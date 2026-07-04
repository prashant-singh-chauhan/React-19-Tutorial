# Choosing the State Structure

> Source: https://react.dev/learn/choosing-the-state-structure · React 19.2

Structuring state well can make the difference between a component that is pleasant to modify and debug, and one that is a constant source of bugs. Here are some tips you should consider when structuring state.

## What you'll learn
- When to use a single vs. multiple state variables
- What to avoid when organizing state
- How to fix common issues with the state structure

---

## Principles for structuring state

When you write a component that holds some state, you'll have to make choices about how many state variables to use and what the shape of their data should be. While it's possible to write correct programs even with a suboptimal state structure, there are a few principles that can guide you to make better choices:

1. **Group related state.** If you always update two or more state variables at the same time, consider merging them into a single state variable.
2. **Avoid contradictions in state.** When the state is structured in a way that several pieces of state may contradict and "disagree" with each other, you leave room for mistakes. Try to avoid this.
3. **Avoid redundant state.** If you can calculate some information from the component's props or its existing state variables during rendering, you should not put that information into that component's state.
4. **Avoid duplication in state.** When the same data is duplicated between multiple state variables, or within nested objects, it is difficult to keep them in sync. Reduce duplication when you can.
5. **Avoid deeply nested state.** Deeply hierarchical state is not very convenient to update. When possible, prefer to structure state in a flat way.

The goal behind these principles is to *make state easy to update without introducing mistakes*. Removing redundant and duplicate data from state helps ensure that all its pieces stay in sync.

---

## 1. Group related state

You might sometimes be unsure between using a single or multiple state variables:

```jsx
const [x, setX] = useState(0);
const [y, setY] = useState(0);
// or
const [position, setPosition] = useState({ x: 0, y: 0 });
```

Technically, you can use either of these approaches. But **if some two state variables always change together, it might be a good idea to unify them into a single state variable.** Then you won't forget to always keep them in sync, like in this example where moving the cursor updates both coordinates of the red dot.

Another case where you'll group data into an object or an array is when you don't know how many pieces of state you'll need. For example, it's helpful when you have a form where the user can add custom fields.

> **Pitfall:** If your state variable is an object, remember that you can't update only one field in it without explicitly copying the other fields. For example, you can't do `setPosition({ x: 100 })` because it would not have the `y` property at all! Instead, if you wanted to set `x` alone, you would either do `setPosition({ ...position, x: 100 })`, or split them into two state variables and do `setX(100)`.

---

## 2. Avoid contradictions in state

Here is a hotel feedback form with `isSending` and `isSent` state variables:

```jsx
const [isSending, setIsSending] = useState(false);
const [isSent, setIsSent] = useState(false);
```

While this code works, it leaves the door open for "impossible" states. For example, if you forget to call `setIsSent` and `setIsSending` together, you may end up in a situation where both `isSending` and `isSent` are `true` at the same time. The more complex your component is, the harder it is to understand what happened.

**Since `isSending` and `isSent` should never be `true` at the same time, it is better to replace them with one `status` state variable that may take one of *three* valid states:** `'typing'` (initial), `'sending'`, and `'sent'`:

```jsx
const [status, setStatus] = useState('typing');

// You can still read booleans by deriving them:
const isSending = status === 'sending';
const isSent = status === 'sent';
```

You can still declare some constants for readability, but they're not state variables, so you don't need to worry about them getting out of sync with each other.

---

## 3. Avoid redundant state

If you can calculate some information from the component's props or its existing state variables during rendering, you **should not** put that information into that component's state.

```jsx
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const [fullName, setFullName] = useState(''); // 🔴 Redundant!
```

Instead, calculate `fullName` during rendering:

```jsx
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const fullName = firstName + ' ' + lastName; // ✅ Calculated during render
```

As a result, the change handlers don't need to do anything special to update it. When you call `setFirstName` or `setLastName`, you trigger a re-render, and then the next `fullName` will be calculated from the fresh data.

> **Don't mirror props in state.** A common example of redundant state is code like: `const [color, setColor] = useState(messageColor);`. Here, a `color` state variable is initialized to the `messageColor` prop. The problem is that **if the parent component passes a different value of `messageColor` later, the `color` state variable would not be updated!** The state is only initialized during the first render. This is why "mirroring" props into state can lead to confusion. Instead, use the `messageColor` prop directly in your code. If you want to give it a shorter name, use a constant: `const color = messageColor;`. This way it won't get out of sync with the prop passed from the parent component. "Mirroring" props into state only makes sense when you *want* to ignore all updates for a specific prop. By convention, start the prop name with `initial` or `default` to clarify that its new values are ignored.

---

## 4. Avoid duplication in state

This menu list component lets you choose a single travel snack out of several. It keeps the selected item as an object in the `selectedItem` state variable. However, this is not good because **the contents of the `selectedItem` is the same object as one of the items inside the `items` list.** This means that the information about the item itself is duplicated in two places.

Why is this a problem? If you edit the selected item, the menu updates but the label at the bottom keeps showing the old value because it references the duplicated object in `selectedItem`.

Instead of a `selectedItem` object (which creates a duplication with objects inside `items`), you hold the `selectedId` in state, and *then* get the `selectedItem` by searching the `items` array for an item with that ID:

```jsx
const [items, setItems] = useState(initialItems);
const [selectedId, setSelectedId] = useState(0);

const selectedItem = items.find(item => item.id === selectedId);
```

The state used to be duplicated like this: `items = [...]` and `selectedItem = {...}`. But after the change it's: `items = [...]` and `selectedId = 0`. The duplication is gone, and you only keep the essential state!

---

## 5. Avoid deeply nested state

Imagine a travel plan consisting of planets, continents, and countries. You might be tempted to structure its state using nested objects and arrays. Updating deeply nested state involves making copies of objects all the way up from the part that changed. Deleting a deeply nested place would involve copying its entire parent chain — such code can be very verbose.

**If the state is too nested to update easily, consider making it "flat".** Here is one way you can restructure this data. Instead of a tree-like structure where each `place` has an array of its child places, you can have each place hold an array of its child place *IDs*. Then store a mapping from each place ID to the corresponding place:

```jsx
const initialTravelPlan = {
  0: { id: 0, title: '(Root)', childIds: [1, 43] },
  1: { id: 1, title: 'Earth', childIds: [2, 10] },
  2: { id: 2, title: 'Africa', childIds: [3, 4] },
  3: { id: 3, title: 'Botswana', childIds: [] },
  // ...
};
```

This data structure is "flat" (also known as "normalized"). Now that the state is "flat" (also known as "normalized"), updating nested items becomes easier. In order to remove a place now, you only need to update two levels of state.

> **Improving memory usage:** Ideally, you would also remove the deleted items (and their children) from the "table" object to improve memory usage. This version does that. You can also [use Immer](../../adding-interactivity/updating-objects-in-state/) to make the update logic more concise.

Sometimes, you can also reduce state nesting by moving some of the nested state into the child components. This works well for ephemeral UI state that doesn't need to be stored, like whether an item is hovered.

---

## Recap
- If two state variables always update together, consider merging them into one.
- Choose your state variables carefully to avoid creating "impossible" states.
- Structure your state in a way that reduces the chances that you'll make a mistake updating it.
- Avoid redundant and duplicate state so that you don't need to keep it in sync.
- Don't put props *into* state unless you specifically want to prevent updates.
- For UI patterns like selection, keep an ID or index in state instead of the object itself.
- If updating deeply nested state is complicated, try flattening it.

**Next:** [Sharing State Between Components](../sharing-state-between-components/).
