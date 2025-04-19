<html><head></head><body><h1>📘 Command Reference</h1>
<p>This page lists all commands supported by <strong>Mini Forth Console</strong>, along with descriptions and examples.</p>
<hr>
<h2>📌 Stack Manipulation</h2>

Command | Description | Example
-- | -- | --
dup | Duplicate the top of the stack | 5 dup . . → 5 5
drop | Remove the top element | 10 drop .$ → [empty stack]
swap | Swap the top two elements | 1 2 swap . . → 1 2
over | Copy the second element to the top | 1 2 over . . . → 1 2 1
clearstack | Clears the entire stack | 1 2 3 clearstack .$ → [empty stack]
.$ | Displays the current stack | 1 2 "hi" .$ → [2: "hi"] [1: 2] [0: 1]


<hr>
<p>If you find a missing feature or bug, feel free to open an issue or contribute to the project!</p>
<p>Happy Forth-ing 🚀</p></body></html>