---
name: exa-search
description: Use Exa MCP for current web, code/docs, company, people, and page-fetch research. Prefer current hosted tool schemas and note deprecated tools.
---

# Exa MCP Search

Use this skill when online search, page fetch, code/docs lookup, company research, people research, or Exa MCP parameter checks are needed.

## Current Source Of Truth

- Hosted MCP endpoint: `https://mcp.exa.ai/mcp`
- Official source: `exa-labs/exa-mcp-server@54b04a646d08d8b4d9ec7a480ff5333621ff9958`
- Current npm package checked: `exa-mcp-server@3.5.1`; verified tarball SHA-256 `a8e23b87f9973fc0fdd7904666fbd9c841fea025b1bfd4017ab8c1b0d11f2a0f`
- Hosted MCP `serverInfo.version` reports `3.7.0`; tool schemas below are from live `tools/list` on 2026-12-08. The npm package is `3.5.1`.
- Hosted schema remains ahead of the open-source package: hosted `web_search_exa` requires `objective`, `web_search_advanced_exa` adds `decisions`, and hosted `web_fetch_exa` adds `offset` with a 20,000-character default. These are absent from npm 3.5.1.
- Tool schemas can change. Before adding new parameters, verify with `tools/list` through a normal HTTP client.

Direct MCP HTTP is the required invocation model for this skill. `curl` is fine, but keep the session and SSE parsing in small shell helpers instead of repeating low-level flags at every call site.

## Tool Choice

| Need | Prefer | Notes |
| --- | --- | --- |
| General current web search | `web_search_exa` | Simple search. `query` and `objective`, optional `numResults`. |
| Filtered search, dates, domains, categories, summaries, highlights, subpages | `web_search_advanced_exa` | Enable explicitly in `tools=`. Use this for company/people/papers/news filters. |
| Read known URLs fully | `web_fetch_exa` | Use after search when highlights are insufficient. |
| Code examples/docs | `web_search_exa` | `get_code_context_exa` still exists but is deprecated. |
| Company research | `web_search_advanced_exa` with `category:"company"` | `company_research_exa` still exists but is deprecated. |
| People/profiles | `web_search_advanced_exa` with `category:"people"` | `people_search_exa` still exists but is deprecated. |

## Core Parameters

### `web_search_exa`

- `query` required: semantically rich natural-language query. Can include `category:company` or `category:people`.
- `objective` required on hosted schema (1-4096 chars): the goal of this search turn — which documents should rank first, which to exclude, and which facts or figures to pull.
- `numResults` optional: default `10`.
- No `type`, `livecrawl`, `contextMaxCharacters`, or `tokensNum` on current hosted schema.

```json
{"query":"latest AI safety research June 2026","objective":"Rank recent papers and lab posts first; skip news aggregators; pull titles, dates, and key findings.","numResults":10}
```

### `web_search_advanced_exa`

- `query` required.
- Common optional filters: `numResults`, `type` (`auto` | `lite` | `fast` | `instant`), `category`, `includeDomains`, `excludeDomains`, `startPublishedDate`, `endPublishedDate`, `startCrawlDate`, `endCrawlDate`, `includeText`, `excludeText`, `userLocation`, `moderation`, `additionalQueries`, and hosted-only `decisions`.
- `auto` is the recommended default and supports every parameter. `lite` uses cached content for lower cost and latency; it supports only `query`, `numResults`, `category`, domain and publication-date filters, `userLocation`, `moderation`, `textMaxCharacters`, and highlights parameters. Use `auto` for summaries, crawl-date or text filters, additional queries, context output, freshness controls, or subpages. `fast` and `instant` are legacy types; prefer `lite`, or `auto` when a needed parameter is unsupported by `lite`.
- Content controls: `textMaxCharacters`, `contextMaxCharacters`, `enableSummary`, `summaryQuery`, `enableHighlights`, `highlightsMaxCharacters`, `highlightsQuery`, `maxAgeHours`, `livecrawlTimeout`, `subpages`, `subpageTarget`.
- Deprecated highlight controls: `highlightsNumSentences`, `highlightsPerUrl` (ignored); prefer `highlightsMaxCharacters`.
- `maxAgeHours:0` returns live content fetched within the last 60 seconds; omit it to use cached content with fresh-fetch fallback.
- Optional beta: add `dynamicHighlights=true` to the MCP URL to share one highlight budget across all results. On such a server, leave `highlightsMaxCharacters` unset.
- Categories include `company`, `publication`, `news`, `pdf`, `github`, `personal site`, `people`, `financial report`.

```json
{
  "query":"Anthropic funding valuation 2026",
  "category":"news",
  "includeDomains":["techcrunch.com","bloomberg.com"],
  "startPublishedDate":"2026-01-01",
  "numResults":10,
  "type":"auto",
  "enableHighlights":true
}
```

Hosted `decisions` accepts one or more named questions, each using `type:"noul"` for a true/false judgment, `type:"choice"` for a choice among named options, or `type:"score"` for a rating across ordered levels. Answers appear under `decisions.answers` and are judged from up to the first 20 results. Treat weak evidence or low confidence as unsettled, then inspect the supporting results before relying on the answer. This parameter is not available in npm `3.5.1`.

### `web_fetch_exa`

- `urls` required: array of URLs. Batch multiple URLs in one call.
- `maxCharacters` optional: current hosted default `20000` characters per page; a response returns at most 40,000 bytes split across URLs.
- `offset` optional on the hosted service: integer character position used to continue reading each page after a partial response. The package still defaults to 3,000 characters and does not expose `offset`.

```json
{"urls":["https://docs.exa.ai/reference"],"maxCharacters":5000}
```

### Deprecated But Still Available

- `get_code_context_exa`: use `web_search_exa` instead. Current schema is `query`, `numResults`; old `tokensNum` is obsolete.
- `company_research_exa`: use `web_search_advanced_exa` with `category:"company"` instead. Schema is `companyName`, `numResults`; default `3`.
- `people_search_exa`: use `web_search_advanced_exa` with `category:"people"` instead.
- `crawling_exa`: use `web_fetch_exa` instead.
- `deep_search_exa`: use `web_search_advanced_exa` instead; current hosted MCP requires OAuth or an API key when this tool is requested.
- `deep_researcher_start` / `deep_researcher_check`: deprecated; use Exa Research API directly when needed.
- Official hosted docs list `agent_run` and `agent_run_status` for authenticated research; an explicit tools list must include `agent_tools`. These tools require OAuth or an API key. Inspect the authenticated live schema before use; no agent run was executed for this snapshot.

## Curl Pattern

1. POST `initialize`; keep the `Mcp-Session-Id` response header if one is returned. The hosted service may operate without a session header.
2. POST `notifications/initialized`, including the session header when present.
3. POST `tools/list` or `tools/call`, including the session header when present.
4. If response is `text/event-stream`, parse JSON from `data:` lines.

### Minimal Curl Helper

```bash
EXA_URL="https://mcp.exa.ai/mcp?tools=web_search_exa,web_search_advanced_exa,web_fetch_exa"
EXA_SESSION_ID=""

exa_rpc() {
  local payload="$1"
  local session_header=()
  local response

  if [ -n "$EXA_SESSION_ID" ]; then
    session_header=(-H "Mcp-Session-Id: $EXA_SESSION_ID")
  fi

  response="$(curl -isS "$EXA_URL" \
    -H 'Content-Type: application/json' \
    -H 'Accept: application/json, text/event-stream' \
    "${session_header[@]}" \
    --data "$payload")"

  if [ -z "$EXA_SESSION_ID" ]; then
    EXA_SESSION_ID="$(printf '%s\n' "$response" | awk 'tolower($0) ~ /^mcp-session-id:/ { sub(/^[^:]+:[[:space:]]*/, ""); gsub(/\r/, ""); print; exit }')"
  fi

  printf '%s\n' "$response" | sed -n 's/^data: //p'
}

exa_init() {
  exa_rpc '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-06-18","capabilities":{},"clientInfo":{"name":"exa-curl","version":"0.1.0"}}}' >/dev/null
  exa_rpc '{"jsonrpc":"2.0","method":"notifications/initialized"}' >/dev/null
}

exa_call() {
  local tool_name="$1"
  local arguments_json="$2"
  jq -nc --arg name "$tool_name" --argjson arguments "$arguments_json" \
    '{jsonrpc:"2.0",id:2,method:"tools/call",params:{name:$name,arguments:$arguments}}' |
    while IFS= read -r payload; do exa_rpc "$payload"; done
}

exa_init
exa_call web_search_exa '{"query":"latest AI safety research","objective":"Rank recent papers first; pull titles and dates.","numResults":5}'
```

Tool output format differs: `web_search_exa` returns formatted text, `web_search_advanced_exa` returns JSON text, and `web_fetch_exa` returns fetched page text. Hosted schema and package schema may differ; rely on `tools/list` for the endpoint being used.

## Research Practice

- For simple lookup, run one targeted `web_search_exa` call.
- For dated/current questions, calculate exact date ranges first and pass `startPublishedDate` / `endPublishedDate` through `web_search_advanced_exa`.
- For source-heavy tasks, fetch only the best URLs with `web_fetch_exa`; do not dump raw results into the final answer.
- For company/people/paper/news workflows, prefer `web_search_advanced_exa` categories rather than deprecated specialized tools.
- Mention source uncertainty when Exa returns sparse, conflicting, or old results.

## References

- Tool fields: `references/exa-tools.md`
