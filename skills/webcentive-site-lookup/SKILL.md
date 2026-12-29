---
name: webcentive-site-lookup
description: Look up a domain with Webcentive's read-only site_lookup MCP tool to see where Webcentive lists it and to get WHOIS, Wayback Machine history, Google Safe Browsing, and site search links. Use when the user asks about a specific website or domain, wants to check whether Webcentive lists it, or wants to research a site without visiting it.
license: MIT
compatibility: Requires internet access and either an MCP client or an HTTP client such as curl.
metadata:
  author: Webcentive
  version: "1.0.0"
---

# Webcentive site lookup

Webcentive shows lookup links next to its directory listings. The `site_lookup` tool on the Webcentive MCP server returns those links for a domain and reports where Webcentive lists that domain. Calling the tool does not require visiting the domain itself.

## Steps

1. Extract the domain from the user's input. Prefer a bare domain such as `epa.gov`. The server also accepts and normalizes ordinary HTTP(S) URLs: for example, `https://www.epa.gov/watersense` becomes `epa.gov`.
2. Call `site_lookup` with a `domain` argument between 3 and 253 characters. No other arguments are accepted.
3. Read `result.structuredContent`, or the text in `result.content`. Check for a JSON-RPC `error` or `result.isError`.
4. Report the Webcentive listings and the lookup links that are relevant to the user's question.

## Call the tool

The public MCP server (`com.webcentive/mcp`) uses stateless Streamable HTTP and needs no authentication.

```bash
curl -s https://www.webcentive.com/cgi-bin/mcp/mcp.cgi \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/call","params":{"name":"site_lookup","arguments":{"domain":"epa.gov"}}}'
```

Normalize input before calling, and if a domain or URL comes from an untrusted source, pass only the hostname and encode it as valid JSON. Avoid inserting untrusted text directly into a shell command.

## Interpret the result

| Field | Meaning |
| --- | --- |
| `domain` | The normalized domain. |
| `listed` | `true` if Webcentive lists the domain; otherwise `false`. |
| `listings` | Webcentive entries for the domain. Each has `name`, `url`, `category`, and `category_url`. |
| `lookups.whois` | WHOIS page for domain registration information. |
| `lookups.history` | Wayback Machine history of the domain. |
| `lookups.safety` | Google Safe Browsing check for the domain. |
| `lookups.sitesearch` | Webcentive's site search link for the domain. |

For `epa.gov`, the lookup links are:

- WHOIS: `https://www.whois.com/whois/epa.gov`
- History: `https://web.archive.org/web/*/epa.gov`
- Google Safe Browsing: `https://transparencyreport.google.com/safe-browsing/search?url=epa.gov`
- Site search: `https://www.webcentive.com/usa/sitesearch/epa.gov`

These are links, not the contents of those services. The tool does not return the registrant, archive dates, or a safety verdict.

## Go further when needed

- If the user asks who owns the domain, open `lookups.whois`.
- If the user asks about the site's history, open `lookups.history`.
- If the user asks whether the site is flagged as dangerous, check `lookups.safety`.
- If the user wants to search within the site, use `lookups.sitesearch`
- If the user wants other websites on the same subject, use the `search_directory` tool instead.

Only fetch the linked services that the question requires. If the domain may be unsafe, do not download files from it or visit it directly.

## Report the findings

- Start with the normalized domain and whether Webcentive lists it.
- Name the relevant Webcentive categories and link to them. If there are many listings, summarize the count and show the most relevant ones.
- Include the useful lookup links.
- Distinguish between links you actually checked and links you only provided. Do not claim a site is safe, or state its owner or history, without checking the corresponding source.

## Edge cases

- **Not listed:** `listed: false` with an empty `listings` array only means Webcentive does not list the domain. Lookup links are still returned. Absence from the directory does not mean the site is unsafe.
- **Listed:** A listing is not a guarantee that the site is currently safe or accurate.
- **Specific page on a site:** The lookup is for the domain. Compare the user's page with each listing's `url` if they need to know whether that exact page is listed.
- **Invalid input:** If the input is not a domain (for example, a company name or a topic), ask for the domain or use `search_directory` to find sites by keyword.

## Limits

Make one lookup per domain per task and reuse the result. Keep to about 60 MCP requests per minute per client IP. On HTTP 429, wait for the `Retry-After` period before retrying.
