# US FDA Drug Enforcement & Recall Alerts API — Apify Actor, MCP Server & n8n Template

Extract clean, structured JSON data from `https://api.fda.gov/drug/enforcement.json?limit=20` in seconds — with **zero headless browser overhead** (`http-json` engine) and **Pay-Per-Event** pricing (`$0.004` per item).

- **Live Apify Store Page:** https://apify.com/furkan_orbeyi/openfda-drug-recalls
- **Apify Actor ID:** `furkan_orbeyi/openfda-drug-recalls`
- **Compatible with:** Claude Desktop, Cursor, n8n, Make, Zapier, LangGraph, CrewAI

---

## 1. Connect to Claude / Cursor (MCP)
Add this block to your `claude_desktop_config.json` or Cursor MCP config:

```json
{
  "mcpServers": {
    "apify-openfda-drug-recalls": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "furkan_orbeyi/openfda-drug-recalls"
      ],
      "env": {
        "APIFY_TOKEN": "<YOUR_APIFY_API_TOKEN>"
      }
    }
  }
}
```

## 2. Import into n8n (1-Click)
Download `n8n-workflow.json` from this repository and import it directly into n8n (**Workflows → Import from File**). Set your `APIFY_TOKEN` environment variable and run.

## 3. Sample Live JSON Output
```json
{
  "status": "Terminated",
  "city": "Peoria",
  "state": "IL",
  "country": "United States",
  "classification": "Class II",
  "openfda": {},
  "product_type": "Drugs",
  "event_id": "72241",
  "recalling_firm": "Kalman Health & Wellness, Inc. dba Essential Wellness Pharma",
  "address_1": "4625 N University St",
  "address_2": "N/A",
  "postal_code": "61614-5828",
  "voluntary_mandated": "Voluntary: Firm initiated",
  "initial_firm_notification": "Letter",
  "distribution_pattern": "Nationwide",
  "recall_number": "D-321-2016",
  "product_description": "Progesterone 100 mg/mL in Corn Oil Injection, 2 mL vials, Rx only, Essential Wellness PHARMACY, 4625 N. University, Peoria, IL 61614.",
  "product_quantity": "1 vial",
  "reason_for_recall": "Lack of Assurance of Sterility:  A recall of all compounded sterile preparations within expiry is being initiated due to observations associated with poor sterile production practices resulting in a lack of sterility assurance for their finished drugs.",
  "recall_initiation_date": "20150903",
  "center_classification_date": "20151117",
  "termination_date": "20171229",
  "report_date": "20151125",
  "code_info": "Lot #: 072915, Exp 10/29/2015",
  "_sourceUrl": "https://api.fda.gov/drug/enforcement.json?limit=20",
  "_extractedAt": "2026-11-29T14:34:07.086Z"
}
```

## 4. Direct REST API Call
```bash
curl -X POST "https://api.apify.com/v2/acts/furkan_orbeyi~openfda-drug-recalls/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"maxItems": 25}'
```
