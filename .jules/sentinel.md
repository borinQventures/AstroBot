## 2024-05-16 - Command Injection via `exec`

**Vulnerability:** Found multiple instances where user-controlled input (`sandboxName`) was passed directly to shell commands via `child_process.exec` (or its promisified version). This allows for command injection.
**Learning:** Using `exec` evaluates the command through a shell, making it unsafe to interpolate user input into the string.
**Prevention:** Always use `execFile` or `spawn` when passing variable arguments to system binaries. They accept arguments as an array and bypass the shell evaluation entirely.
