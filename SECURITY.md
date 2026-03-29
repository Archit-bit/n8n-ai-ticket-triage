# Security Notes

This repository is prepared for public sharing.

- Real API keys, bearer tokens, service-role secrets, and private workflow exports are not intended to be committed.
- `workflow.public.json` is the sanitized export for GitHub.
- `workflow.json` and the original n8n export remain local-only and are ignored by Git.
- If you add demo links, do not publish internal n8n editor URLs, execution URLs, or admin endpoints.
- Rotate any credentials that were ever embedded directly in exported workflow files before reusing the project.
