# Release Roadmap

1. Identify and preserve the exact deployed product source, current UI and database; test a private backup restore.
2. Fix and verify backend/database connection and authenticated account flows.
3. Implement truthful first-party response behavior with documented supported requests, safe input handling, source attribution and clear uncertainty.
4. Test distinct Bengali and English questions, unsupported requests, failure handling, mobile/desktop parity and isolation.
5. Run exact-commit CI; record source, versions, deployment, rollback and HTTPS acceptance before publishing.

README references 1.5.0 while public package manifest declares 3.1.0. These are source/reference labels, not a verified live application version. Do not retag or claim a production release until source and product evidence agree.