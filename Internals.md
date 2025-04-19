# 🧬 Internals of Mini Forth Console

This document explains how the Mini Forth Console works under the hood — its architecture, interpreter design, and core components.

---

## 🧠 Architecture Overview

The console is entirely client-side and written in vanilla **HTML, CSS, and JavaScript**.

- **HTML**: Provides the structure (a `<textarea>` for input/output)
- **CSS**: Dark-theme terminal aesthetic, responsive
- **JavaScript**: Implements the full Forth-like interpreter

No frameworks or external dependencies are used (except for the Fira Code font).

---

## 📦 Core Components

### 1. **Stack**
A single JavaScript array called `stack` simulates the Forth data stack.

```js
let stack = [];
```

All operations manipulate this array.

---

### 2. **Words Dictionary**
There are two dictionaries:

- `words`: built-in words (native JavaScript functions)
- `userWords`: user-defined words (stored as token arrays)

```js
const words = { '+': () => { ... }, 'dup': () => { ... } }
const userWords = { 'square': ['dup', '*'] }
```

Words are case-insensitive, except for quoted strings.

---

### 3. **Variables & Arrays**
Variables are stored in a dictionary:

```js
const variables = {
  x: 42,
  myarr: [1, 2, 3]
}
```

Array access uses `@` / `!` with index:
```forth
0 myarr @ .
123 1 myarr !
```

---

### 4. **Interpreter Loop**
The function `interpretLine(line)` parses the input and executes it token by token.

- Tokens are split using a regex that preserves quoted strings
- Each token is:
  - a number → pushed on the stack
  - a string literal → pushed as-is
  - a built-in word → executed
  - a user word → expanded and re-interpreted
  - unknown → pushed as-is (assumed variable name or JS string)

---

### 5. **Word Definition**
Words are defined using `:` and `;`. Tokens between them are collected:

```forth
: square dup * ;
```

This is stored as:
```js
userWords['square'] = ['dup', '*']
```

---

### 6. **Control Flow**
- `if ... else ... then` is interpreted inline, collecting branches
- `do ... loop` and `for ... next` are implemented with actual JavaScript loops
- `leave` throws an exception to exit loops early

Nested control flow is handled by re-invoking `interpretLine` with the selected branch tokens.

---

### 7. **Persistence**
Words and variables are saved as JSON in:
- `localStorage` (auto-loaded on page refresh)
- downloadable file (`save`)
- restorable via file upload (`load`)

---

### 8. **Special Features**
- `.*` — loop: executes the following tokens until the stack is empty
- `$` — capture output instead of printing it (useful for pushing back to stack)
- `js` — executes raw JavaScript in browser context via `eval()`

---

### 9. **Input System**
- A `<textarea>` is both the display and input
- Input is processed on `keydown` (Enter/ArrowUp/ArrowDown)
- Command history is managed manually in a `commandHistory[]` array

---

## 📤 Execution Flow Example

```forth
3 4 + .
```

1. `3` → number → pushed → `[3]`
2. `4` → number → pushed → `[3, 4]`
3. `+` → word → popped 4,3 → pushed 7 → `[7]`
4. `.` → word → popped 7 → printed `→ 7 OK`

---

## 🔐 Security Notes

The `js` command uses `eval()` and runs in the page context. It has full access to the DOM and JS environment. Use it carefully.

---

## 📚 Extending the Interpreter
You can add new words by extending the `words` dictionary:
```js
words['square'] = () => {
  const x = stack.pop();
  stack.push(x * x);
};
```

Or add user words with:
```forth
: square dup * ;
```

---

## 🧪 Testing Tips
- Use `.$` and `.v` to inspect state
- Use `clr` to clear the screen
- Use `reset` before testing new definitions

---

## ✅ Summary
- Fully client-side, no build step
- Self-contained interpreter
- Persistent and extensible
- Ideal for experimentation and education

---

Feel free to modify the source and customize commands or UI to suit your needs!

