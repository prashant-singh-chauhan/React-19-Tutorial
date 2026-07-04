# Thinking in React

> Source: https://react.dev/learn/thinking-in-react · React 19.2

React can change how you think about the designs you look at and the apps you build. When you build a user interface with React, you first break it apart into pieces called **components**. Then, you describe the different visual states for each of your components. Finally, you connect your components together so that data flows through them.

This guide walks through the thought process of building a searchable product data table.

---

## Start with the mockup

Imagine you already have a JSON API and a mockup from a designer. The JSON returns data like:

```json
[
  { "category": "Fruits", "price": "$1", "stocked": true, "name": "Apple" },
  { "category": "Fruits", "price": "$1", "stocked": true, "name": "Dragonfruit" },
  { "category": "Vegetables", "price": "$2", "stocked": true, "name": "Spinach" }
]
```

---

## Step 1: Break the UI into a component hierarchy

Draw boxes around every component and subcomponent in the mockup and name them. Use one of these techniques to decide what should be its own component:

- **Programming** — a function/object could reasonably be split out (the single responsibility principle).
- **CSS** — think about what you would make class selectors for.
- **Design** — how you'd organize the design's layers.

For the product table, the hierarchy is:

```
FilterableProductTable
├─ SearchBar
└─ ProductTable
   ├─ ProductCategoryRow
   └─ ProductRow
```

---

## Step 2: Build a static version in React

Build a version that renders the UI from your data model but has **no interactivity yet**. It's easiest to build the static version first and add interactivity later.

- Build components that reuse other components and pass data using **props**.
- **Don't use state at all** for the static version. State is reserved for interactivity — data that changes over time.
- You can build **top-down** (start with higher components) or **bottom-up** (start with the smallest). For simple apps, top-down is usually easier.

Data flows **one way**, down the tree, from parent to child props.

---

## Step 3: Find the minimal but complete representation of UI state

To make the UI interactive, you need to let users change your underlying data model using **state**. Find the *minimal* set of state your app needs, following the **DRY** principle (Don't Repeat Yourself).

The example app's pieces of data are:
1. The original list of products
2. The search text the user has entered
3. The value of the checkbox
4. The filtered list of products

Ask three questions about each piece of data to decide if it's state:
- **Does it remain unchanged over time?** If so, it isn't state.
- **Is it passed in from a parent via props?** If so, it isn't state.
- **Can you compute it based on existing state or props?** If so, it *definitely* isn't state.

Applying this:
- The products list is **passed in as props**, so not state.
- The search text and checkbox value **change and can't be computed** → **state**.
- The filtered list **can be computed** from the products, search text, and checkbox → **not state**.

So the state is just: **the search text** and **the checkbox value**.

---

## Step 4: Identify where your state should live

After identifying your app's minimal state data, identify which component is responsible for changing this state, or *owns* the state. For each piece of state:

1. Identify every component that renders something based on that state.
2. Find their closest common parent component.
3. Decide where the state should live:
   - Often you can put the state directly into their common parent.
   - You can also put the state into some component *above* their common parent.
   - If you can't find a component where it makes sense to own the state, create a new component solely for holding the state and add it somewhere in the hierarchy above the common parent.

In the example, the two state variables (`filterText` and `inStockOnly`) both live in `FilterableProductTable`, the common parent, and are passed down as props.

```jsx
function FilterableProductTable({ products }) {
  const [filterText, setFilterText] = useState('');
  const [inStockOnly, setInStockOnly] = useState(false);
  // ...pass filterText and inStockOnly down as props
}
```

---

## Step 5: Add inverse data flow

Currently, the app renders correctly with props and state flowing *down* the hierarchy. But to let the user change the state according to their input, you need to support data flowing the other way: the form components deep in the hierarchy need to update the state in `FilterableProductTable`.

React makes this data flow explicit — you pass **setter functions down as props** so children can update the parent's state:

```jsx
function SearchBar({ filterText, inStockOnly, onFilterTextChange, onInStockOnlyChange }) {
  return (
    <form>
      <input
        type="text"
        value={filterText}
        placeholder="Search..."
        onChange={(e) => onFilterTextChange(e.target.value)}
      />
      <label>
        <input
          type="checkbox"
          checked={inStockOnly}
          onChange={(e) => onInStockOnlyChange(e.target.checked)}
        />
        {' '}Only show products in stock
      </label>
    </form>
  );
}
```

Because the inputs use `value`/`checked` bound to state, they are **controlled components**.

---

## The five steps at a glance
1. **Break the UI into a component hierarchy.**
2. **Build a static version** (props only, no state).
3. **Find the minimal, complete state** (apply the three questions).
4. **Decide where each piece of state lives** (closest common parent).
5. **Add inverse data flow** (pass setters down as props).

---

## Recap
Thinking in React means designing top-down from a mockup, keeping data flowing one way (down via props), minimizing state, and wiring changes back up with callback props. This mental model scales from tiny widgets to large applications.

**Next:** move on to [Describing the UI](../../describing-the-ui/describing-the-ui/).
