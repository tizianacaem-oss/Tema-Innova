# Dashboard Building

How to build interactive dashboards with Streamlit and Plotly.

## App Structure

### Single-page app (start here)

Create `app.py` at the project root:
```python
import streamlit as st
import pandas as pd
import plotly.express as px

st.set_page_config(page_title="Dashboard", layout="wide")
st.title("My Dashboard")

# Load data
@st.cache_data
def load_data():
    return pd.read_csv("data/FILE.csv")

df = load_data()

# ... charts and filters go here
```

Run with: `uv run streamlit run app.py`

### Multi-page app (when it grows)

```
app.py              # Main entry (shared layout, sidebar)
pages/
  1_Overview.py     # First tab
  2_Details.py      # Second tab
```

Streamlit auto-discovers files in `pages/` and creates navigation.

## Layout Patterns

### Columns (side-by-side)
```python
col1, col2, col3 = st.columns(3)
with col1:
    st.metric("Total", len(df))
with col2:
    st.metric("Average", f"{df['value'].mean():.1f}")
with col3:
    st.metric("Max", df['value'].max())
```

### Tabs
```python
tab1, tab2 = st.tabs(["Overview", "Details"])
with tab1:
    st.plotly_chart(fig1, use_container_width=True)
with tab2:
    st.dataframe(df)
```

### Sidebar (filters)
```python
with st.sidebar:
    selected = st.multiselect("Category", df["category"].unique())
    if selected:
        df = df[df["category"].isin(selected)]
```

## Chart Recipes (Plotly Express)

### Bar chart
```python
fig = px.bar(df, x="category", y="value", title="Values by Category")
st.plotly_chart(fig, use_container_width=True)
```

### Line chart (trend)
```python
fig = px.line(df, x="date", y="value", title="Trend Over Time")
st.plotly_chart(fig, use_container_width=True)
```

### Scatter plot
```python
fig = px.scatter(df, x="x_col", y="y_col", color="category", title="Scatter")
st.plotly_chart(fig, use_container_width=True)
```

### Pie / donut
```python
fig = px.pie(df, names="category", values="count", title="Distribution", hole=0.4)
st.plotly_chart(fig, use_container_width=True)
```

### Heatmap
```python
import plotly.graph_objects as go
fig = go.Figure(data=go.Heatmap(z=matrix, x=cols, y=rows))
st.plotly_chart(fig, use_container_width=True)
```

### Horizontal bar (ranked list)
```python
fig = px.bar(df_top, x="count", y="label", orientation="h", title="Top Items")
st.plotly_chart(fig, use_container_width=True)
```

## Filtering Widgets

| Widget | Use case |
|--------|----------|
| `st.selectbox` | Single selection (dropdown) |
| `st.multiselect` | Multiple selection |
| `st.slider` | Numeric range |
| `st.date_input` | Date range picker |
| `st.text_input` | Free-text search |
| `st.checkbox` | Toggle a filter on/off |

## Data Tables

```python
st.dataframe(df, use_container_width=True)           # Interactive table
st.dataframe(df, hide_index=True, column_config={...}) # Customized display
```

## Caching

Always cache data loading to avoid reloading on every interaction:
```python
@st.cache_data(ttl=300)  # refreshes every 5 minutes if the data file changes
def load_data():
    return pd.read_csv("data/FILE.csv")
```

## Running the Dashboard

```bash
uv run streamlit run app.py
```

Default: opens at `http://localhost:8501`. Use `--server.port 8502` to change port.
