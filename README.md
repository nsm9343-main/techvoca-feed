# techvoca-feed

Weekly tech-trend vocabulary feed for the TechVoca iOS app, served via GitHub Pages.

- `index.json` — list of published weeks (`week`, `published_at`, `count`, `path`, `headline_ko`)
- `weekly/<YYYY-Www>.json` — `{week, published_at, headline_ko, summary_ko, items: [...]}`; items follow the vocab schema with `source: "weekly"`, `why_this_week_ko`, `references`.

Generated automatically every Monday by `pipeline/weekly_trends.py`. Do not edit by hand.
