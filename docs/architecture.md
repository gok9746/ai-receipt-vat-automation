# Architecture

```mermaid
flowchart TD
    A[Supplier Receipt Email] --> B[Gmail Label]
    B --> C[n8n Workflow]
    C --> D[Attachment Extraction]
    D --> E[Base64 Image Encoding]
    E --> F[Local Ollama REST API]
    F --> G[Qwen3-VL Vision Model]
    G --> H[Structured JSON Extraction]
    H --> I[JavaScript Data Processing]
    I --> J[VAT Mathematical Validation]
    J --> K[Google Sheets]
    K --> L[Management Reporting]
```

This is the end-to-end logical architecture. The exact node sequence should be verified against the exported n8n workflow before being treated as implementation documentation.

## Stages

1. **Gmail receipt collection** — a dedicated Gmail label identifies receipt emails. n8n retrieves them through the Gmail API, capturing message ID, metadata, attachment, filename and format.
2. **Attachment extraction** — the receipt image is extracted and Base64-encoded for transmission to the local vision model over HTTP.
3. **Local AI analysis** — Ollama serves Qwen3-VL 4B Instruct (`qwen3-vl:4b-instruct`) locally. The model returns structured JSON: supplier name/address, VAT registration number, receipt number, purchase date, currency, items, quantities, VAT rates, net/VAT/gross amounts and a VAT breakdown by rate.
4. **Structured processing** — JavaScript in n8n converts the model response into validated fields (see [validation-logic.md](validation-logic.md)).
5. **Recording** — Google Sheets rows carry: `processed_at`, `restaurant`, `purchase_date`, `supplier_name`, `supplier_address`, `vat_registration_number`, `receipt_number`, `currency`, `net_amount`, `vat_amount`, `gross_amount`, `vat_breakdown`, `items`, `validation_status`, `validation_errors`, `vat_reclaim_eligibility`, `file_name`, `gmail_message_id`, `ai_model`, `processing_time_seconds`.

## Environment

Windows development machine; Node.js v24; locally installed n8n (editor on `localhost:5678`); Ollama REST API on port 11434; model size ~3.3 GB. Docker was explored early in development; the current implementation uses a local Node.js-based n8n installation.
