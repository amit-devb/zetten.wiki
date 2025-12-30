Zetten provides a small set of explicit commands.

### Execute one or more tasks.

```bash
zetten run test
zetten run lint test
```
- Respects task dependencies
- Uses caching
- Runs tasks in parallel when possible
- Stops on first failure
---

### zetten watch
Re-run tasks when inputs change.
```bash
zetten watch test
```

- Runs tasks immediately once
- Re-runs on input changes
- Uses the same DAG and cache
- Runs until interrupted

---

### zetten graph
Inspect the task dependency graph
```bash
zetten graph
```

- Loads configuration
- Builds the task DAG
- Detects dependency cycles
- Performs no execution
- Does not access cache


---

### zetten doctor
Diagnose configuration and environment issues.
```bash
zetten doctor
```
- Performs diagnostics only
- Does not execute tasks
- Has no side effects
- Explains detected problems

---

### CI Usage
Zetten behaves the same locally and in CI.
The code behaviour - 
- `0` — all tasks succeeded
- `1` — task failure
- `2` — user error
- `3` — internal error

- Deterministic
- Minimal
- Human-readable
- CI-safe

---

