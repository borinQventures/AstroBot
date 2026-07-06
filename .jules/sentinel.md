## 2024-07-06 - Prevent Command Injection via execFile
**Vulnerability:** Found uses of `exec` and `execSync` concatenating dynamic strings (`sandboxName`) directly into shell commands.
**Learning:** Shell evaluation with `exec` allows command injection if arguments are manipulated.
**Prevention:** Always use `execFile` or `spawn` (and their promisified equivalents) from `node:child_process` and pass arguments in an array to avoid invoking the shell entirely.
