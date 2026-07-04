# Describing the UI

> Source: https://react.dev/learn/describing-the-ui · React 19.2

React is a JavaScript library for rendering user interfaces (UI). UI is built from small units like buttons, text, and images. React lets you combine them into reusable, nestable **components**. From websites to phone apps, everything on the screen can be broken down into components. In this chapter, you'll learn to create, customize, and conditionally display React components.

## Topics in this chapter

| # | Topic | Summary |
|---|-------|---------|
| 1 | [Your First Component](../your-first-component/) | Create and export components |
| 2 | [Importing and Exporting Components](../importing-and-exporting-components/) | Split components across files |
| 3 | [Writing Markup with JSX](../writing-markup-with-jsx/) | The syntax for markup in JS |
| 4 | [JavaScript in JSX with Curly Braces](../javascript-in-jsx-with-curly-braces/) | Embed JS values in JSX |
| 5 | [Passing Props to a Component](../passing-props-to-a-component/) | Configure components with data |
| 6 | [Conditional Rendering](../conditional-rendering/) | Show different UI by condition |
| 7 | [Rendering Lists](../rendering-lists/) | Render arrays of data |
| 8 | [Keeping Components Pure](../keeping-components-pure/) | Write predictable components |
| 9 | [Your UI as a Tree](../your-ui-as-a-tree/) | Understand component relationships |

---

## Key ideas at a glance

- **Components** are the building blocks. A React component is a JavaScript function that returns markup.
- **JSX** lets you write HTML-like markup inside JavaScript files. Curly braces `{}` "escape" into JavaScript.
- **Props** are the information you pass from a parent component to a child, like function arguments.
- **Conditional rendering** uses ordinary JavaScript (`if`, `? :`, `&&`) — there's no special template syntax.
- **Lists** are rendered by mapping arrays to JSX and giving each item a stable `key`.
- **Purity** — components must be pure functions of their props and state; don't mutate inputs or side-effect during render.
- **Trees** — React models your app as a render tree and a module dependency tree.

---

## Recap
This chapter teaches you how to *describe* what the UI should look like. You'll build components, compose them, feed them data with props, and render conditions and lists — all while keeping your components pure. Interactivity (making the UI respond to input) comes in the next chapter.

**Next:** [Your First Component](../your-first-component/).
