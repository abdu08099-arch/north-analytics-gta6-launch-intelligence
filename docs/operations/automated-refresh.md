# Automated refresh operations

## Schedule and trigger

The `.github/workflows/daily-data-refresh.yml` workflow runs every day at 05:17 UTC. It can also be started manually from GitHub Actions, and it runs when a new Google Trends export or an updated event ledger is committed.

Each run creates a fresh SQLite database on the hosted runner, collects the GDELT seven-day coverage timeline and previous-day article metadata, loads the curated event ledger, imports any Google Trends CSVs in `data/reference/google_trends/`, processes and validates artifacts, then publishes JSON products.

It carries forward up to 180 days of published daily GDELT coverage and distinct Google Trends export snapshots. Only derived dashboard JSON and history files are committed. Raw GDELT API responses and the temporary SQLite database are not committed.

The seven-day GDELT window overlaps successive runs. The latest snapshot replaces overlapping dates; it is not added to an earlier count. Older daily values are retained from successful workflow runs.

## Source behaviour

| Source | Refresh behaviour |
|---|---|
| GDELT news coverage | Automatic daily collection |
| Rockstar / official milestones | Curated ledger is loaded daily; edits trigger a refresh |
| Google Trends | Manual CSV export; commit the unchanged file to `data/reference/google_trends/` to trigger import |
| YouTube | Not collected; policy review is still required |
| X | Not collected; deferred pending cost and access approval |
| Reddit | Not collected; access remains blocked |

The workflow does not bypass source restrictions. Google Trends is not scraped or polled through unofficial endpoints.

## Important operational limitation

The hosted runner uses a fresh temporary database on each run. Historical continuity is maintained in published, derived JSON products, not by persisting raw artifacts or a database between runs. This keeps raw API responses out of the public repository. A managed private database/object store would be the next step if full raw-artifact retention and run-level audit history are required.

## Check a run

Open the repository's Actions → Daily data refresh workflow. A successful run should complete collection, processing, publishing and the final commit step. If a run fails, the logs identify the failing source or stage.