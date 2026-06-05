---
name: web-data-extractor
description: >
  Build Tampermonkey userscripts to scrape/extract data from web pages.
  Use when the user wants to extract structured data from a website (tables, lists, search results, analytics dashboards),
  export data that a website only shows in paginated tables,
  or "grab all data from this page". Covers four extraction approaches:
  L1 fetch/XHR interception, L2 GM_xmlhttpRequest, L3 app state hooks, L4 DOM parsing.
  Guides through reconnaissance first (identify data source), then implementation.
---

# Web Data Extractor

Build userscripts that extract structured data from web pages. The core idea: **find where data travels between server and browser, and intercept it there.**

## Workflow

Follow these steps in order. Do NOT skip reconnaissance.

### 1. Reconnaissance (don't write code yet)

Ask the user: "Open DevTools Network panel, refresh the page, and tell me what XHR/Fetch requests you see that return data."

If they can't access the page (auth wall), ask them to describe:
- What kind of page (SPA? SSR? Dashboard with tables?)
- How data appears (table? cards? infinite scroll?)
- Is there pagination? Search/filter?

Based on their answer, identify the data source:

| They see | Data path | Strategy |
|----------|-----------|----------|
| XHR/Fetch returning JSON | **API** | L1 or L2 |
| HTML contains data (View Source) | **SSR** | L4 (DOM) |
| Dynamic render, no clear data request | **WS/SSE/inline JS** | L3 or search `window` |
| Data in canvas/images only | **Visual** | OCR (suggest giving up) |

### 2. Choose interception level

**Always prefer L2 over L1.** Pick the first feasible option:

- **L2 (GM_xmlhttpRequest)**: If the user can copy the API URL + headers. Cleanest, zero page interference. Requires `@grant GM_xmlhttpRequest`.
- **L1 (fetch/XHR interception)**: If L2 isn't feasible (complex CSRF, dynamic tokens). Must use `@run-at document-start`. Only intercept URLs matching the target API pattern — never intercept all requests.
- **L4 (DOM parsing)**: If data is SSR or already in the DOM. Fallback for everything.
- **L3 (app state hooks)**: React/Vue state trees. Last resort, fragile.

### 3. Handle pagination

Ask the user to navigate to page 2 and compare the request bodies. Identify:
- The pagination key name (`offset`, `page`, `cursor`, etc.)
- The value type (**check if it's string or number**)
- The pattern: offset-based (`0→50→100`), page-based (`1→2→3`), or cursor-based

**Always use `Number()` on pagination values before arithmetic.** String concatenation (`"0" + 50 = "050"`) is the #1 bug.

### 4. Build the script

Provide a complete Tampermonkey userscript with:

- `@run-at document-start` (essential for L1)
- Network interceptor that only matches target API URLs
- `response.clone()` before reading body
- Pagination loop with incremental offset/page
- 200-300ms delay between pages
- In-memory dedup (Set of record keys)
- Floating panel with: record counter, page input, fetch button, export buttons (CSV + JSON)
- Console.log on every operation with a consistent `[Scraper]` prefix
- CSV export with BOM (`﻿`) for Excel compatibility

### 5. Debug and verify

After the user installs the script, tell them to:

1. Open Console (F12)
2. Refresh page — verify `[Scraper] API配置已捕获` appears
3. Click fetch — verify each request body and response in logs
4. Check exported file has correct record count and no duplicates

## Common pitfalls

- **String vs number**: API bodies often have `"50"` not `50`. Always `Number()` before math.
- **Intercepting too broadly**: Don't intercept all fetch calls. Match specific URL patterns only.
- **Nested pagination keys**: `{pagination: {offset: 0}}` vs `{offset: 0}`. Search recursively.
- **Late interception**: Putting patch code in `DOMContentLoaded` misses initial requests. Patch at script top-level with `@run-at document-start`.
- **Template body pollution**: Don't save the first matching API body as the template. Only save it when the response actually contains the target data.
- **Forgetting `response.clone()`**: fetch body can only be read once.

## Reference

See [references/methodology.md](references/methodology.md) for detailed code templates, edge case handling, and the complete checklist.
