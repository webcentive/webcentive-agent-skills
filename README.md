# Webcentive Agent Skills

Agent skills for [Webcentive](https://www.webcentive.com/), an open, hand-maintained web directory online since 1998. Webcentive organizes useful websites by category, with a focus on home building and off-grid energy alongside many other topics. The directory is free to read, and its MCP server and REST API require no account or API key.

## Install

```bash
npx skills add webcentive/webcentive-agent-skills
```

Install a single skill:

```bash
npx skills add webcentive/webcentive-agent-skills --skill webcentive-directory-search
```

Clients that support [Agent Plugins](https://agent-plugins.org/specification) can load this repository as one plugin. The client reads [`plugin.json`](plugin.json), discovers the skills in `skills/`, and connects to the MCP server defined in [`mcp.json`](mcp.json). Installing skills alone with the command above does not connect the MCP server; each skill also explains how to call it directly.

## Skills

| Skill | Use it to |
| --- | --- |
| [`webcentive-directory-search`](skills/webcentive-directory-search/SKILL.md) | Find recommended websites on a topic and browse directory categories. |
| [`webcentive-site-lookup`](skills/webcentive-site-lookup/SKILL.md) | See where Webcentive lists a domain and get WHOIS, Wayback Machine, Google Safe Browsing, and site search links. |
| [`webcentive-api-and-mcp`](skills/webcentive-api-and-mcp/SKILL.md) | Build an integration with the MCP server, the REST API, or Webcentive's Markdown pages. |
| [`webcentive-request-info`](skills/webcentive-request-info/SKILL.md) | See what a web server receives from you: IP address, user agent, headers, protocol, and HTTPS. |

See [AGENTS.md](AGENTS.md) for a single reference for AI coding agents.

## MCP server

- **Registry name:** `com.webcentive/mcp` in the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.webcentive)
- **Endpoint:** `https://www.webcentive.com/cgi-bin/mcp/mcp.cgi`
- **Transport:** Streamable HTTP, stateless, no authentication
- **Tools:** `list_categories`, `search_directory`, `site_lookup`, `tiktok_recent`, `my_request_info`, `find_official_x`, `robots_check` (all read-only)

Connect from Claude Code:

```bash
claude mcp add --transport http webcentive https://www.webcentive.com/cgi-bin/mcp/mcp.cgi
```

## REST API

```bash
curl -s 'https://www.webcentive.com/api/v1/categories?limit=2'
curl -s 'https://www.webcentive.com/api/v1/news?cat=firewalls'
curl -s 'https://www.webcentive.com/api/v1/whoami'
```

`GET /api/v1/categories` lists categories that have a Today News feed, with optional `limit` and `cursor` pagination. `GET /api/v1/news?cat=<slug>` returns the news feed for one of those categories. `GET /api/v1/whoami` returns what the server sees about your own request (IP address, user agent, headers, protocol, HTTPS, and server time) as JSON. To browse the full web directory, use the MCP `list_categories` tool. The full contract is in [openapi.json](https://www.webcentive.com/openapi.json), and the [API documentation](https://www.webcentive.com/docs/) describes errors and rate limits.

## Markdown and other static resources

```bash
curl -s https://www.webcentive.com/llms.txt
curl -s https://www.webcentive.com/shopsolar/index.md
curl -s -H 'Accept: text/markdown' https://www.webcentive.com/entertainment.html
```

Many directory pages have a lightweight Markdown version. `llms.txt` is the starting index for agents.

## Responsible use

Cache responses and avoid crawling the whole site. See [robots.txt](https://www.webcentive.com/robots.txt) before fetching multiple pages. The documented limits are about 60 requests per minute for MCP and news, and 120 per minute for the categories API, per client IP. The MCP `robots_check` tool is limited to 20 calls per 10 minutes per client IP.

## License

The contents of this repository are released under the [MIT License](LICENSE). Linked third-party websites remain subject to their own terms.
