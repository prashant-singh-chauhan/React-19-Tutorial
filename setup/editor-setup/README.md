# Editor Setup

> Source: https://react.dev/learn/editor-setup · React 19.2

A properly configured editor can make code clearer to read and faster to write. It can even help you catch bugs as you write them! This page walks you through recommended setup and shows a few tips for improving your editor.

## What you'll learn
- The most popular editors for React
- How to format your code automatically
- How to catch bugs with linting

---

## Your editor

**VS Code** is one of the most popular editors in use today. It has a large marketplace of extensions and integrates well with popular services like GitHub. Most of the features listed below can be added to VS Code as extensions, making it highly configurable.

Other popular editors used in the React community include:
- **WebStorm** — a JetBrains IDE designed specifically for JavaScript.
- **Sublime Text** — supports JSX and TypeScript, with syntax highlighting and autocomplete built in.
- **Vim** — a highly configurable text editor.

---

## Recommended editor features

Some editors come with these features built in, but others might require adding an extension.

### Linting

Code linters find problems in your code as you write, helping you fix them early. **ESLint** is a popular, open source linter for JavaScript.

- Install ESLint with the [recommended configuration for React](https://www.npmjs.com/package/eslint-config-react-app).
- **`eslint-plugin-react-hooks`** enforces the [Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks) — it catches mistakes like calling Hooks conditionally. It's considered essential for React projects and is included in many starter templates.

> **Make sure that you've enabled all the `eslint-plugin-react-hooks` rules for your project.** They're required and catch the most serious bugs.

### Formatting

The last thing you want to do when sharing your code with another contributor is get into a discussion about tabs vs. spaces! Fortunately, **Prettier** will clean up your code by reformatting it to conform to preset, configurable rules.

To get the most out of Prettier, you can configure your editor to **format on save**:
1. Install the Prettier extension in VS Code.
2. Open Settings (`Ctrl/Cmd + ,`), then search for "format on save" and enable it.
3. Optionally set Prettier as the default formatter.

Now Prettier reformats your files automatically every time you save.

---

## Recap
- Use a capable editor such as **VS Code**, WebStorm, Sublime Text, or Vim.
- Add **ESLint** with `eslint-plugin-react-hooks` to catch bugs and Hook-rule violations.
- Add **Prettier** and enable format-on-save for consistent formatting.

**Next:** [Using TypeScript](../using-typescript/).
