Zetten uses explicit configuration by design.
There is no inference and no implicit behavior.

---

## Configuration Files

Zetten supports two configuration sources.

### Preferred: pyproject.toml

```toml
[tool.zetten.tasks.test]
cmd = "pytest"
inputs = ["src/", "tests/"]
```

### Option: zetten.toml
```toml
[tasks.test]
cmd = "pytest"
inputs = ["src/", "tests/"]
```

---

## Resolution Rules
- If pyproject.toml exists and contains [tool.zetten.*], it is used otherwise, if zetten.toml exists; it is used
- Otherwise, the project is not initialized
- Zetten explains how to fix the missing configuration.

---


