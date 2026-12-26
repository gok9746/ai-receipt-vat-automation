# AI-Powered Restaurant Receipt & VAT Automation

An AI-powered receipt processing and VAT automation system built with **n8n, Ollama, Qwen3-VL, JavaScript and Google APIs**. It automates receipt collection, structured data extraction, mathematical VAT validation and reporting — using **locally hosted AI inference**, so receipt images are analysed on hardware the business controls rather than sent to a third-party AI service.

Developed as a working prototype for a real restaurant business requirement in Ireland. **Status: working prototype, approximately 80–85% complete.** Not a production deployment.

![Architecture](architecture.svg)

## The business problem

Restaurants receive purchase receipts and invoices from many suppliers — food, cleaning products, equipment, packaging, consumables. Someone has to manually review each one, identify VAT rates (often several on a single receipt), check totals, categorise expenses and enter everything into spreadsheets. That means slow manual entry, calculation errors, missing or duplicate records, and privacy concerns when financial documents are uploaded to external AI services.

This system automates the repetitive parts while keeping human oversight for financial decisions.

## How it works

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

1. **Collection** — a dedicated Gmail label identifies receipt emails; n8n retrieves them via the Gmail API (message ID, metadata, attachment, filename, format).
2. **Extraction** — the receipt image is Base64-encoded and sent to a locally hosted [Ollama](https://ollama.com) service running **Qwen3-VL 4B Instruct**, which returns structured JSON: supplier, address, VAT registration number, receipt number, date, currency, items, quantities, VAT rates, net/VAT/gross amounts and a VAT breakdown by rate.
3. **Validation** — JavaScript checks the maths: `Gross = Net + VAT` overall and per VAT rate (`VAT = Net × Rate / 100`), including receipts with multiple VAT rates. Discrepancies are flagged for human review, never silently accepted.
4. **Recording** — validated rows are written to Google Sheets with processing metadata (timestamp, validation status, errors, model used, processing time, source email reference).

The system performs **mathematical validation only**. It does not determine legal VAT reclaim eligibility, approve VAT claims, or replace professional accounting advice.

## Demonstrated result

Tested on a fictional demonstration receipt with two VAT rates:

| Item | Net | VAT rate | VAT | Gross |
| --- | ---: | ---: | ---: | ---: |
| Vegetables | €20.00 | 0% | €0.00 | €20.00 |
| Chicken | €30.00 | 0% | €0.00 | €30.00 |
| Cleaning supplies | €20.00 | 23% | €4.60 | €24.60 |
| Napkins | €10.00 | 23% | €2.30 | €12.30 |
| **Total** | **€80.00** | | **€6.90** | **€86.90** |

Extraction, multi-rate identification, mathematical validation and Sheets recording all succeeded. Sample structured output: [`test-data/sample-output.json`](test-data/sample-output.json).

## Measured performance

| Metric | Observed result |
| --- | --- |
| AI model | Qwen3-VL 4B Instruct (~3.3 GB) |
| Processing time | 252.51 s and 274.74 s on two recorded runs (~4.4 min average) |
| Structured JSON generation | Successful |
| Multiple VAT rate extraction | Successful |
| Mathematical validation | Successful |
| Google Sheets integration | Successful |
| External AI inference cost | €0 (local inference) |

Processing time on the available hardware is the current limitation. Accuracy across a large, diverse receipt dataset has **not** yet been established, and no accuracy percentage is claimed. Optimisation plans (image preprocessing, alternative models, queue-based and batch processing) are in [`docs/performance.md`](docs/performance.md).

## Technology stack

| Technology | Purpose |
| --- | --- |
| n8n | Workflow automation and orchestration |
| Ollama + Qwen3-VL 4B Instruct | Local AI hosting; receipt image understanding and extraction |
| Gmail API | Receipt collection and attachment retrieval |
| Google Sheets API | Structured financial data storage |
| JavaScript / Node.js | Data transformation and mathematical validation |
| REST APIs / JSON / Base64 | Service communication and image encoding |
| OAuth 2.0 | Google service authentication |

Development environment: Windows, Node.js v24, locally installed n8n, Ollama REST API on port 11434. (Docker was explored early on; the current implementation uses a local Node.js-based n8n installation.)

## Security & privacy

Designed with a cybersecurity mindset:

- **Locally hosted AI inference** — receipt images are analysed locally, avoiding third-party generative AI inference providers. Gmail and Google Sheets remain cloud services, so the system is not fully offline.
- **OAuth 2.0** authentication for Google integrations.
- **Mathematical validation** of AI-generated financial data before it is recorded.
- **Separation of concerns** — validation checks arithmetic; VAT reclaim decisions stay with humans/accountants.
- Structured processing metadata for auditability.

Planned hardening: least-privilege OAuth scopes, credential rotation, duplicate prevention, file type/size validation, malformed-JSON handling, document prompt-injection and spreadsheet formula-injection defences, access restriction, retention controls and human approval for uncertain extractions. See [`docs/security-and-privacy.md`](docs/security-and-privacy.md) and [`SECURITY.md`](SECURITY.md).

## Status

**Implemented:** n8n + Ollama setup, local vision model deployment, Gmail integration, OAuth, attachment extraction, Base64 conversion, local AI API integration, structured JSON extraction, JavaScript processing, VAT validation, Google Sheets integration, sample receipt testing.

**In development / planned:** professional management dashboard, duplicate detection (pending verification), comprehensive error handling, large-scale testing, performance optimisation, production credential configuration, POS integration (future).

Roadmap: [`docs/roadmap.md`](docs/roadmap.md).

## Documentation

- [Architecture](docs/architecture.md)
- [Validation logic](docs/validation-logic.md)
- [Security & privacy](docs/security-and-privacy.md)
- [Performance](docs/performance.md)
- [Roadmap](docs/roadmap.md)

## About the author

**Gokul Saji** — MSc Cybersecurity graduate (Dublin Business School, 2026) based in Dublin, Ireland. Career focus: cybersecurity/SOC, cloud security, DevSecOps and AI automation. This is the flagship AI automation project alongside a [Suricata + ELK security monitoring lab](https://github.com/gok9746/suricata-elk-security-monitoring-lab) and a [DevSecOps EC2 pipeline](https://github.com/gok9746/devsecops-ec2-pipeline).

- GitHub: [github.com/gok9746](https://github.com/gok9746)
- LinkedIn: [linkedin.com/in/gokul-saji-34470b1a1](https://www.linkedin.com/in/gokul-saji-34470b1a1)
- Portfolio: [my-vercel-showcase-tau.vercel.app](https://my-vercel-showcase-tau.vercel.app/)
