# Data Exploration

How to load, inspect, and profile data files before building a dashboard.

## Data Location

All data files go in the `data/` folder. Any format is supported — the first step is always detecting what you're working with.

## Quick Exploration with Inline Commands

Use `python -c "..."` to explore data without creating files. This is the fastest way to understand a dataset.

### Detect Format and Load

**CSV:**
```bash
uv run python -c "import pandas as pd; df = pd.read_csv('data/FILE.csv'); print(f'Shape: {df.shape}'); print(f'Columns: {df.columns.tolist()}')"
```

**JSONL (one JSON object per line):**
```bash
uv run python -c "import pandas as pd; df = pd.read_json('data/FILE.jsonl', lines=True); print(f'Shape: {df.shape}'); print(f'Columns: {df.columns.tolist()}')"
```

**Excel:**
```bash
uv add openpyxl
uv run python -c "import pandas as pd; df = pd.read_excel('data/FILE.xlsx'); print(f'Shape: {df.shape}'); print(f'Columns: {df.columns.tolist()}')"
```

**Parquet:**
```bash
uv add pyarrow
uv run python -c "import pandas as pd; df = pd.read_parquet('data/FILE.parquet'); print(f'Shape: {df.shape}'); print(f'Columns: {df.columns.tolist()}')"
```

### Profile the Data

After loading, run these to understand the data:

```python
df.dtypes                    # Column types
df.head(10)                  # First 10 rows
df.describe()                # Stats for numeric columns
df.isna().sum()              # Missing values per column
df.nunique()                 # Unique values per column
df['column'].value_counts()  # Distribution of a categorical column
```

Combine into a single inline command.

> **Windows note:** Multiline `python -c` commands can break in PowerShell. Paste everything on one line, or let Copilot create a small temp script instead.

```bash
uv run python -c "
import pandas as pd
df = pd.read_csv('data/FILE.csv')
print('=== SHAPE ===')
print(df.shape)
print('\n=== TYPES ===')
print(df.dtypes)
print('\n=== MISSING ===')
print(df.isna().sum())
print('\n=== SAMPLE ===')
print(df.head(5).to_string())
"
```

## Common Issues

### Encoding
If you see garbled characters, try `encoding='latin-1'` or `encoding='cp1252'`:
```python
df = pd.read_csv('data/FILE.csv', encoding='latin-1')
```

### Date Parsing
Let Pandas detect dates automatically:
```python
df = pd.read_csv('data/FILE.csv', parse_dates=['date_column'])
```

Or parse manually:
```python
df['date'] = pd.to_datetime(df['date_column'], format='%d/%m/%Y')
```

### Separator
European CSVs often use `;` as separator:
```python
df = pd.read_csv('data/FILE.csv', sep=';')
```

## What Makes Good Dashboard Data

Look for these column types when profiling:
- **IDs**: Unique row identifiers
- **Dates**: Time-based columns for trend analysis
- **Categories**: Columns with a small number of distinct values (good for filters and grouping)
- **Numeric measures**: Values to aggregate (sum, average, count)
- **Text**: Free-text columns (good for AI enrichment later)
