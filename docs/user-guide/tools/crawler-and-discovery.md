# Site Crawler & Surface Discovery

> [!NOTE]
> Nova AI Workspace includes a built-in website crawler, persistent site URL index, and in-page surface explorer. Agents can map routes across a site in hidden background WebViews, compare crawls over time, and reveal hidden UI states without leaving the browser.

---

## 1. Autonomous Site Crawling (`nova.crawl_*`)

* **Start & Control:** [`nova.crawl_start`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-start.md) runs a breadth-first search (BFS) from a root URL using 1 to 3 isolated hidden WebViews (or a visible tab in `live_tab` mode), with per-origin rate limiting and circuit breakers. Monitor progress with [`nova.crawl_status`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-status.md), adjust limits mid-flight with [`nova.crawl_update`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-update.md), or stop cleanly with [`nova.crawl_stop`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-stop.md).
* **Results, Links & Verification:** Read paginated page results with [`nova.crawl_results`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-results.md), extract links from an active tab with [`nova.crawl_links`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-links.md), and run targeted non-traversal checks on specific URLs with [`nova.crawl_verify`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-verify.md).
* **History & Diffs:** List past crawl jobs via [`nova.crawl_history`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-history.md) and compare two completed crawls of the same site via [`nova.crawl_diff`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-diff.md) to spot added, removed, or changed pages.

---

## 2. Persistent Site URL Index & Surface Explorer

* **Site URL Index:** [`nova.site_urls`](../../mcp-reference/tools/crawler-and-discovery/nova-site-urls.md) queries the persistent index (`crawl.db`) for known routes and utility scores; [`nova.site_urls_report`](../../mcp-reference/tools/crawler-and-discovery/nova-site-urls-report.md) records live navigation observations (new pages, 404s, redirects); [`nova.discovery_reset_scope`](../../mcp-reference/tools/crawler-and-discovery/nova-discovery-reset-scope.md) clears persisted crawl history and indexes for a site scope.
* **In-Page Surface Explorer ([`nova.explore_surface`](../../mcp-reference/tools/crawler-and-discovery/nova-explore-surface.md)):** Discovers interactive UI triggers (buttons, tabs, accordions) in an active tab and safely activates, hovers, or closes them to reveal DOM states that no URL reaches.

---

## 3. Summary Tool Matrix

| Tool | Focus | Primary Use Case |
| :--- | :--- | :--- |
| [`nova.crawl_start`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-start.md) | BFS Crawler | Start a background site crawl in hidden WebViews. |
| [`nova.crawl_status`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-status.md) / [`nova.crawl_update`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-update.md) / [`nova.crawl_stop`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-stop.md) | Job Control | Monitor, tune, or stop a running crawl. |
| [`nova.crawl_results`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-results.md) / [`nova.crawl_links`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-links.md) / [`nova.crawl_verify`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-verify.md) | Extraction & Checks | Read crawl results, extract tab links, or verify specific URLs. |
| [`nova.crawl_history`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-history.md) / [`nova.crawl_diff`](../../mcp-reference/tools/crawler-and-discovery/nova-crawl-diff.md) | History & Diffs | Inspect past crawls and diff two crawls of the same site. |
| [`nova.site_urls`](../../mcp-reference/tools/crawler-and-discovery/nova-site-urls.md) / [`nova.site_urls_report`](../../mcp-reference/tools/crawler-and-discovery/nova-site-urls-report.md) / [`nova.discovery_reset_scope`](../../mcp-reference/tools/crawler-and-discovery/nova-discovery-reset-scope.md) | Site URL Index | Query, update, or reset the persistent URL index. |
| [`nova.explore_surface`](../../mcp-reference/tools/crawler-and-discovery/nova-explore-surface.md) | Surface Explorer | Discover and trigger hidden in-page UI states. |

---

## 4. Related Documentation

* **[Crawler & Discovery Architecture](../../core-features/crawler-and-discovery/README.md)** — Deep dive into crawl pools, rate pacing, and `crawl.db`.
* **[Crawler & Discovery Tool Reference](../../mcp-reference/tools/crawler-and-discovery/README.md)** — Full parameter schemas for all 13 tools.
* **[Tools Overview](README.md)** — Master hub for all built-in workspace tools.
