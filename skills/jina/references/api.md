# Jina API controls

Load only the section needed by the active branch. Current specifications:

- Reader: https://r.jina.ai/openapi.json
- Search: https://s.jina.ai/openapi.json
- DeepSearch: https://jina.ai/deepsearch

## Reader controls

Add these headers to the Reader command:

| Need | Header |
|---|---|
| Fresh crawl | `X-No-Cache: true` |
| Keep one element | `X-Target-Selector: <CSS>` |
| Wait for dynamic content | `X-Wait-For-Selector: <CSS>` |
| Remove noisy elements | `X-Remove-Selector: <CSS>` |
| Bound output | `X-Max-Tokens: <integer of at least 500>` |
| Structured envelope | `Accept: application/json` |

Prefer selectors before bypassing cache. JSON responses include content and metadata useful for deterministic parsing.

## Search filters

Append filters with repeated `--data-urlencode` arguments:

| Need | Argument |
|---|---|
| Result count | `num=1..20` |
| Official domain | `site=example.com` |
| Multiple domains | repeat `site=<domain>` |
| Result kind | `type=web`, `type=news`, or `type=images` |
| Country | `gl=<two-letter code>` |
| Documents | `filetype=pdf` |
| Title text | `intitle=<text>` |
| Next page | `page=<positive integer>` |
| Fresh results | header `X-No-Cache: true` |

Search requires `Authorization: Bearer $JINA_API_KEY`. Prefer `Accept: application/json` when links and metadata need reliable parsing.

## Transport

- Reader accepts form-encoded POST data at `https://r.jina.ai/`.
- Search accepts query parameters at `https://s.jina.ai/search`.
- DeepSearch accepts an OpenAI-compatible JSON request at `https://deepsearch.jina.ai/v1/chat/completions`.
- `curl --fail-with-body` makes HTTP failures observable while retaining the error body.
- Keep original URLs for citations; Jina endpoints are transport, not sources.
