# MORVS — US Public-Record Data API & MCP

**MORVS** exposes 229 US government and regulatory datasets (71M+ indexed rows) as 159 read-only MCP tools over a single keyless Streamable HTTP endpoint: `https://api.morvs.ai/mcp`.

Every row traces to a named primary public record (SEC EDGAR, FDA, OFAC, FINRA, Federal Courts/CourtListener, CFPB, NHTSA, DOJ, EPA, OSHA, MSHA, CMS, FAA, FMCSA, USAspending, SAM, HHS-OIG). No private-individual PII is included — records are institution-level.

## What you can do

- **Entity dossier** — one call returns filings, enforcement actions, recalls, exclusions, contracts, and court dockets for a company or agency.
- **Cross-agency timelines** — join SEC filings, FDA recalls, OFAC sanctions, OSHA violations, and DOJ actions for the same entity.
- **Compliance risk flags** — surface debarments, sanctions hits, import alerts (UFLPA), and severe injury records.
- **Full-text search** — BM25 search across parsed filing and register bodies.
- **Coverage & provenance** — list datasets, row counts, and last-refresh timestamps.

## Connection

```json
{
  "mcpServers": {
    "morvs": {
      "type": "http",
      "url": "https://api.morvs.ai/mcp"
    }
  }
}
```

No API key is required for the free rate-limited tier. Higher limits, bulk CSV/Parquet exports, watchlists, and compliance evidence bundles are available at https://morvs.ai/pricing/.

## Links

- Docs: https://morvs.ai/api/mcp/
- OpenAPI 3.1 (225 endpoints): https://api.morvs.ai/openapi.json
- Website: https://morvs.ai/
