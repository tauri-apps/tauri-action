---
action: patch
---

Upload `latest.json` directly instead of via `uploadAssets()` so concurrent matrix jobs fail with HTTP 422 and trigger the outer retry/re-merge instead of silently deleting and overwriting another job's `latest.json`. Also paginate `listReleaseAssets` calls, validate and normalize existing `latest.json` response bodies before merging, preserve deleted platform entries across retries if upload fails after deletion, and increase the default number of retries for `latest.json` uploads from 1 to 3 when `retryAttempts` is 0.
