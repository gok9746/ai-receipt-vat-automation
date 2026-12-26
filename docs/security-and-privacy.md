# Security & Privacy

## Current design

- **Locally hosted AI inference** — receipt images are analysed by a local Ollama/Qwen3-VL model, avoiding third-party generative AI inference providers for financial documents.
- **OAuth 2.0** authentication for Gmail and Google Sheets integrations.
- **Mathematical validation** of AI-generated financial data before recording; discrepancies flagged for human review.
- **Separation of decisions** — arithmetic validation is automated; VAT reclaim eligibility is not assessed by the system.
- **Structured metadata** (source message ID, model, processing time, validation status/errors) supports auditability.

Honest boundary: Gmail and Google Sheets are cloud services, so the complete system is not fully offline. No GDPR or tax-compliance claim is made.

## Planned hardening

- Least-privilege OAuth scopes
- Credential rotation before business deployment; secure credential management
- Sanitised workflow exports only
- Duplicate receipt prevention
- File type and size validation
- Malformed JSON handling
- Protection against document-based prompt injection
- Spreadsheet formula-injection prevention
- Restricted access to financial records; data retention controls
- Improved audit logging
- Human approval for uncertain financial information
