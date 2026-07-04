# Tutorial: Tic-Tac-Toe

> Source: https://react.dev/learn/tutorial-tic-tac-toe · React 19.2

You will build a small tic-tac-toe game during this tutorial. It doesn't assume any existing React knowledge. The techniques you'll learn are fundamental to building any React app.

## What you'll build
- An interactive tic-tac-toe board
- Highlight when a player wins
- A move history that lets you "time travel" to previous moves

---

## Setup

You can follow along in an online sandbox (CodeSandbox), or set it up locally. The starter project contains three files:

- `App.js` — the React component code
- `styles.css` — the CSS
- `index.js` — the entry point that bridges `App.js` and the browser

---

## Building the board

Start with a single square, then render nine squares in a 3×3 grid using a `Board` component.

```jsx
function Square({ value }) {
  return <button className="square">{value}</button>;
}

export default function Board() {
  return (
    <>
      <div className="board-row">
        <Square value="1" />
        <Square value="2" />
        <Square value="3" />
      </div>
      {/* ...two more rows... */}
    </>
  );
}
```

Passing `value` as a **prop** lets the parent `Board` tell each `Square` what to display.

---

## Making it interactive

Add state so each square remembers whether it holds `X`, `O`, or nothing. Instead of storing state in every `Square`, **lift state up** into `Board` so it knows the full game.

```jsx
import { useState } from 'react';

export default function Board() {
  const [squares, setSquares] = useState(Array(9).fill(null));

  function handleClick(i) {
    const nextSquares = squares.slice(); // immutable copy
    nextSquares[i] = 'X';
    setSquares(nextSquares);
  }

  return (
    <>
      {/* render 9 squares, each with onSquareClick={() => handleClick(i)} */}
    </>
  );
}
```

### Why immutability matters
- It enables **time travel** — keeping previous versions of the board intact.
- It lets React efficiently decide when to **re-render** by comparing references.

---

## Taking turns

Track whose turn it is with a boolean, flipping it after every move:

```jsx
const [xIsNext, setXIsNext] = useState(true);

function handleClick(i) {
  if (squares[i] || calculateWinner(squares)) return; // ignore filled/won
  const nextSquares = squares.slice();
  nextSquares[i] = xIsNext ? 'X' : 'O';
  setSquares(nextSquares);
  setXIsNext(!xIsNext);
}
```

---

## Declaring a winner

A helper function checks all eight winning lines:

```jsx
function calculateWinner(squares) {
  const lines = [
    [0,1,2],[3,4,5],[6,7,8],
    [0,3,6],[1,4,7],[2,5,8],
    [0,4,8],[2,4,6],
  ];
  for (const [a, b, c] of lines) {
    if (squares[a] && squares[a] === squares[b] && squares[a] === squares[c]) {
      return squares[a];
    }
  }
  return null;
}
```

Show a status line: `"Winner: X"` or `"Next player: O"`.

---

## Adding time travel

Store the **history** of all board states in a parent `Game` component instead of just the current board.

```jsx
export default function Game() {
  const [history, setHistory] = useState([Array(9).fill(null)]);
  const [currentMove, setCurrentMove] = useState(0);
  const xIsNext = currentMove % 2 === 0;
  const currentSquares = history[currentMove];

  function handlePlay(nextSquares) {
    const nextHistory = [...history.slice(0, currentMove + 1), nextSquares];
    setHistory(nextHistory);
    setCurrentMove(nextHistory.length - 1);
  }

  function jumpTo(nextMove) {
    setCurrentMove(nextMove);
  }

  const moves = history.map((squares, move) => {
    const description = move > 0 ? `Go to move #${move}` : 'Go to game start';
    return (
      <li key={move}>
        <button onClick={() => jumpTo(move)}>{description}</button>
      </li>
    );
  });

  return (
    <div className="game">
      <div className="game-board">
        <Board xIsNext={xIsNext} squares={currentSquares} onPlay={handlePlay} />
      </div>
      <div className="game-info">
        <ol>{moves}</ol>
      </div>
    </div>
  );
}
```

Each move list item needs a **`key`** (here the move index is acceptable because moves are never reordered or deleted).

---

## Key lessons from this tutorial
1. **Components + props** — build UI from reusable functions that receive data.
2. **Lifting state up** — store shared state in the closest common parent.
3. **Immutability** — never mutate state directly; create copies.
4. **Event handlers** — pass functions to respond to clicks.
5. **Keys** — identify list items so React can track them.
6. **State drives UI** — the same state can be "replayed" to travel through time.

---

## Recap
This tutorial ties together every fundamental of React: components, JSX, props, state, immutability, event handling, and lists with keys. If you understand tic-tac-toe, you understand the core of React.

**Next:** [Thinking in React](../thinking-in-react/).
