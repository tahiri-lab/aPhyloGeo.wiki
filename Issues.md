# Poetry Shell Deprecation (v2.0.0+)

Starting from **Poetry 2.0.0**, the `poetry shell` command is no longer available by default.

This change may cause confusion for users who are following older tutorials or installation instructions that rely on this command to activate the virtual environment.

This page explains how to properly activate your environment in Poetry >= 2.0.0.

---

## Option 1: Manual Activation

To manually activate the virtual environment created by Poetry, run:

```bash
poetry env info --path
```

This will output the path to the virtual environment, e.g.:

```
/Users/yourname/Library/Caches/pypoetry/virtualenvs/aphylogeo-abc123-py3.10
```

Then, activate it manually:

```bash
source /Users/yourname/Library/Caches/pypoetry/virtualenvs/aphylogeo-abc123-py3.10/bin/activate
```
---

## Option 2: Bring back `poetry shell`

If you prefer to use `poetry shell`, you can install the missing plugin:

```bash
poetry self add poetry-plugin-shell
```

After that, the following will work again:

```bash
poetry shell
```

---

## Why This Change?

The Poetry team modularized its architecture to separate non-essential commands into plugins. The `shell` command is now part of an optional plugin for users who still prefer the convenience of an interactive shell.

---

## Troubleshooting

- If `poetry env info --path` doesn't return a valid path, make sure you've already run:

```bash
poetry install
```

- If the virtual environment doesn’t activate, check your Python version compatibility.

---

## More Information

- [Official Documentation – Activating Environments](https://python-poetry.org/docs/managing-environments/#activating-the-environment)
- [Poetry 2.0 Migration Guide](https://blog.python-poetry.org/2023/02/poetry-2.0.0-released/)

---

