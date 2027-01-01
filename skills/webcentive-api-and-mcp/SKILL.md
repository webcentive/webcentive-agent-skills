---
name: webcentive-api-and-mcp
description: Integrate with Webcentive's free, zero-auth Streamable HTTP MCP server com.webcentive/mcp, its paginated REST API at /api/v1/categories, and its llms.txt and Markdown endpoints. Use when a developer wants to connect an MCP client, write API client code, or read Webcentive content programmatically.
license: MIT
compatibility: Requires internet access. Examples use curl or Python 3 with no third-party packages.
metadata:
  author: Webcentive
  version: "1.1.0"
---

# Integrate with the Webcentive API and MCP server

All interfaces below are public and read-only. Do not add API keys, login flows, or write operations for them.

Choose an interface:

- **MCP** for keyword searches across Webcentive's directory, the full directory category list, domain lookups, official X accounts, or robots.txt checks.
- **REST** for structured lists of Today News categories and their news feeds.
- **Static Markdown and llms.txt** for reading pages and discovering content with the least processing.

## Connect to MCP

- Official MCP Registry name: `com.webcentive/mcp`
- Streamable HTTP endpoint: `https://www.webcentive.com/cgi-bin/mcp/mcp.cgi`
- Server card: `https://www.webcentive.com/.well-known/mcp/server-card.json`
- Status: `https://www.webcentive.com/cgi-bin/mcp/status.cgi`

Add the server to Claude Code:

```bash
claude mcp add --transport http webcentive https://www.webcentive.com/cgi-bin/mcp/mcp.cgi
```

In other MCP clients, add a remote HTTP (Streamable HTTP) server with the same URL and no authentication. For an Agent Plugins package, this bundle defines the connection in `mcp.json`.

### Use JSON-RPC directly

The server is stateless. Send `POST` requests containing JSON-RPC 2.0, with `Content-Type: application/json` and `Accept: application/json, text/event-stream`.

Initialize (the server supports protocol version `2025-03-26`):

```bash
curl -s https://www.webcentive.com/cgi-bin/mcp/mcp.cgi \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2025-03-26","capabilities":{},"clientInfo":{"name":"my-client","version":"1.0"}}}'
```

Discover the current tools and their schemas:

```bash
curl -s https://www.webcentive.com/cgi-bin/mcp/mcp.cgi \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/list","params":{}}'
```

Standard MCP clients should complete initialization by sending the `notifications/initialized` notification before calling tools, and send the negotiated `MCP-Protocol-Version` header on later requests.

| Tool | Arguments |
| --- | --- |
| `list_categories` | None (`{}`) |
| `search_directory` | `query`: required string, 2–100 characters; `limit`: optional integer, 1–25, default 10 |
| `site_lookup` | `domain`: required string, 3–253 characters, for example `epa.gov` |
| `tiktok_recent` | `limit`: optional integer, 1–50, default 10; returns times in US Eastern Time |
| `my_request_info` | None (`{}`); diagnostic output includes the caller's IP address, so do not log or publish it unnecessarily |
| `find_official_x` | `domain`: required string, 3–253 characters, for example `bobvila.com`; scheme, `www`, and path are stripped. Returns the official X accounts from Webcentive's X Check data without contacting the domain |
| `robots_check` | `domain`: required string, public domain, 3–253 characters, no IP addresses or ports; `bot`: required string, 1–60 characters matching `^[A-Za-z0-9._-]{1,60}$`, for example `GPTBot`; `path`: optional string, 1–200 characters, must start with `/`, default `/` |

No tool accepts additional arguments. Use `tools/list` when generating client code so it matches the live schema.

Call a tool:

```bash
curl -s https://www.webcentive.com/cgi-bin/mcp/mcp.cgi \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":3,"method":"tools/call","params":{"name":"search_directory","arguments":{"query":"rain barrels","limit":5}}}'
```

Find the official X account for a domain:

```bash
curl -s https://www.webcentive.com/cgi-bin/mcp/mcp.cgi \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":4,"method":"tools/call","params":{"name":"find_official_x","arguments":{"domain":"bobvila.com"}}}'
```

Check whether a site's robots.txt allows a bot:

```bash
curl -s https://www.webcentive.com/cgi-bin/mcp/mcp.cgi \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":5,"method":"tools/call","params":{"name":"robots_check","arguments":{"domain":"webcentive.com","bot":"GPTBot","path":"/"}}}'
```

This returns `allowed: true`. The same call with `PetalBot` returns `allowed: false` and `matched_rule: "Disallow: /"`.

The live server returns JSON responses. A general Streamable HTTP client should also be able to handle `text/event-stream`. Check the HTTP status, any top-level `error`, and `result.isError` (an MCP error can arrive with HTTP 200). Then read `result.structuredContent`, falling back to `result.content` text.

## Read paginated REST categories

Base URL: `https://www.webcentive.com`. The contract is [openapi.json](https://www.webcentive.com/openapi.json), and the guides are at [https://www.webcentive.com/docs/](https://www.webcentive.com/docs/).

`/api/v1/categories` lists categories with **Today News** feeds. For the web directory's own category list, use MCP `list_categories`.

```bash
# Full list
curl -s 'https://www.webcentive.com/api/v1/categories'

# First page
curl -s 'https://www.webcentive.com/api/v1/categories?limit=2'

# Next page, using next_cursor from the previous response
curl -s 'https://www.webcentive.com/api/v1/categories?limit=2&cursor=2'
```

A category entry looks like this:

```json
{
  "cat": "3dmodels",
  "title": "Today in 3D Models News",
  "url": "https://www.webcentive.com/3dmodel/",
  "news": "https://www.webcentive.com/api/v1/news?cat=3dmodels"
}
```

The `url` field is optional.

| Parameter | Rules |
| --- | --- |
| `limit` | Optional integer, 1–500. Default 100 if only `cursor` is supplied. |
| `cursor` | Optional cursor copied from the previous response's `next_cursor`. Omit it for the first page. |

When either parameter is present, the response also contains `limit`, `next_cursor`, and `has_more`. The `count` field is the total number of categories, not the number on the current page. On the last page, `next_cursor` is `null` and `has_more` is `false`. An invalid limit or cursor returns HTTP 400 with error code `invalid_pagination`.

Iterate over all pages in Python:

```python
import json
import time
import urllib.error
import urllib.parse
import urllib.request

BASE = "https://www.webcentive.com"


class EmptyResponse(RuntimeError):
    pass


def get_json(url, retries=2):
    req = urllib.request.Request(url, headers={"Accept": "application/json"})
    for attempt in range(retries + 1):
        try:
            with urllib.request.urlopen(req, timeout=30) as response:
                body = response.read()
                if not body:
                    raise EmptyResponse("The API returned an empty response")
                return json.loads(body)
        except urllib.error.HTTPError as error:
            if error.code == 429 and attempt < retries:
                wait = error.headers.get("Retry-After", "60")
                time.sleep(int(wait) if wait.isdigit() else 60)
                continue
            body = error.read().decode("utf-8", "replace")
            raise RuntimeError(f"HTTP {error.code}: {body}") from error


def iter_news_categories(page_size=100):
    if not 1 <= page_size <= 500:
        raise ValueError("page_size must be between 1 and 500")
    cursor = None
    delivered = 0
    seen = set()
    while True:
        params = {"limit": page_size}
        if cursor is not None:
            params["cursor"] = cursor
        try:
            page = get_json(BASE + "/api/v1/categories?" + urllib.parse.urlencode(params))
        except EmptyResponse:
            # Fetch the complete list without pagination and return the remaining entries.
            full = get_json(BASE + "/api/v1/categories")["categories"]
            yield from full[delivered:]
            return
        delivered += len(page["categories"])
        yield from page["categories"]
        cursor = page.get("next_cursor")
        if not page.get("has_more") or cursor is None:
            break
        if cursor in seen:
            raise RuntimeError("The API returned a repeated cursor")
        seen.add(cursor)


if __name__ == "__main__":
    categories = list(iter_news_categories())
    print(len(categories), "news categories")
```

If a paginated request returns an empty response, the example falls back to the full list. Cache the collected list. If you need every category only once, omitting both pagination parameters is also valid and takes a single request.

### Read a news feed

```bash
curl -s 'https://www.webcentive.com/api/v1/news?cat=firewalls'
```

Pass a `cat` value from the categories list. The response contains `updated`, `stale`, `cat`, `count`, and `items`; items include fields such as `title`, `link`, `date`, `source`, and `summary`. Tell users when `stale` is `true` if freshness matters.

Use the versioned `/api/v1/` paths rather than the legacy `/cgi-bin/api/categories.cgi` and `/cgi-bin/todaynews/todaynews.cgi` paths. Version 1 responses include `API-Version: 1`; watch for `Deprecation` and `Sunset` headers. REST supports GET and HEAD, plus OPTIONS for CORS. REST errors have the form `{"error": {"code": "...", "message": "...", "hint": "..."}}`. Fix the request on HTTP 400 instead of retrying it unchanged.

## Read llms.txt and Markdown

| Resource | Contents |
| --- | --- |
| `https://www.webcentive.com/llms.txt` | Main index for agents |
| `https://www.webcentive.com/api/llms.txt` | API, OpenAPI, and MCP index |
| `https://www.webcentive.com/docs/llms.txt` | API documentation index |
| `https://www.webcentive.com/llms-full.txt` | Longer index of categories and links |
| `https://www.webcentive.com/sitemap.xml` | Sitemap of category pages and Text Only versions |
| `https://www.webcentive.com/schemamap.xml` | Schema feed index pointing to `https://www.webcentive.com/schema-feed.jsonl` |

```bash
# Content negotiation
curl -s -H 'Accept: text/markdown' https://www.webcentive.com/shopsolar/

# Direct Markdown URLs
curl -s https://www.webcentive.com/index.md
curl -s https://www.webcentive.com/shopsolar/index.md
curl -s https://www.webcentive.com/entertainment.md
curl -s https://www.webcentive.com/entertainment.html.md
```

- For a URL ending in `/` (including the homepage), append `index.md`.
- For a URL ending in `.html`, replace `.html` with `.md` or append `.md`. Do not drop the slash from a directory URL and append `.md`: `https://www.webcentive.com/shopsolar.md` returns 404.
- Not every page has Markdown. Check for a successful status and a `text/markdown` `Content-Type`; otherwise fetch the original HTML.
- Some AI user agents receive Markdown automatically. Send `Accept: text/html` to request HTML explicitly.
- Key any content cache on the URL and request representation, because responses vary by `Accept` and sometimes `User-Agent`.

## Respect rate limits

- Prefer static files and cache results in your application.
- Per client IP, the documented limits are about 60 requests per 60 seconds for MCP and news, and about 120 per 60 seconds for `/api/v1/categories`. The MCP `robots_check` tool is limited to 20 calls per 10 minutes per client IP; fetched robots.txt files are cached for 1 hour.
- Read `RateLimit` and `RateLimit-Policy` headers when present. Slow down as `remaining` approaches zero.
- On HTTP 429, honor `Retry-After` and cap the number of retries.
- For crawlers, follow [https://www.webcentive.com/robots.txt](https://www.webcentive.com/robots.txt): general crawlers have `Crawl-delay: 10`, and `/twiki/`, `/private/`, and `/cgi-bin/` are disallowed. The content signals are `search=yes, ai-input=yes, ai-train=no`. Use the published MCP endpoint for individual requests only.

## Verify the integration

1. Request `GET https://www.webcentive.com/cgi-bin/mcp/status.cgi` and confirm `"status": "ok"`.
2. Call MCP `tools/list` and then `search_directory` with `{"query": "rain barrels", "limit": 2}`.
3. Request `/api/v1/categories?limit=2` and follow one `next_cursor`.
4. Fetch `/shopsolar/index.md` and confirm the response is Markdown.
