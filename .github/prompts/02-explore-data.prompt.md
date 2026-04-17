---
description: "Explore and profile the data files in the data/ folder — detect format, show schema, summarize contents, suggest dashboard ideas"
agent: "agent"
---

Explore the data in the `data/` folder. Follow the guide in [data-exploration.md](../specs/data-exploration.md).

Steps:
1. List the files in `data/` and detect their format (CSV, JSONL, Excel, Parquet, etc.).
2. Load each file into a Pandas DataFrame using inline `uv run python -c "..."` commands.
3. For each file, report:
   - Shape (rows × columns)
   - Column names and types
   - Missing values per column
   - Unique values per column
   - First 5 rows sample
4. Identify which columns are dates, categories, numeric measures, IDs, and free text.
5. Suggest 3-5 dashboard ideas based on what the data contains (charts, KPIs, filters).

Do NOT create any Python files — use only inline terminal commands for exploration.
