# 网页数据提取方法论

## 第一步：侦察——确定数据来源

打开 DevTools Network 面板，刷新页面，找到返回数据的请求。

### 怎么判断数据来源

| 现象 | 数据来源 | 策略 |
|------|---------|------|
| Network 里有返回 JSON 的 XHR/Fetch | **API** | 拦截请求/响应 |
| HTML 源码里有完整数据 | **SSR（服务端渲染）** | 解析 DOM |
| 页面 JS 动态渲染、无明显数据请求 | **WebSocket / SSE / 内嵌 JS** | Hook 应用状态或搜索 window |
| 数据在 Canvas/图片里 | **可视化渲染** | 放弃或 OCR |

**90% 的现代网站是第一种。**

### 找到数据请求后，记录

- 完整 URL（含 query string）
- 请求方法（GET/POST）
- 请求头（特别是认证相关：Cookie、Authorization、x-csrf-token）
- 请求体（POST 的话）
- 响应 JSON 结构（数据在哪个 key 下、字段有哪些）

### 翻一页，对比两次请求的区别

翻到第二页，对比两次请求 body 的差异，找到分页参数：
- 名字：`offset` / `page` / `from` / `cursor` / `start`
- 值的变化：`0→50`（偏移量）、`1→2`（页码）、`"abc"→"def"`（游标）
- **值的类型：数字还是字符串？**（JS `typeof` 确认）

## 第二步：选择截获层级

四个层级，从上到下越稳但越难：

### L1: 劫持网络层（拦截 fetch/XHR）

**适用**：API 返回 JSON，无法或不需要自己构造请求。

```javascript
// fetch 劫持模板
const origFetch = window.fetch;
window.fetch = function(url, opts) {
    const reqUrl = typeof url === 'string' ? url : url.url;
    if (!reqUrl.includes('目标API特征')) return origFetch.apply(this, arguments);
    // 只拦截匹配 URL 的，其余透传
    return origFetch.apply(this, arguments).then(async resp => {
        const clone = resp.clone();
        const text = await clone.text();
        extractData(JSON.parse(text));
        return resp;
    });
};
```

**优点**：认证自动带 Cookie，不用管。
**缺点**：可能干扰页面自身请求；必须用 `@run-at document-start`。
**容易出错**：忘记 clone response；拦截了不该拦截的请求。

### L2: 协议层（GM_xmlhttpRequest 自己发）

**适用**：能完整复现请求，不需要页面上下文。

需要 `@grant GM_xmlhttpRequest`。直接发 HTTP 请求，不碰页面的 fetch/XHR。

**优点**：最干净，不干扰页面。
**缺点**：需要自己处理认证、CSRF；跨域可能有问题。

### L3: 应用层（Hook 状态）

**适用**：React/Vue 等 SPA，开发者工具能看到状态树。

```javascript
// React 示例
const fiber = document.querySelector('#root')._reactRootContainer;
// 或 __REACT_DEVTOOLS_GLOBAL_HOOK__
```

**优点**：数据结构最完整。
**缺点**：框架升级就可能失效。

### L4: 渲染层（DOM 解析）

**适用**：SSR 页面、或数据已经在 DOM 里。

```javascript
document.querySelectorAll('table tr').forEach(row => {
    const cells = row.querySelectorAll('td');
    // 提取每列文本
});
```

**优点**：永远能用。
**缺点**：慢；UI 改版就失效；嵌套数据难提取；列名可能是页面语言。

### 层级选择原则

**L2 > L1 > L4 > L3**

能自己发请求就不用劫持。能劫持就别去解析 DOM。Hook 状态是最后手段。

## 第三步：处理三个通用问题

### 分页

三种模式：

| 模式 | 参数变化 | 翻页方式 |
|------|---------|---------|
| 偏移量 | `offset: 0 → 50 → 100` | `offset += limit`（数字运算） |
| 页码 | `page: 1 → 2 → 3` | `page++` |
| 游标 | `cursor: "abc" → "def"` | 从响应里取 `nextCursor` |

**关键**：始终用 `Number()` 转换分页值再运算，因为 API 可能返回字符串。

### 认证

- L1 劫持：自动带 Cookie，不用管
- L2 自建请求：需要从页面 request 里复制 headers，特别是 Cookie 和 Authorization

### 限流

- 页间延迟 200-500ms
- 遇到 429 等待 `Retry-After` 秒后重试
- 并发数保持为 1

## 第四步：导出设计

| 格式 | 适用场景 | 实现要点 |
|------|---------|---------|
| CSV | 最通用 | BOM (`﻿`) + UTF-8；Excel 能直接打开 |
| Excel | 需要格式 | `@require` SheetJS CDN |
| JSON | 二次开发 | `JSON.stringify(data, null, 2)` |

**字段名应该和页面/后台显示的一致**，而不是用 API 的原始 key。

## 翻页循环伪代码

```javascript
async function fetchAll(targetPages) {
    const limit = Number(apiTemplate[limitKey] || 50);
    let offset = alreadyCapturedCount;
    //  ↑ 关键：从已抓数量推算下一页，跳过已加载页

    for (let i = 0; i < targetPages; i++) {
        const body = structuredClone(apiTemplate);
        body[offsetKey] = offset;  // 已转 Number
        body[limitKey] = limit;

        console.log('[Scraper] 请求', i + 1, JSON.stringify(body).slice(0, 200));

        const resp = await fetch(apiUrl, {
            method: 'POST',
            headers: savedHeaders,
            credentials: 'include',
            body: JSON.stringify(body),
        });

        if (!resp.ok) break;
        if (capturedCount - beforeCount === 0) break;  // 没新数据

        offset += limit;
        await new Promise(r => setTimeout(r, 200));
    }
}
```

## 检查清单

写好脚本后逐项核对：

- [ ] `@run-at document-start`，拦截器在页面脚本前运行
- [ ] 劫持只拦截目标 URL 特征，其余完全透传
- [ ] response 用了 `.clone()` 再读 body
- [ ] 分页参数全部 `Number()` 转换后再运算
- [ ] 分页键检测处理了嵌套对象（如 `{pagination: {offset: 0}}`）
- [ ] 页间有延迟（避免 429）
- [ ] 每个关键操作有 `console.log('[统一前缀]', ...)` 
- [ ] CSV 有 BOM 头
- [ ] 请求体模板只在确实返回了目标数据时才保存（防止被无关 API 污染）
- [ ] 面板上每个元素都有文字标签，不需要用户猜

## 调试流程

1. 开 DevTools Console
2. 刷新页面，看 `[Scraper] API配置已捕获` 日志——确认拦截到了
3. 点翻页按钮，看 `[Scraper] 请求 #1: {...}` 日志——确认请求体正确
4. 看 `[Scraper] 响应: HTTP 200, added=X` 日志——确认数据在增长
5. 如果某页 HTTP 400，检查日志里请求体的 offset 值——大概率是类型问题
