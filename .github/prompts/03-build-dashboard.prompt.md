---
description: "Build a Streamlit dashboard with charts, KPIs, and filters based on the data that was explored"
agent: "agent"
---

Build a Streamlit dashboard from the data in `data/`. Follow the guide in [dashboard-building.md](../specs/dashboard-building.md).

Steps:
1. Create `app.py` at the project root with `st.set_page_config(layout="wide")`.
2. Load the data with `@st.cache_data`.
3. Add KPI cards at the top using `st.columns` and `st.metric` for the most important summary numbers.
4. Add 3-5 interactive charts using Plotly Express (bar, line, scatter, pie — whatever fits the data).
5. Add sidebar filters using `st.selectbox`, `st.multiselect`, or `st.slider` based on the categorical and numeric columns.
6. Add a data table at the bottom with `st.dataframe`.
7. Test the dashboard with `uv run streamlit run app.py`.

Use the data exploration results from the previous step to decide which columns to visualize and how.
