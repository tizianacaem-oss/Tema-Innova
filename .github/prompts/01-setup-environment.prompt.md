---
description: "Set up the Python development environment with uv, install dependencies, and verify everything works"
agent: "agent"
---

Set up the Python environment for this dashboarding project. Follow the guide in [project-setup.md](../specs/project-setup.md).

Steps:
1. Check if `uv` is installed (`uv --version`). If not, provide the install command for the user's OS and wait for them to run it.
2. Run `uv init --bare` to create the project structure.
3. Run `uv python install 3.12` to ensure Python 3.12 is available.
4. Run `uv add streamlit pandas plotly` to install base dependencies.
5. Create a `.gitignore` file with Python defaults (`__pycache__/`, `*.py[oc]`, `.venv/`, `.env`).
6. Verify the setup works by running `uv run streamlit hello`.

Report what was done and confirm the environment is ready.
