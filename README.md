# wsystem

[![npm](https://img.shields.io/npm/v/wsystem)](https://www.npmjs.com/package/wsystem)

Zero-dependency JavaScript/TypeScript client for the [W System API](https://wsystem.dev): EU VAT (VIES) and EORI validation, company-register lookup, sanctions screening, KYB, and EU e-invoicing (EN 16931 / XRechnung validation, UBL creation, Peppol routing).

Works in Node 18+, Deno, Bun, Cloudflare Workers and browsers (uses `fetch`). ESM and CommonJS. Types included.

```sh
npm install wsystem
```

## Quick start

```js
import { WSystem } from "wsystem";

const ws = new WSystem(); // no key: free tier, 20 calls/day per IP

const vat = await ws.verifyVat("BE0403170701");
console.log(vat.valid, vat.name);

// "Can I e-invoice this company?" VAT + Peppol directory + country mandate
const route = await ws.einvoiceRoute("BE0403170701");
console.log(route);
```

CommonJS:

```js
const WSystem = require("wsystem");
const ws = new WSystem({ apiKey: process.env.WSYSTEM_API_KEY });
```

## API key

- **No key**: 20 free calls/day per IP.
- **Free key**: 500 units/month, email only, no card: <https://api.wsystem.dev/account/free-key?ref=wsystem-js-github>
- **Plans**: Starter €19/month, Pro €49/month: <https://wsystem.dev/pricing>

Pass it as `new WSystem({ apiKey })` or set `WSYSTEM_API_KEY`. Check your quota with `await ws.usage()`.

## What's new in 0.3

All 57 operations are methods named after the OpenAPI `operationId` (`createEinvoice`, `sendEinvoice`, `listInboxInvoices`, `ksefConnect`, `getPlatformCompany`, ...; `OPERATIONS` lists them). Signature: path and required query parameters first, then the body (if any), then `params` (optional query) and `options`.

```js
const pdf = await ws.einvoiceCreatePdf({ type_code: "381", preceding_invoice: "RE-1", preceding_invoice_date: "2026-10-18", /* ... */ }); // ZUGFeRD credit note, Uint8Array
await ws.sendEinvoice(body, {}, { requestId: "req-1", idempotencyKey: "order-1042", timeoutMs: 10000, maxRetries: 3 });
try { await ws.verifyVat("x"); } catch (e) { if (e instanceof RateLimitError) console.log(e.retryAfter, e.requestId, e.code); }
```

Errors derive from `WSystemError` (`status`, `body`, `code`, `docsUrl`, `requestId`) with subclasses per status. GET/PUT/DELETE (and POST with an idempotency key) are retried on network errors, 429, 502, 503 and 504. Examples for every operation in curl, Python, Node and PHP: https://wsystem.dev/api-examples

## Before you pay a supplier invoice

A valid VAT number is only one part of checking a supplier invoice before paying it. `checkReceivedInvoice` (`POST /einvoice/check`) runs a received invoice (UBL, CII, XRechnung, ZUGFeRD / Factur-X PDF or a plain PDF) through EN 16931 rules, the supplier VAT ID in VIES, sanctions screening (EU, UN, OFAC, UK), amounts, dates, IBAN, duplicate and bank-detail-change checks, and answers `ok`, `review` or `hold`. Duplicate and bank-change detection compare only against your own earlier checked invoices (there is no shared IBAN database).

```js
import { readFile } from "node:fs/promises";
import { WSystem } from "wsystem";

const ws = new WSystem({ apiKey: process.env.WSYSTEM_API_KEY }); // a free key works
const xml = await readFile("supplier-invoice.xml", "utf8");       // string = XML, Uint8Array = PDF
const res = await ws.checkReceivedInvoice(xml);
console.log(res.verdict, res.ok_to_pay, res.summary);             // e.g. "review", false, "..."
for (const issue of res.issues) console.log(issue);
```

It needs an API key: the free key (work email, no card, 500 units a month) is enough, and a checked invoice costs 5 units. Get a key in one call:

```sh
curl -X POST https://api.wsystem.dev/account/free-key/instant -H 'Content-Type: application/json' -d '{"email":"you@yourcompany.com","ref":"gh-wsystem-js"}'
```

Walk-through: https://wsystem.dev/check-supplier-invoice-before-you-pay . Sample of a dated proof-of-check record: https://wsystem.dev/samples/evidence-pack-sample.pdf (a sample only; we make no claim that auditors or tax offices accept it). Technical checks, not tax or payment advice. We (W System) make this API and SDK.

## Methods

| Method | Endpoint |
|---|---|
| `verifyVat(vat, {requester?, nocache?, fallback?})` | `GET /verify` |
| `verifyVatBatch(vats[])` | `POST /verify/batch` (max 100) |
| `viesStatus()` | `GET /vies/status` (free) |
| `verifyEori(eori)` / `verifyEoriBatch(eoris[])` | `GET /eori`, `POST /eori/batch` |
| `companySearch(q, {country?, limit?})` / `companyBatch(queries[])` | `GET /company`, `POST /company/batch` |
| `sanctionsScreen(name, opts)` / `sanctionsScreenBatch(names[])` | EU, UN, OFAC, UK lists |
| `kybCheck(company)` | `POST /kyb/check`: VAT + registry + sanctions verdict |
| `ddReport(company, opts)` | `POST /ddreport` |
| `einvoiceRoute(id)` | `GET /einvoice/route`: VAT + Peppol + mandate |
| `einvoiceValidate(xml, {rules?, base64?})` | `POST /einvoice/validate` (UBL, CII, ZUGFeRD/Factur-X, XRechnung) |
| `einvoiceParse(xml, {base64?})` | `POST /einvoice/parse`: read an incoming XRechnung/ZUGFeRD/UBL/CII invoice as JSON (number, dates, seller, buyer, totals, IBAN, lines) |
| `einvoiceCreate(json)` / `einvoiceSample()` | `POST /einvoice/create`, `GET /einvoice/sample` |
| `frPaRegistry({name?, website?})` | France PA (Plateformes Agréées) list |
| `usage()` / `plans()` | account quota and plans |
| `request(method, path, {query, body})` | any other endpoint |

Errors throw `WSystemError` with `.status` and `.body`. HTTP 402 means the free tier is used up.

Full reference: [OpenAPI](https://api.wsystem.dev/openapi.json) · [Docs](https://wsystem.dev/docs) · Free tools: [Peppol ID lookup](https://wsystem.dev/peppol-id-lookup), [Bulk VAT checker](https://wsystem.dev/bulk-vat-checker), [E-invoice validator](https://wsystem.dev/e-invoice-validator)

## License

MIT
