# JavaScript: Simple Demo

**Path:** Pre Security
**Date completed:** 
**Time spent:** 60 min

## What this room covered
An introduction to what a basic JavaScript program looks like, exploring the three key pillars of imperative programming languages: variables, conditional statements, and loops. It walked through building and running a simple number-guessing game step by step using Node.js and VS Code, and prompting the user for input from the terminal.

## Key concepts

**Variables (`const` and `let`)**
- `const`: used for values that don't get reassigned (e.g., `const rl = readline.createInterface({ input, output })`, `const secret = Math.floor(Math.random() * (20)) + 1`, and `const text = await rl.question(...)`).
- `let`: used for values that change as the program runs (e.g., `let tries = 0;` and `let guess = 0;`).

**Prompting the user for input**
- Uses Node.js built-in modules (`import * as readline from "node:readline/promises"` and `import { stdin as input, stdout as output }`) to read user input asynchronously with `await rl.question(...)`.
- Converts the text input into a base-10 integer using `parseInt(text, 10)`.

**Conditional statements (`if` / `else if` / `else`)**
- Validate the player's guess and give hints—for example, checking whether `guess < 1 || guess > 20` (out of range) before comparing it against `secret`.

**Iterations / Loops (`while`)**
- Repeats the prompting and hint logic (`while (guess !== secret)`) until the player guesses the secret number, incrementing `tries = tries + 1;` on each attempt.

## What I did hands-on
Completed the tasks (**Task 1: Introduction**, **Task 2: Variables**, **Task 3: Prompting the User for Input**, **Task 4: Conditional Statements**, **Task 5: Iterations**, and **Task 6: Conclusion**) on the lab machine (`vscode-javascript-v02`, IP `10.128.181.40`):
- Opened the `JavaScript-Demo` workspace in VS Code.
- Explored the progressive versions of the number-guessing game (`guess_v1.js`, `guess_v2.js`, `guess_v3.js`, etc.).
- Reviewed how `readline`, `try` blocks, `Math.random()`, `parseInt(text, 10)`, `while`, and `if` / `else if` / `else` work together in `guess_v3.js`, and ran the JavaScript guessing game.

## Going further
- Even if this is your first exposure to JavaScript, being able to read and explain the program is a great start—practice is what builds the confidence to write similar programs from scratch.
- Compare the code in this room side-by-side with **Python: Simple Demo** to see how different modern programming languages are designed and written.
- Next room in the module: **Database [SQL] Basics** (exploring SQL to query relational database systems).
