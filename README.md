# X12Forge MCP Server & API — ANSI X12 EDI Parser, SNIP 1–4 Validator, 999 Acknowledgment Generator & Identifier Scrubber

**Parse, validate and acknowledge Healthcare (835 ERA, 837P/837I claims, 270/271 eligibility, 834 enrollment) and Supply-Chain / 3PL (850 purchase order, 856 ASN, 810 invoice, 204/214 freight) ANSI X12 EDI — deterministically, with no LLM in the loop. X12Forge scrubs identifier fields modeled on the HIPAA Safe Harbor list; not for real patient data; no business associate agreement. Remote [Model Context Protocol (MCP)](https://modelcontextprotocol.io) server and REST API by Orbitech LLC.**

[![MCP](https://img.shields.io/badge/MCP-Streamable%20HTTP-6E56CF)](https://api.orbitechllc.com/mcp/x12-forge)
[![Registry](https://img.shields.io/badge/MCP%20Registry-com.orbitechllc%2Fx12--forge-0A7EA4)](https://api.orbitechllc.com/.well-known/mcp/x12-forge.json)
[![OpenAPI](https://img.shields.io/badge/OpenAPI-3.1-6BA539)](https://api.orbitechllc.com/v1/x12-forge/openapi.json)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

| | |
|---|---|
| 🌐 Product & pricing | https://api.orbitechllc.com/x12-forge |
| 🔌 MCP endpoint (Streamable HTTP) | `https://api.orbitechllc.com/mcp/x12-forge` |
| 📄 OpenAPI 3.1 | https://api.orbitechllc.com/v1/x12-forge/openapi.json |
| 🗂️ MCP `server.json` | https://api.orbitechllc.com/.well-known/mcp/x12-forge.json |
| 🏢 Vendor | Orbitech LLC · https://api.orbitechllc.com |

## Why X12Forge

ANSI X12 EDI still moves most US healthcare claims, remittances, eligibility checks and purchase orders, but it is dense, delimiter-driven and unforgiving: a bad control count, an unbalanced 835, or an invalid NPI gets files rejected by clearinghouses and trading partners days later. X12Forge gives developers, revenue-cycle teams, 3PLs and AI agents one deterministic API to:

- **Understand any interchange.** Auto-detects element, component, repetition and segment delimiters from the ISA header and returns canonical JSON with full ISA/GS/ST envelope metadata, raw segments, and typed business objects (claims, service lines, adjustments, benefits, line items).
- **Pre-flight with SNIP Levels 1–4.** Structural integrity, syntactic requirements, balancing (claim vs. service lines, BPR payment totals vs. CLP/PLB, CTT line counts, SE/GE/IEA control counts) and situational / code-set rules including the CMS NPI 80840-prefixed Luhn-10 check and CARC/RARC reason and remark code descriptions.
- **Answer with a 999.** Generates a compliant ANSI X12 999 (005010X231A1) Implementation Acknowledgment with `Accepted` (A), `Accepted with Errors` (E) or `Rejected` (R) status and exact `IK3` segment / `IK4` element error pointers.
- **Scrub identifiers.** X12Forge scrubs identifier fields modeled on the HIPAA Safe Harbor list; not for real patient data; no business associate agreement. The targeted fields include names, member/subscriber IDs, SSNs, account numbers, street addresses, cities, ZIP codes, dates of birth, service dates, phones and emails. The scrubber preserves financial amounts, CPT/HCPCS/ICD-10 codes, CARC/RARC codes, payer/provider identifiers and valid X12 structure. With a secret `salt`, identifiers become deterministic `PHI_<12HEX>` HMAC-SHA256 tokens, so scrubbed 837 claims and 835 remittances can still be joined across files.

Runs on Cloudflare Workers. We keep a usage record per call; see the [privacy policy](https://api.orbitechllc.com/privacy) for details.

## Transaction sets supported

| Transaction set | Domain | Implementation |
|---|---|---|
| 835 Health Care Claim Payment/Advice (ERA) | Healthcare | 005010X221A1 |
| 837 Professional / Institutional claims | Healthcare | 005010X222A1 / 005010X223A2 |
| 270/271 Eligibility inquiry & response | Healthcare | 005010X279A1 |
| 834 Benefit Enrollment and Maintenance | Healthcare | 005010X220A1 |
| 850 Purchase Order | Supply chain | 004010 / 005010 |
| 856 Ship Notice / Manifest (ASN) | Supply chain | 004010 / 005010 |
| 810 Invoice | Supply chain | 004010 / 005010 |
| 204 / 214 Motor carrier load tender & shipment status | Freight / 3PL | 004010 / 005010 |

## MCP tools

| MCP tool | REST endpoint | Credits | What it does |
|---|---|---|---|
| `x12_parse` | `POST /v1/x12-forge/parse` | 1 | Parse any supported X12 interchange into canonical structured JSON with ISA/GS/ST envelope metadata. |
| `x12_validate` | `POST /v1/x12-forge/validate` | 1 | Run deterministic SNIP Levels 1–4 validation; returns `valid`, `snip_level_passed`, `compliance_score`, errors/warnings with segment and element pointers, and a balancing summary. |
| `x12_generate_999` | `POST /v1/x12-forge/generate-999` | 1 | Generate a compliant ANSI X12 999 (005010X231A1) Implementation Acknowledgment with IK3/IK4 error pointers. |
| `x12_deidentify` | `POST /v1/x12-forge/deidentify` | 1 | X12Forge scrubs identifier fields modeled on the HIPAA Safe Harbor list; not for real patient data; no business associate agreement. Supports optional deterministic HMAC-SHA256 join keys (`salt`), `date_mode` (`year_only` / `redact`) and `preserve_zip3`. |

### Sample outputs

The files in [examples/](examples/) are **synthetic** interchanges (fictional "Acme Health Plan", "Metro Clinic LLC" and "Jane Doe" data — no real patient information) processed by the production X12Forge engine. No paid API key was used to replay them through the live REST endpoint; the live API returns the same engine output wrapped by the gateway.

| File | Contents |
|---|---|
| [examples/835-era.edi](examples/835-era.edi) | Synthetic balanced 835 ERA (CO-45 contractual adjustment, PR-1 deductible, PLB withholding) |
| [examples/837p-claim.edi](examples/837p-claim.edi) | Synthetic 837P professional claim with subscriber demographics |
| [examples/837p-claim-invalid-npi.edi](examples/837p-claim-invalid-npi.edi) | Same claim with billing-provider NPI `1234567890` (fails Luhn-10) |
| [examples/parse-835-era-response.json](examples/parse-835-era-response.json), [examples/parse-837p-claim-response.json](examples/parse-837p-claim-response.json) | `x12_parse` output |
| [examples/validate-835-era-response.json](examples/validate-835-era-response.json), [examples/validate-837p-claim-response.json](examples/validate-837p-claim-response.json) | `x12_validate` output — valid, SNIP level 4 passed, score 100 |
| [examples/validate-837p-invalid-npi-response.json](examples/validate-837p-invalid-npi-response.json) | `x12_validate` output — `SNIP4-NPI-LUHN` error with segment/element pointer |
| [examples/generate-999-accepted-response.json](examples/generate-999-accepted-response.json), [examples/999-ack-accepted.edi](examples/999-ack-accepted.edi) | 999 `A` (Accepted) for the valid 837P |
| [examples/generate-999-rejected-response.json](examples/generate-999-rejected-response.json), [examples/999-ack-rejected.edi](examples/999-ack-rejected.edi) | 999 `R` (Rejected) with `IK3*NM1*6**8~` and `IK4*9**I10*1234567890~` |
| [examples/deidentify-837p-claim-response.json](examples/deidentify-837p-claim-response.json), [examples/837p-claim-deidentified.edi](examples/837p-claim-deidentified.edi) | `x12_deidentify` output with HMAC-SHA256 join keys |
| [examples/deidentify-835-era-response.json](examples/deidentify-835-era-response.json), [examples/835-era-deidentified.edi](examples/835-era-deidentified.edi) | Same salt applied to the 835 ERA — `PHI_A3FB3E71BABC` (claim `ACCT-99881`), `PHI_F021C3AB155B` / `PHI_01165B9EE6C2` (patient name) and `PHI_8426866E9BF8` (member ID) match the scrubbed 837P |

Identifier scrubbing excerpt (837P subscriber loop, `salt` supplied, `date_mode: year_only`):

```text
# before
NM1*IL*1*DOE*JANE*M***MI*MEM123456789~
N3*742 EVERGREEN TERRACE*APT 4B~
N4*SPRINGFIELD*NC*03612~
DMG*D8*19850412*F~
REF*SY*987654321~
PER*IC*JANE DOE*TE*5551234567*EM*jane.doe@example.com~

# after
NM1*IL*1*PHI_F021C3AB155B*PHI_01165B9EE6C2****MI*PHI_8426866E9BF8~
N3*REDACTED ADDRESS*~
N4*REDACTED*NC*00000~
DMG*D8*19850101*F~
REF*SY*PHI_B3D6596BE264~
PER*IC*REDACTED*TE*0000000000*EM*redacted@example.invalid~
```

ZIP `03612` becomes `00000` because ZIP3 `036` is one of the restricted ZIP3 areas on the HIPAA Safe Harbor list; other ZIP codes keep their first three digits plus `00` when `preserve_zip3` is true.

## Connect your MCP client

X12Forge is a **remote Streamable HTTP** MCP server. Every `tools/call` needs your paid Orbitech API key as a Bearer token (see [Pricing](#pricing)). Replace `orb_live_YOUR_API_KEY` with your key.

### Cursor

`~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "orbitech-x12-forge": {
      "url": "https://api.orbitechllc.com/mcp/x12-forge",
      "headers": {
        "Authorization": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "orbitech-x12-forge": {
      "serverUrl": "https://api.orbitechllc.com/mcp/x12-forge",
      "headers": {
        "Authorization": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json` in your workspace, or run **MCP: Open User Configuration** from the Command Palette:

```json
{
  "servers": {
    "orbitech-x12-forge": {
      "type": "http",
      "url": "https://api.orbitechllc.com/mcp/x12-forge",
      "headers": {
        "Authorization": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

### Claude Desktop

Claude Desktop's `claude_desktop_config.json` launches local stdio servers, so bridge to the remote endpoint with [mcp-remote](https://www.npmjs.com/package/mcp-remote) (requires Node.js). Open **Settings → Developer → Edit Config** and add:

```json
{
  "mcpServers": {
    "orbitech-x12-forge": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://api.orbitechllc.com/mcp/x12-forge",
        "--transport",
        "http-only",
        "--header",
        "Authorization:${ORBITECH_AUTH}"
      ],
      "env": {
        "ORBITECH_AUTH": "Bearer orb_live_YOUR_API_KEY"
      }
    }
  }
}
```

Then fully quit and relaunch Claude Desktop. On native Windows, if `npx` is not found, use `"command": "cmd"` with `"args": ["/c", "npx", …]`.

### Claude Code

```bash
claude mcp add --transport http orbitech-x12-forge https://api.orbitechllc.com/mcp/x12-forge \
  --header "Authorization: Bearer orb_live_YOUR_API_KEY"
```

### Raw JSON-RPC over Streamable HTTP

```bash
# list tools
curl -s https://api.orbitechllc.com/mcp/x12-forge \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# call x12_validate on a raw 837P file
curl -s https://api.orbitechllc.com/mcp/x12-forge \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d "$(jq -n --rawfile edi examples/837p-claim.edi '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"x12_validate","arguments":{"edi":$edi}}}')"
```

## REST API quickstart (curl)

```bash
# Parse an 835 ERA into canonical JSON
curl -s -X POST "https://api.orbitechllc.com/v1/x12-forge/parse" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: text/plain" \
  --data-binary @examples/835-era.edi

# SNIP 1–4 validation of an 837P claim (JSON body)
curl -s -X POST "https://api.orbitechllc.com/v1/x12-forge/validate" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --rawfile edi examples/837p-claim-invalid-npi.edi '{edi: $edi}')"

# Generate a 999 Implementation Acknowledgment
curl -s -X POST "https://api.orbitechllc.com/v1/x12-forge/generate-999" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: text/plain" \
  --data-binary @examples/837p-claim.edi

# Scrub identifier fields with deterministic join keys (synthetic or previously de-identified input only)
curl -s -X POST "https://api.orbitechllc.com/v1/x12-forge/deidentify" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d "$(jq -n --rawfile edi examples/837p-claim.edi '{edi: $edi, salt: "your-secret-salt", date_mode: "year_only", preserve_zip3: true}')"

# Check remaining prepaid credits
curl -s "https://api.orbitechllc.com/v1/billing/balance" \
  -H "Authorization: Bearer orb_live_YOUR_API_KEY"
```

Requests without a valid paid key receive **HTTP 402 Payment Required**. Full schema: [openapi.json](openapi.json).

### TypeScript (Node.js 18+)

```ts
import { readFile } from "node:fs/promises";

const API_KEY = process.env.ORBITECH_API_KEY!; // orb_live_...
const edi = await readFile("examples/835-era.edi", "utf8");

const res = await fetch("https://api.orbitechllc.com/v1/x12-forge/validate", {
  method: "POST",
  headers: { Authorization: `Bearer ${API_KEY}`, "Content-Type": "application/json" },
  body: JSON.stringify({ edi }),
});
if (res.status === 402) throw new Error("Paid Orbitech API key required");

const report = await res.json();
console.log(report.valid, report.snip_level_passed, report.compliance_score);
for (const e of report.errors) console.log(e.rule_id, e.segment_id, e.element_position, e.message);

// Produce the matching 999 acknowledgment for the trading partner
const ack = await fetch("https://api.orbitechllc.com/v1/x12-forge/generate-999", {
  method: "POST",
  headers: { Authorization: `Bearer ${API_KEY}`, "Content-Type": "text/plain" },
  body: edi,
}).then((r) => r.json());
console.log(ack.status, ack.edi);
```

### Python (3.9+)

```python
import os, requests

HEADERS = {"Authorization": f"Bearer {os.environ['ORBITECH_API_KEY']}"}

with open("examples/837p-claim.edi") as f:
    edi = f.read()

r = requests.post(
    "https://api.orbitechllc.com/v1/x12-forge/deidentify",
    headers=HEADERS,
    json={"edi": edi, "salt": os.environ["X12_DEID_SALT"], "date_mode": "year_only"},
    timeout=30,
)
r.raise_for_status()
data = r.json()
print(data["identifiers_scrubbed"], data["categories_scrubbed"], data["join_key_mode"])

with open("837p-deidentified.edi", "w") as f:
    f.write(data["scrubbed_edi"])
```

## Pricing

Paid-only B2B infrastructure — no free tier, no subscription required. Pay once via Stripe Checkout and your live `orb_live_` API key is issued immediately. Keys are universal across Orbitech APIs (InvoiceVerify, RailParse, ClearScreen, X12Forge). Credits never expire.

| Pack | Price | Transactions | Effective price | Buy |
|---|---|---|---|---|
| **Starter** | $29 one-time | 1,000 | $0.029 / transaction | [Buy Starter →](https://buy.stripe.com/4gM7sL6FFdTj29sdAg6Vq09) |
| **Pro** (most popular) | $99 one-time | 5,000 | $0.0198 / transaction | [Buy Pro →](https://buy.stripe.com/28EdR9ggf3eF7tMbs86Vq0a) |
| **Scale** (best value) | $299 one-time | 20,000 | $0.01495 / transaction | [Buy Scale →](https://buy.stripe.com/28EeVd7JJ5mN9BUdAg6Vq0b) |
| **Enterprise metered** | $0.03 / transaction | Monthly Stripe Billing Meter | — | Contact Orbitech LLC via [api.orbitechllc.com](https://api.orbitechllc.com) |

Each call to `x12_parse`, `x12_validate`, `x12_generate_999` or `x12_deidentify` uses 1 credit. Details and docs: **https://api.orbitechllc.com/x12-forge**

## Use cases

- **Revenue-cycle and clearinghouse teams** — pre-flight 837 claims and 835 remittances before submission or posting, and catch balancing and NPI errors early.
- **Payers, TPAs and billing platforms** — return compliant 999 acknowledgments with precise IK3/IK4 error pointers to trading partners.
- **Health-data, analytics and AI vendors** — scrub identifier fields from synthetic or previously de-identified claims and remittance files while keeping cross-file joinability via HMAC-SHA256 tokens.
- **3PLs, distributors and EDI integrators** — parse and validate 850/856/810/204/214 documents and convert them to JSON for modern systems.
- **AI agents and back-office copilots** — parse, validate, acknowledge and scrub EDI as MCP tools.

## Repository contents

| File | Purpose |
|---|---|
| [server.json](server.json) | MCP Registry metadata (`com.orbitechllc/x12-forge`), mirrored from the live well-known endpoint |
| [glama.json](glama.json) | Glama maintainer metadata |
| [openapi.json](openapi.json) | OpenAPI 3.1 specification, mirrored from production |
| [examples/](examples/) | Synthetic X12 interchanges and sample engine outputs |
| [LICENSE](LICENSE) | MIT license for this repository's documentation, metadata and examples |

This repository contains documentation, metadata and examples. The X12Forge engine itself is a hosted service operated by Orbitech LLC.

## Disclaimer

X12Forge is an automated EDI processing aid. Validation results reflect the SNIP 1–4 rules implemented by the engine and do not replace trading-partner companion guides or clearinghouse adjudication. De-identification output is designed around the HIPAA Safe-Harbor identifiers the engine targets, but you remain responsible for determining whether a data set is de-identified under HIPAA and for keeping any `salt` secret. X12 is a trademark of X12 Incorporated (ASC X12); Orbitech LLC is not affiliated with X12, CMS or HHS.

## Support & contact

**Orbitech LLC**
Website: https://api.orbitechllc.com · [Terms](https://api.orbitechllc.com/terms) · [Privacy](https://api.orbitechllc.com/privacy)
1250 Western Blvd, Ste L2 #423, Jacksonville, NC 28546, USA

## License

[MIT](LICENSE) © 2026 Orbitech LLC
