# Part 4: Web Analytics

The analytics module is implemented in `myapp/analytics/analytics_data.py` (`AnalyticsData`), integrated into the Flask routes in `web_app.py`, and displayed on `templates/dashboard.html`. It tracks user sessions, HTTP requests, search queries, missions, document clicks, and dwell time in memory using a star schema design.

## Setup
1. `pip install -r requirements.txt` (requires `altair`, `pandas`, `httpagentparser`, and `Flask`).
2. Make sure `SECRET_KEY` and `SESSION_COOKIE_NAME` are configured in `.env` so Flask can persist user session cookies across requests.
3. No external database is needed; all analytics tables are stored in memory inside `AnalyticsData` while the server is running.

## Run
From the repository root:

| Route / Command | What it does |
|---|---|
| `python web_app.py` | Starts the web app on port 8088 with automatic request, session, query, and click tracking |
| `http://127.0.0.1:8088/dashboard` | Displays the 9 KPI metrics, 5 Altair charts, recent searches/missions table, and user sessions table |
| `http://127.0.0.1:8088/stats` | Displays the ranked table of most clicked products |
| `/plot_number_of_views`, `/plot_clicks_by_rank`, `/plot_top_terms`, `/plot_dwell_by_rank`, `/plot_requests_by_page` | Individual Altair chart endpoints embedded via `<iframe>` on the dashboard |

## Data Model & Tracked Events
1. **`dim_sessions` (Physical & Logical Sessions):** Tracks unique users via signed Flask cookies (`session_id`), IP address, browser, OS, device type (`Desktop`/`Mobile`), timestamps, and enforces a 30-minute inactivity timeout.
2. **`fact_requests` (HTTP Traffic):** Intercepted automatically via `@app.before_request` (ignoring static files and chart iframes) to record endpoint, HTTP method, path, date, and hour of day.
3. **`fact_queries` (Searches & Missions):** Logs every search query, preserves term order and count, updates `num_results` after retrieval, and groups consecutive queries in the same session into the same `mission_id` if they share at least one term.
4. **`fact_clicks` (Clicks & Dwell Time):** Captures product clicks (`doc_id`), ranking position (`rank`), and originating `search_id`. Starts a timer in `flask.session` on `/doc_details` and closes it on the user's next request to record `dwell_time_seconds`.

## Metrics & Visualizations
| # | Component | What it measures | Limitations / Assumptions |
|---|---|---|---|
| 1 | **9 Summary KPIs** (`get_summary_metrics`) | Computes `total_sessions`, `total_requests`, `total_searches`, `total_clicks`, Search Success Rate (`ssr`), `avg_rank`, `avg_dwell`, `total_missions`, and `avg_queries_per_mission` | Data is stored in memory, so all counters and tables reset when the Flask server restarts |
| 2 | **5 Altair Charts** (`plot_*`) | Visualizes Top Clicked Documents, Clicks by Result Rank, Top 10 Searched Terms, Average Dwell Time by Click Rank, and Requests by Page | Dwell time is only recorded when the user navigates to another page in the app; closing the tab directly leaves dwell time as `None` |
| 3 | **Dashboard Tables** (`dashboard.html`) | Shows the last 15 queries with their `mission_id` and all active/past sessions with user-agent details | Mission grouping relies on lexical word overlap, so synonym refinements without shared words start a new mission |