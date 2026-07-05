## 2025-02-14 - Fix Command Injection Vulnerabilities using Shell built-in
**Vulnerability:** Shell Command Injection via interpolation of string variables in `exec` and `execSync` methods.
**Learning:** `node:child_process` string evaluation is dangerous when inputs are not verified. However, when switching to `execFile` and `execFileSync`, remember that shell built-ins such as `command -v` fail with `ENOENT`. It is important to adjust check parameters, such as checking binary existence by executing the tool (e.g. `ollama -v`) instead of using shell built-ins.
**Prevention:** Always use `execFile` or `spawn` passing arguments as an array, and avoid relying on shell wrappers and shell built-in checks, preferring node environment alternatives.
