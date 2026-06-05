---
name: web-data-extractor
description: >
  Build Tampermonkey userscripts to scrape/extract data from web pages.
  Use when the user wants to extract structured data from a website (tables, lists, search results, analytics dashboards),
  export data that a website only shows in paginated tables,
  or "grab all data from this page". The script auto-discovers the data source — the user does NOT need to use DevTools.
  Covers L1 fetch/XHR interception and L4 DOM parsing approaches with auto-pagination and CSV/Excel export.
---

# Web Data Extractor

Build userscripts that extract structured data from web pages. **The script discovers the data — the user just browses and clicks buttons.**

## Core principle

Don't ask the user to open DevTools or analyze Network requests. The script should:

1. Monitor all XHR/fetch responses automatically
2. Auto-detect which response contains the target data (tabular records with identifiable fields)
3. Auto-learn the API endpoint, request format, and pagination mechanism
4. Let the user click one button to fetch and one button to export

> Reference: [references/methodology.md](references/methodology.md) for code templates and the full checklist.

## Script architecture

Every data extraction script has these six parts:

```
1. Auto-detection   →  Recognize data records in any JSON response
2. API learning      →  Save URL + headers + body from the real page request
3. Pagination        →  Auto-detect offset/page key, handle string→number
4. Data accumulation →  Dedup, count, show in UI
5. UI panel          →  Big counter + page input + fetch button + export buttons
6. Export            →  CSV (BOM) + JSON, with Chinese/readable headers
```

## Implementation guide

### 1. Auto-detection: recognize "a record" in any JSON

Don't hardcode field names. The detector checks if an object has BOTH a text-like field AND a numeric/metric field:

```javascript
const TEXT_FIELDS = new Set(['query','text','keyword','name','title',...]);
const METRIC_FIELDS = new Set(['count','ca','price','views','orders',...]);

function looksLikeRecord(obj) {
    const keys = Object.keys(obj);
    return keys.some(k => TEXT_FIELDS.has(k))
        && keys.some(k => METRIC_FIELDS.has(k));
}
```

Then recursively search any JSON response for arrays of records:

```javascript
function deepSearch(data, depth) {
    if (Array.isArray(data)) {
        if (data.filter(looksLikeRecord).length > 50%) ingest(data);
        else data.forEach(item => deepSearch(item));
    } else if (typeof data === 'object') {
        Object.values(data).forEach(v => { if (Array.isArray(v)) deepSearch(v); });
        if (looksLikeRecord(data)) ingest([data]);
    }
}
```

### 2. API learning: save the real request

When the interceptor sees a response that contains records, save the request that triggered it:

```javascript
let apiConfig = null;  // {url, method, headers, body}
let lastReqBody = null;

// In fetch interceptor:
if (deepSearch(json) > 0 && !lastReqBody) {
    lastReqBody = JSON.parse(originalRequestBody);
    apiConfig = { url, method, headers, body: lastReqBody };
}
```

This gives you the exact URL, headers, and body template — no manual copy-paste needed.

### 3. Pagination: auto-detect and replay

Detect the pagination key by scanning the request body for known patterns:

```javascript
function detectPaginationKeys(body) {
    const keys = Object.keys(body);
    return {
        offsetKey: keys.find(k => /^(offset|page|from|skip|cursor|start)$/i.test(k)) || 'offset',
        limitKey:  keys.find(k => /^(limit|size|perPage|pageSize|count)$/i.test(k))  || 'limit',
    };
}
```

**Critical: always `Number()` the values.** API bodies often have strings (`"50"`). String `+=` does concatenation, not addition.

When replaying, use `_deepSet` to find and update pagination keys at any nesting level:

```javascript
function _deepSet(obj, key, val, depth) {
    if (!depth) depth = 0; if (depth > 6 || !obj) return false;
    let found = false;
    if (key in obj) { obj[key] = val; found = true; }
    Object.values(obj).forEach(v => {
        if (v && typeof v === 'object' && !Array.isArray(v))
            if (_deepSet(v, key, val, depth+1)) found = true;
    });
    return found;
}
```

Calculate starting offset from already-captured records:

```javascript
const lim = Number(apiConfig.body[limitKey] || 50);
let offset = Math.ceil(capturedData.length / lim) * lim;  // Skip already-loaded pages
```

### 4. Interception: safe and scoped

Patch at script top-level (before page scripts run). Only intercept target URLs:

```javascript
// @run-at document-start

const origFetch = window.fetch;
window.fetch = function(url, opts) {
    const reqUrl = typeof url === 'string' ? url : url.url;

    // Passthrough: don't touch requests that don't look like data APIs
    if (!reqUrl.includes('api') && !reqUrl.includes('query') && !reqUrl.includes('search')) {
        return origFetch.apply(this, arguments);
    }

    // Save request body for later replay
    if (opts && opts.body) {
        try { lastSeenBody = JSON.parse(opts.body); } catch(e) {}
    }

    return origFetch.apply(this, arguments).then(async resp => {
        const clone = resp.clone();
        try {
            const text = await clone.text();
            if (text.length < 10_000_000 && (text.startsWith('{') || text.startsWith('['))) {
                const added = deepSearch(JSON.parse(text));
                if (added > 0 && lastSeenBody) saveReqBody(lastSeenBody);
            }
        } catch(e) {}
        return resp;
    });
};
```

Also patch `XMLHttpRequest` for pages that use XHR instead of fetch.

### 5. UI: simple and labeled

Every element needs a text label. The user should never guess:

- **Big number**: records captured so far
- **Input + button**: "抓取总共 [N] 页 [开始]"
- **Backup button**: "抓取当前页" (DOM scrape fallback)
- **Export row**: "导出: [CSV] [Excel] [JSON] [清空]"
- **Status bar**: shows progress, errors, API readiness

### 6. Logging: debug without DevTools (almost)

Every action logs to console with a consistent prefix. When something goes wrong, tell the user "open Console (F12) and send me the [Scraper] lines":

```javascript
console.log('[Scraper] 配置:', {url, method, offsetKey, limitKey, bodySample});
console.log('[Scraper] 请求 #1:', JSON.stringify(reqBody).slice(0, 300));
console.log('[Scraper] 响应: HTTP', status, '新增:', added, '总数:', total);
```

## The user's experience

```
1. Install script in Tampermonkey
2. Open the target page → script auto-detects the API (status shows "API已就绪")
3. Enter page count → click "开始" → watch counter go up
4. Click "导出 CSV" or "导出 Excel" → download file
```

The user never opens DevTools unless something goes wrong and you ask them to check logs.

## Common pitfalls

- **String concat**: API values are strings. `Number()` everything before math.
- **Late patching**: Patch at script top-level, not in DOMContentLoaded. Use `@run-at document-start`.
- **Over-intercepting**: Don't parse every fetch response. Only those that might contain data.
- **Template pollution**: Only save the request body when the response actually contained records.
- **Nested pagination**: Keys may be in `{pagination: {offset: 0}}`. Use recursive `_deepSet`.
- **Forgetting clone()**: Fetch body is one-time-use. Clone before reading.
- **No labels on UI**: Every input and button needs descriptive text next to it.
