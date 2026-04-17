# Project Setup

How to set up a Python environment for this dashboarding project using `uv`.

## Install uv

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**macOS / Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

After install, **restart the terminal** and verify:
```bash
uv --version
```

If `uv` is not found, it may not be in PATH. On Windows, try opening a new PowerShell window. On macOS/Linux, run `source $HOME/.local/bin/env`.

## Initialize the Project

```bash
uv init --bare
uv python install 3.12
```

This creates `pyproject.toml` and `.python-version` without overwriting existing files.

## Add Base Dependencies

```bash
uv add streamlit pandas plotly
```

This creates the virtual environment (`.venv/`) automatically and installs packages.

## Verify the Setup

```bash
uv run streamlit hello
```

This should open a Streamlit demo page in the browser. If it works, the environment is ready.

## Key Files After Setup

| File | Purpose |
|------|---------|
| `pyproject.toml` | Project metadata and dependencies |
| `.python-version` | Python version pin (e.g., `3.12`) |
| `.venv/` | Virtual environment (auto-created by uv, never commit) |
| `uv.lock` | Dependency lock file (commit this) |

## Common Commands

```bash
uv add <package>              # Add a dependency
uv remove <package>           # Remove a dependency
uv run python script.py       # Run a script in the venv
uv run streamlit run app.py   # Run the Streamlit dashboard
uv run python -c "..."        # Quick inline Python command
uv sync                       # Reinstall deps from lock file
```

## Generate .gitignore

After setup, create a `.gitignore` with at minimum:

```
__pycache__/
*.py[oc]
.venv/
.env
```
