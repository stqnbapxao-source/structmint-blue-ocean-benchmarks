# StructMint Blue-Ocean Apify Tools — Verified Benchmarks & Samples

Five standalone, zero-subscription Apify utilities built around deterministic geometry, vector PDF topology, legal cross-reference graphs, headless Chromium font subset diagnostics, and exact Decimal apparel size-chart parity.

Every tool includes **two $0 built-in demo presets** on Apify Store, **no actor-start fee**, **$0 preflight rejections**, and single-event flat pricing when processing real external inputs.

- **[Interactive Zero-Token MCP v1.3.0 Playground (`playground.html`)](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/playground.html)** — Test all `14` tools (`tools/list`), inspect the live SEP-1649 card, and run free CSV key/SKU collision checks in-browser with no API key required.
- **[Free Open-Source CLI & GitHub Action (`pdf-table-diff` `v0.1.0`, MIT)](https://github.com/stqnbapxao-source/pdf-table-diff)** — Extract and diff borderless multi-page PDF invoices & schedules locally (`uvx --from git+https://github.com/stqnbapxao-source/pdf-table-diff@v0.1.0 pdf-table-diff diff before.pdf after.pdf --key Line`); catches changed line items even when page splits shift and invoice totals stay identical. Escalate cleanly to [`pdf-structured-tables-watch`](https://apify.com/structmint/pdf-structured-tables-watch), [`pdf-image-ocr-text-extractor`](https://apify.com/structmint/pdf-image-ocr-text-extractor), [`contract-defined-terms-crossref-auditor`](https://apify.com/structmint/contract-defined-terms-crossref-auditor), or [`drawing-reference-closure`](https://apify.com/structmint/drawing-reference-closure) when you need hosted Watch monitors, OCR, or `$20–$25` RFP/CAD audits.

| Tool | What It Solves | Verified Benchmark | Pricing (Flat PPE, $0 Start Fee) | Free Demos & Store |
| :--- | :--- | :--- | :--- | :--- |
| **Trade Show Booth Coverage & Route Team Allocator** | Builds obstacle-aware walking-aisle graphs on ExpoFP / vector floor plans & partitions booths across 1–8 reps | `9/10` live plans passed (`100%` match, `58.5%–83.3%` shorter walk paths, `0` overlaps) | **$25 USD** / completed show plan | [Open Store & Demos](https://apify.com/structmint/expo-floor-team-allocator) |
| **Construction Drawing Addendum & Detail Closure Checker** | Traces `detail/sheet` bubbles across base bid PDFs and up to 3 addenda to catch superseded or dangling callouts before bid day | `100/100` labeled PDF cases (`1.0` precision, `1.0` recall, `0` duplicates) | **$25 USD** / bid package (`<= 100` sheets) | [Open Store & Demos](https://apify.com/structmint/drawing-reference-closure) |
| **Contract & RFP Defined-Terms & Cross-Ref Auditor** | Builds section/schedule AST across PDFs + DOCX exhibits to flag undefined terms, circular definitions, and dangling clauses | `100/100` labeled PDF+DOCX cases (`1.0` precision, `1.0` recall, `0` duplicates) | **$20 USD** / package (`<= 150` pages) | [Open Store & Demos](https://apify.com/structmint/contract-defined-terms-crossref-auditor) |
| **Localized Website Font Fallback & Subset Repair Map** | Inspects Chromium `CSS.getPlatformFontsForNode` + WOFF2 `cmap` & HarfBuzz shaping for diacritic fallback, emitting verified CSS patches | `100/100` real Chromium cases (`1.0` precision/recall, `14/14` live CSS repairs verified) | **$0.75 USD** / audited page-locale | [Open Store & Demos](https://apify.com/structmint/localized-font-fallback-map) |
| **Apparel Size Chart Cross-Market Parity Reconciler** | Separates garment vs body specs and flat-lay vs circumference widths in exact `Decimal` cm intervals; dedups identical charts for `$0` | `100/100` labeled cases (`1.0` precision/recall, `156/156` tests, `0` duplicates) | **$0.30 USD** / unique chart pair | [Open Store & Demos](https://apify.com/structmint/apparel-size-chart-parity) |

## Free Public Sample Verification
Want us to verify 1 public floor plan, construction PDF, RFP packet, localized page URL, or apparel size-chart pair for free before you run a batch?
- **[Open Issue #1 — Free Public Verification Check](https://github.com/stqnbapxao-source/structmint-blue-ocean-benchmarks/issues/1)**

## Live GitHub Pages HTML Fixtures (`text/html`)
Ready-to-run `text/html` test pages served directly via GitHub Pages (safe for headless Chromium & HTTP HTML extractors):
- **US Hoodie Size Chart (Inches, Garment Base):** [us-hoodie-chart.html](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/samples/us-hoodie-chart.html)
- **EU Hoodie Size Chart (CM, Mixed Flat-Lay & Typo Defects):** [eu-hoodie-chart.html](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/samples/eu-hoodie-chart.html)
- **Vietnamese Subsetting & Unicode Fallback Fixture:** [audit-vi-sample.html](https://stqnbapxao-source.github.io/structmint-blue-ocean-benchmarks/samples/audit-vi-sample.html)

## Ready-to-Run Payloads, Dataset Chaining & n8n Workflows
- **Starter `$0` Demo Payloads:** [`examples/01..05`](examples/) (safe zero-cost presets for all 5 Actors)
- **Upstream Dataset Chaining & Live Input Examples:**
  - [`examples/06-expo-dataset-chaining.json`](examples/06-expo-dataset-chaining.json) — Pipe any existing Apify exhibitor scraper `targetDatasetId` into `expo-floor-team-allocator`
  - [`examples/07-drawing-closure-bid-package.json`](examples/07-drawing-closure-bid-package.json) — Base bid PDFs + sequential `addenda` input structure
  - [`examples/08-contract-terms-rfp-package.json`](examples/08-contract-terms-rfp-package.json) — Main contract PDF + `.docx` schedules input structure
  - [`examples/09-font-fallback-live-vi.json`](examples/09-font-fallback-live-vi.json) — Live target pointing at our hosted `audit-vi-sample.html`
  - [`examples/10-size-chart-parity-hoodie-pair.json`](examples/10-size-chart-parity-hoodie-pair.json) — Live target pair comparing US vs EU hoodie HTML size charts
- **Importable n8n Workflows:** [`workflows/n8n-localized-font-fallback-qa.json`](workflows/n8n-localized-font-fallback-qa.json), [`workflows/n8n-apparel-size-chart-parity-batch.json`](workflows/n8n-apparel-size-chart-parity-batch.json)

## Engineering Deep Dives
- **Font Fallback (Chromium CDP + WOFF2 + HarfBuzz):** [Dev.to](https://dev.to/structmint/catching-diacritic-font-fallback-before-launch-headless-chromium-cdp-woff2-cmap-harfbuzz-4me1) · [Hashnode](https://structmint.hashnode.dev/catching-diacritic-font-fallback-before-launch-headless-chromium-cdp-woff2-cmap-harfbuzz-diagnostics)
- **Apparel Size-Chart Parity (`Decimal` Intervals & Dedup):** [Dev.to](https://dev.to/structmint/reconciling-cross-market-apparel-size-charts-without-inch-to-cm-false-positives-p4m) · [Hashnode](https://structmint.hashnode.dev/reconciling-cross-market-apparel-size-charts-without-inch-to-cm-false-positives)
- **Expo Floor Plans, Drawing Addenda & RFP Graphs ($20–$25):** [Dev.to](https://dev.to/structmint/auditing-expo-floor-plans-construction-drawing-addenda-and-multi-schedule-rfps-without-llm-j11) · [Hashnode](https://structmint.hashnode.dev/auditing-expo-floor-plans-construction-drawing-addenda-and-multi-schedule-rfps-without-llm-guesswork)
- **Why "40 in -> 102 cm" Breaks Cross-Market Size QA (and Why Webfonts Hide Missing Diacritics on macOS):** [Dev.to](https://dev.to/structmint/why-40-in-102-cm-breaks-cross-market-size-qa-and-why-webfonts-hide-missing-diacritics-on-5c8j) · [Hashnode](https://structmint.hashnode.dev/why-40-in-102-cm-breaks-cross-market-size-qa-and-why-webfonts-hide-missing-diacritics-on-macos)

## Connect via Live Remote MCP (v1.3.0 — 14 Tools) & Dify Marketplace

All 5 Blue-Ocean tools are live inside our dedicated Cloudflare Edge MCP gateway alongside 8 core B2B utilities and the free zero-auth preview tool:

- **Streamable HTTP Endpoint (`v1.3.0`, 14 tools):** `https://structmint-mcp.denkiz-aurora-web.workers.dev/mcp` (`initialize` and `tools/list` require zero auth; execution uses your Apify token with `$0` `demoMode: true` defaults and built-in `maxTotalChargeUsd` spend caps)
- **Discovery Server Card (`SEP-1649`):** `https://structmint-mcp.denkiz-aurora-web.workers.dev/.well-known/mcp/server-card.json`
- **Glama Connector Listing:** [StructMint Media, Audio & PDF Automation MCP](https://glama.ai/mcp/connectors/io.github.stqnbapxao-source/structmint-media-pdf-mcp)
- **Official Dify Marketplace (`structmint/structmint_automation` `v0.3.0` LIVE):** [Dify Plugin Listing](https://marketplace.dify.ai/plugin/structmint/structmint_automation) (all 13 tools including all 5 Blue-Ocean Actors live via merged [PR #4271](https://github.com/langgenius/dify-plugins/pull/4271))

```json
{
  "mcpServers": {
    "structmint": {
      "type": "http",
      "url": "https://structmint-mcp.denkiz-aurora-web.workers.dev/mcp",
      "headers": {
        "Authorization": "Bearer ${APIFY_TOKEN}"
      }
    }
  }
}
```
