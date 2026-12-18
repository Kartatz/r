# General Guidelines

- When interacting with GitHub, prefer using the GitHub CLI (`gh`). It is always available and already authenticated.
- When searching for patterns in text files, prefer `ripgrep` (`rg`) over GNU `grep`.
- When working with `pkill` or `pgrep`, always include the `--ignore-ancestors` flag.
- When configuring CMake projects, always use the Ninja generator (`-G Ninja`).
- If a required tool or library is not installed, install it using the system package manager rather than looking for alternative workarounds.
- When writing code, **do not add comments**.
- When asked about project implementation details, inspect the source code instead of relying on memory.
- When committing changes, keep commit titles short and concise. Do not include subtitles or commit body text.
- Never modify the default Git author or committer name/email configuration.

## C code syntax and style

- Follow strict ISO C, with atomics and `long long` as explicit exceptions.
- Never use naked blocks (`{ ... }`) solely to introduce a new scope.
- Never mix declarations and statements. Declare all local variables at the beginning of each function.
- Avoid deeply nested `if` statements. Prefer early returns and `continue` where applicable.
- Avoid nesting `if` statements inside loops. Use early `continue` statements to skip iterations that don't meet the required conditions:

Prefer:

```
for (...) {
    if (!cond) {
        continue;
    }

    /* Code logic */
}
```

Over:

```
for (...) {
    if (cond) {
        /* Code logic */
    }
}
```

- Prefer `goto` for short-circuiting on errors and resource cleanup. Avoid repeating `free()` calls across multiple error-handling branches. Instead, centralize cleanup at the end of the function using a `goto` label, preferably named `end`.