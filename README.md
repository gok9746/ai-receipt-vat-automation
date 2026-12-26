# AI-Powered Restaurant VAT Automation

An automation system that takes the manual bookkeeping out of restaurant purchase receipts. Receipts arrive by email, a **locally hosted vision model** reads them, the numbers are validated in code, and clean structured rows land in Google Sheets — ready for VAT reporting.

Built for a restaurant in Ireland, where purchase receipts carry multiple VAT rates and manual entry is slow and error-prone.

![Architecture](architecture.svg)

## How it works

1. **Intake** — [n8n](https://n8n.io) retrieves receipt attachments from Gmail via the Gmail API.
2. **Extraction** — a locally hosted vision model ([Ollama](https://ollama.com) running Qwen3-VL 4B) reads each receipt image and extracts supplier, invoice number, dates, line items, VAT rates and totals into structured JSON.
3. **Validation** — JavaScript checks the maths (line items vs subtotal, VAT amounts vs rates, grand total) and flags discrepancies for human review instead of silently accepting bad data.
4. **Recording** — validated rows are written to Google Sheets, one row per receipt, ready for the accountant.

## Why local AI?

Receipts contain a business's supplier pricing and purchase history. Running the vision model locally means receipt images are processed on hardware the business controls, rather than being sent to a third-party AI inference service. Validated structured data is then recorded in Google Sheets for easy sharing with an accountant.

## Stack

| Layer | Technology |
| --- | --- |
| Workflow automation | n8n |
| Receipt intake | Gmail API |
| Document understanding | Ollama + Qwen3-VL 4B (local vision model) |
| Validation | JavaScript |
| Records | Google Sheets |

## Status

**Working end-to-end with sample receipts** (roughly 4–5 minutes per receipt, dominated by local model inference). Currently being hardened for real-world use:

- [ ] Speed improvements for local inference
- [ ] Management dashboard
- [ ] Duplicate receipt detection
- [ ] Exception handling for unreadable or partial receipts
- [ ] VAT reclaim eligibility checks
- [ ] Testing against a wider range of real receipt formats
- [ ] Possible POS integration

## About the author

**Gokul Saji** — MSc Cybersecurity graduate (Dublin Business School, 2026) based in Dublin, Ireland, focused on security operations, cloud security and privacy-conscious automation.

- GitHub: [github.com/gok9746](https://github.com/gok9746)
- LinkedIn: [linkedin.com/in/gokul-saji-34470b1a1](https://www.linkedin.com/in/gokul-saji-34470b1a1)
- Portfolio: [my-vercel-showcase-tau.vercel.app](https://my-vercel-showcase-tau.vercel.app/)
