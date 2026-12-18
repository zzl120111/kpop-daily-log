# K-POP DAILY · Audit Log

This repository stores structured operational history separately from data snapshots and the website.

- `CHANGELOG.md` and `log.json`: human-facing product release history.
- `schemas/event.schema.json`: machine-readable collection, validation, migration, deployment, rollback, correction and security event contract.
- Every success claim must reference a real commit or workflow run. Failed and partial jobs remain visible; do not rewrite them as successful.
