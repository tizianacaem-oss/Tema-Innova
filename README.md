# Data Dashboard Template

Build interactive data dashboards from any dataset using VS Code and GitHub Copilot. No Python experience required.

## Prerequisites

- [VS Code](https://code.visualstudio.com/)
- [GitHub Copilot](https://github.com/features/copilot) subscription (with Copilot Chat)
- That's it. Python and all tools are installed through Copilot.

### Quick Install (one-liner)

**Windows (PowerShell as Admin):**
```powershell
winget install Microsoft.VisualStudioCode; winget install Git.Git; winget install GitHub.cli; winget install astral-sh.uv
```

**macOS (Homebrew):**
```bash
brew install --cask visual-studio-code && brew install git gh uv
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update && sudo apt install -y git && sudo snap install code --classic && (curl -fsSL https://cli.github.com/packages/githubcli-archive-keyring.gpg | sudo dd of=/usr/share/keyrings/githubcli-archive-keyring.gpg && echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/githubcli-archive-keyring.gpg] https://cli.github.com/packages stable main" | sudo tee /etc/apt/sources.list.d/github-cli.list > /dev/null && sudo apt update && sudo apt install -y gh) && curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Quickstart

1. **Clone this repo** and open it in VS Code.
2. **Install recommended extensions** when VS Code prompts you (Python + Copilot).
3. **Put your data files** (CSV, JSONL, Excel, Parquet — anything) in the `data/` folder.
4. **Open Copilot Chat** (Ctrl+Shift+I) and type `/` to see available prompts:

| Prompt | What it does |
|--------|--------------|
| `/01-setup-environment` | Installs Python, uv, and base dependencies |
| `/02-explore-data` | Profiles your data files and suggests dashboard ideas |
| `/03-build-dashboard` | Creates a Streamlit dashboard with charts and filters |
| `/04-add-ai-features` | *(Optional)* Adds AI enrichment using Google Gemini |

5. **Run the prompts in order.** Start with setup, then explore, then build.

## Example Prompts

After running the setup prompts, you can ask Copilot anything in natural language:

- *"Add a bar chart showing sales by region"*
- *"Add a date filter in the sidebar"*
- *"Create a new page for detailed product analysis"*
- *"The chart colors are ugly, make them better"*
- *"Add a KPI card showing the total revenue and month-over-month change"*
- *"Export the filtered data as a CSV download button"*

## Project Structure

```
├── README.md               ← You are here
├── .gitignore              ← Excludes .venv, .env, cache files
├── .env.template           ← API key template (only for AI features)
├── data/                   ← Put your data files here
├── .vscode/
│   └── extensions.json     ← Auto-recommends VS Code extensions
└── .github/
    ├── copilot-instructions.md  ← Tells Copilot how to help you
    ├── specs/                   ← Technical guides Copilot references
    │   ├── project-setup.md
    │   ├── data-exploration.md
    │   ├── dashboard-building.md
    │   └── ai-enrichment.md
    └── prompts/                 ← Reusable prompts (appear with /)
        ├── 01-setup-environment.prompt.md
        ├── 02-explore-data.prompt.md
        ├── 03-build-dashboard.prompt.md
        └── 04-add-ai-features.prompt.md
```

## Data Privacy

- **Your data stays local** unless you opt into AI features.
- If you use AI enrichment (step 4), text data is sent to Google Gemini's API. Review what gets sent before processing.
- Never commit `.env` files or API keys to git.
- The `.gitignore` (created during setup) excludes `.env` and `.venv/` automatically.
