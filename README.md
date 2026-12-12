# BalloStark Labs (`@ballostark-wq`)

**Local-First, Zero-Telemetry Open-Core Developer CLIs, Chrome Extensions & Stateless B2B Finance Utilities.**

Every open-source CLI below runs **100% offline** using only **Python 3 / Node.js standard libraries**—zero external dependencies, zero API keys required, and zero telemetry (`MIT` License).

---

## 1. Free & Offline MIT Open-Source CLI Toolkits (`0 Dependencies · 0 API Keys`)

| Repository | Domain & Standards | Offline CLI Quickstart |
| :--- | :--- | :--- |
| **[`peppol-xrechnung-ubl-toolkit`](https://github.com/ballostark-wq/peppol-xrechnung-ubl-toolkit)** | Deterministic JSON → **OASIS UBL 2.1 XML** compiler (`Invoice` 380 / `CreditNote` 381) & offline **EN 16931 / KoSIT XRechnung 3.0.2 / Peppol BIS 3.0** rule validator (`Leitweg-ID`, `0208` KBO Mod-97, SEPA IBAN). | `python3 peppol_toolkit.py --selftest`<br>`node bin/invoicespec.mjs --selftest` |
| **[`saas-mor-payout-tax-kit`](https://github.com/ballostark-wq/saas-mor-payout-tax-kit)** | **5-MoR Net Payout & Fee-Drag Solver** (`Polar.sh`, `Paddle`, `Lemon Squeezy`, `Gumroad`, `Stripe Tax`), offline multi-CSV tax reconciler (KRW/JPY 0-decimal guard, MoR Zero-VAT split) & Standard Webhooks HMAC verifier. | `python3 mor_toolkit.py --selftest`<br>`node bin/mor-calc.mjs --selftest` |
| **[`html-table-colspan-csv-markdown`](https://github.com/ballostark-wq/html-table-colspan-csv-markdown)** | **2D Virtual Coordinate Matrix Parser** for nested `rowspan`/`colspan` HTML tables & ARIA grids → UTF-8 BOM Excel CSV, Google Sheets TSV, Notion / GFM Markdown & JSON (with `=CMD` formula guard). | `python3 cleantable_cli.py --selftest`<br>`node bin/html-table-convert.mjs --selftest` |
| **[`local-pii-env-log-scrubber`](https://github.com/ballostark-wq/local-pii-env-log-scrubber)** | **Pre-LLM Log & `.env` Secret Scrubber** for `sk_live`, `sk-proj`, `ghp_`, AWS `AKIA`, JWTs, DB URI passwords, **Luhn Mod-10** cards & **ISO 7064 Mod-97** IBANs (`redact` & referential `dummy` modes). | `python3 pii_scrubber.py --selftest`<br>`node bin/pii-scrub.mjs --selftest` |

---

## 2. Official Chrome Web Store Extensions (`Manifest V3 · activeTab Least-Privilege`)

- **[CleanTable Pro — Table to Excel CSV & Notion Markdown (Merged)](https://chromewebstore.google.com/detail/cleantable-pro-table-to-c/pnlnbomogjpbdnmbejikleglnnciijjo)** (`v1.0.4` Approved Public Live)
  1-click browser table & ARIA grid picker reconstructing nested `rowspan`/`colspan` merges 100% locally in memory.
- **[SafeShare Mask Pro — Blur Screen Share, Hide API Keys & Demo Mode](https://chromewebstore.google.com/detail/safeshare-mask-pro-screen/lmkcnabfnndliggmndhlfkhfainokada)** (`v1.0.4` Approved Public Live)
  1-click live video-call DOM blur, irreversible blackbox text redaction, and realistic SaaS revenue dummy swap (`$142,850` → `$100,000`) with zero `<all_urls>` background host permissions.

---

## 3. Browser Workbenches, Technical Guides & Stateless Edge APIs

- **[CleanTable Pro Web Studio](https://cleantable-pro.pages.dev)** · [Merged HTML Table to Excel CSV Technical Guide](https://cleantable-pro.pages.dev/merged-html-table-to-excel-csv.html)
- **[SafeShare Mask Pro Web Studio](https://safeshare-mask-pro.pages.dev)** · [Local Screen-Share Privacy & Log Redaction Guide](https://safeshare-mask-pro.pages.dev/blurweb-alternative-local-screen-share-privacy.html)
- **[MoR Payout & Migration CFO Studio](https://mor-payout-pro.pages.dev)** · [Polar vs Lemon Squeezy vs Paddle Fee Benchmark](https://mor-payout-pro.pages.dev/polar-vs-lemonsqueezy-vs-paddle.html) · [Gumroad Real Fee Drag Calculator](https://mor-payout-pro.pages.dev/gumroad-fee-calculator.html)
- **[InvoiceSpec Edge — EU EN 16931 · Peppol BIS 3.0 · XRechnung 3.0.2 Studio & Stateless API](https://invoicespec-edge.pages.dev)** · [Germany XRechnung 2027 Guide](https://invoicespec-edge.pages.dev/germany-xrechnung-2027-api.html) · [Peppol BIS 3.0 JSON-to-UBL Guide](https://invoicespec-edge.pages.dev/peppol-bis-3-json-to-ubl-api.html) · [Belgium & France E-Invoicing Validator](https://invoicespec-edge.pages.dev/belgium-france-einvoicing-validator.html)


## Instant Zero-Install CLI Quickstart (`npx` & `pip` — Zero Dependencies)

All four MIT Open-Core engines run 100% locally offline on Python 3.9+ `stdlib` and Node.js 18+ `stdlib` with zero API keys and zero third-party packages:

```bash
# EU Peppol BIS 3.0 & German XRechnung 3.0.2 UBL 2.1 Compiler & Validator (v2.1.0)
npx --yes github:ballostark-wq/peppol-xrechnung-ubl-toolkit --selftest

# SaaS Merchant of Record (Polar / Paddle / Lemon Squeezy / Gumroad / Stripe) Payout & Tax CLI (v2.1.0)
npx --yes github:ballostark-wq/saas-mor-payout-tax-kit --selftest

# Nested rowspan/colspan HTML Table & ARIA Grid -> UTF-8 BOM Excel CSV / GFM Markdown CLI (v1.1.0)
npx --yes github:ballostark-wq/html-table-colspan-csv-markdown --selftest

# Local PII, API Secret, Luhn Card & IBAN Log Scrubber for LLM Prompts (v1.1.0)
npx --yes github:ballostark-wq/local-pii-env-log-scrubber --selftest
```
