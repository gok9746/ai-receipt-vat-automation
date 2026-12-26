# Security Policy

This repository is a portfolio showcase of a working prototype. It contains no credentials, API tokens, OAuth secrets, spreadsheet identifiers or real business financial records, and none should ever be committed to it.

## Handling secrets

- Google OAuth credentials, Gmail/Sheets access tokens and any n8n credential exports must stay in local, untracked configuration (see `.env.example` for variable names only).
- Sanitise any n8n workflow export before sharing: remove credential IDs, webhook URLs, email addresses, spreadsheet IDs and business identifiers.
- Rotate credentials before any business deployment, and use least-privilege OAuth scopes.

## Reporting

If you spot anything in this repository that looks like an exposed secret or real financial data, please contact the author via [LinkedIn](https://www.linkedin.com/in/gokul-saji-34470b1a1) rather than opening a public issue with the details.
