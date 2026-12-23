# Manual Google Trends exports

This folder is the reviewed, version-controlled handoff for manual Google Trends CSV exports.
The daily GitHub Actions workflow copies these files into the private runner inbox, imports
them through the existing checksum-aware pipeline, and republishes the dashboard products.

## Add an export

1. Follow `docs/methodology/google-trends-protocol.md` exactly.
2. Keep the downloaded CSV unchanged.
3. Use the required filename, for example:
   `2026-12-24_DK_past-90-days_topic-gta6_ab.csv`.
4. Add the CSV to this folder in a commit.

The push starts the refresh workflow automatically. The export is retained as a source file
for reproducibility; the published dashboard stores each export as a separate snapshot.
Google Trends values are relative (0–100) within one export and must not be joined across
separate exports as if they shared one scale.

**Attribution:** Google Trends (trends.google.com). Use remains subject to Google's Terms
of Service. Do not put credentials, account information, or other personal data in exports.
