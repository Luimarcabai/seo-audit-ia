---
name: seo-page
description: >
  Deep single-page SEO analysis covering on-page elements, content quality,
  technical meta tags, schema, images, and performance. Use when user says
  "analyze this page", "check page SEO", "single URL", "check this page",
  "page analysis", or provides a single URL for review.
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "1.7.0"
  category: seo
---

# Single Page SEO Analysis

## How to Fetch the Page

Use Claude Code native tools to retrieve the page content:

1. **Primary**: `WebFetch` tool with the target URL to get the full HTML
2. **Fallback**: `mcp__dataforseo-server__on_page_content_parsing` to parse the page content
3. **Browser fallback**: If JS-rendered, use `mcp__Claude_in_Chrome__read_page` or `mcp__Claude_in_Chrome__get_page_text`

Once you have the HTML, analyze everything below from the retrieved content.

## What to Analyze

### On-Page SEO
- Title tag: 50-60 characters, includes primary keyword, unique
- Meta description: 150-160 characters, compelling, includes keyword
- H1: exactly one, matches page intent, includes keyword
- H2-H6: logical hierarchy (no skipped levels), descriptive
- URL: short, descriptive, hyphenated, no parameters
- Internal links: sufficient, relevant anchor text, no orphan pages
- External links: to authoritative sources, reasonable count

### Content Quality
- Word count vs page type minimums (blog >1200, landing >600, product >300)
- Readability: Flesch Reading Ease score, grade level
- Keyword density: natural (1-3%), semantic variations present
- E-E-A-T signals: author bio, credentials, first-hand experience markers
- Content freshness: publication date, last updated date

### Technical Elements
- Canonical tag: present, self-referencing or correct
- Meta robots: index/follow unless intentionally blocked
- Open Graph: og:title, og:description, og:image, og:url
- Twitter Card: twitter:card, twitter:title, twitter:description
- Hreflang: if multi-language, correct implementation

### Schema Markup
- Detect all types (JSON-LD preferred)
- Validate required properties
- Identify missing opportunities
- NEVER recommend HowTo (deprecated) or FAQ (restricted to gov/health)

### Images
- Alt text: present, descriptive, includes keywords where natural
- File size: flag >200KB (warning), >500KB (critical)
- Format: recommend WebP/AVIF over JPEG/PNG
- Dimensions: width/height set for CLS prevention
- Lazy loading: loading="lazy" on below-fold images

### Core Web Vitals (reference only, not measurable from HTML alone)
- Flag potential LCP issues (huge hero images, render-blocking resources)
- Flag potential INP issues (heavy JS, no async/defer)
- Flag potential CLS issues (missing image dimensions, injected content)

## Output

### Page Score Card
```
Overall Score: XX/100

On-Page SEO:     XX/100  ████████░░
Content Quality: XX/100  ██████████
Technical:       XX/100  ███████░░░
Schema:          XX/100  █████░░░░░
Images:          XX/100  ████████░░
```

### Issues Found
Organized by priority: Critical -> High -> Medium -> Low

Each issue includes:
- What is wrong
- Why it matters (impact on ranking/UX)
- How to fix it (specific, actionable)

### Recommendations
Specific, actionable improvements with expected impact

### Schema Suggestions
Ready-to-use JSON-LD code for detected opportunities

## MCP Enrichment (Optional)

When MCP tools are available, enrich the analysis with live data. All MCP calls are optional -- if a tool is unavailable or fails, skip it and continue with HTML-only analysis.

### DataForSEO Tools
| Tool | Purpose |
|------|---------|
| `mcp__dataforseo-server__serp_organic_live_advanced` | Check current SERP position for the page's target keyword |
| `mcp__dataforseo-server__backlinks_summary` | Get backlink count, referring domains, spam score |
| `mcp__dataforseo-server__backlinks_anchors` | Analyze anchor text distribution |
| `mcp__dataforseo-server__on_page_content_parsing` | Parse page content when WebFetch is insufficient |
| `mcp__dataforseo-server__on_page_lighthouse` | Get Lighthouse performance metrics |
| `mcp__dataforseo-server__on_page_instant_pages` | Quick on-page technical checks |
| `mcp__dataforseo-server__dataforseo_labs_google_keyword_overview` | Keyword difficulty and search volume for target keyword |

### WordPress MCP Tools (for WordPress sites)
| Tool | Purpose |
|------|---------|
| `mcp__mcp-wordpress__wp_seo_analyze_content` | Analyze SEO content quality via WP API |
| `mcp__mcp-wordpress__wp_seo_get_live_data` | Get live SEO data from the WordPress site |
| `mcp__mcp-wordpress__wp_seo_validate_schema` | Validate schema markup on the page |
| `mcp__mcp-wordpress__wp_seo_suggest_internal_links` | Get internal linking suggestions |
| `mcp__mcp-wordpress__wp_seo_generate_schema` | Generate schema markup for the page |
| `mcp__mcp-wordpress__wp_seo_generate_metadata` | Generate optimized meta title/description |
| `mcp__mcp-wordpress__wp_get_post` / `wp_get_page` | Get raw post/page data for deeper analysis |

### Google Search Console Tools
| Tool | Purpose |
|------|---------|
| `mcp__gsc-server__get_search_by_page_query` | Get real search queries driving traffic to this page |
| `mcp__gsc-server__inspect_url_enhanced` | Check indexing status, mobile usability, rich results |
| `mcp__gsc-server__get_search_analytics` | Historical performance data for the page |

### Google Analytics Tools
| Tool | Purpose |
|------|---------|
| `mcp__ga4-server__get_ga4_data` | Get page-level engagement metrics (bounce rate, time on page, conversions) |

### Enrichment Sequence
When MCP tools are available, follow this order:
1. Fetch page HTML (WebFetch or DataForSEO content parsing)
2. Run core HTML analysis (always -- no MCP required)
3. If WordPress site detected: call `wp_seo_analyze_content` and `wp_seo_get_live_data`
4. If DataForSEO available: call `serp_organic_live_advanced` with target keyword + `backlinks_summary`
5. If GSC available: call `get_search_by_page_query` for real query data
6. Merge all data into the final score card and recommendations

## Graceful Degradation

This skill MUST work at three levels:

| Level | Available Tools | What You Get |
|-------|----------------|--------------|
| **Full** | WebFetch + all MCP tools | Complete analysis with live SERP data, backlinks, GSC queries, WP integration |
| **Standard** | WebFetch only (no MCP) | Full HTML analysis: on-page, content, technical, schema, images, CWV flags |
| **Minimal** | User pastes HTML | Same as Standard but from provided markup instead of fetched URL |

Rules:
- NEVER fail because an MCP tool is unavailable. Skip it and note what was skipped.
- NEVER ask the user to install tools. Work with what is available.
- ALWAYS produce the score card and recommendations, even at Minimal level.
- If WebFetch fails, try DataForSEO content parsing. If that fails, try Chrome MCP. If all fail, ask user to paste the HTML.

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable (DNS failure, connection refused) | Report the error clearly. Do not guess page content. Try alternative fetch methods (DataForSEO, Chrome MCP). If all fail, ask user to paste HTML. |
| Page requires authentication (401/403) | Report that the page is behind authentication. Suggest the user provide the rendered HTML directly or use `mcp__Claude_in_Chrome__read_page` if they have the page open. |
| JavaScript-rendered content (empty body in HTML) | Try `mcp__Claude_in_Chrome__read_page` for browser-rendered content. If unavailable, note that results may be incomplete and flag JS-rendering as a potential SEO issue. |
| MCP tool returns error or timeout | Log which tool failed, skip that enrichment, continue analysis. Note in output: "Skipped: [tool] -- [reason]". |
| WordPress site but no WP MCP available | Analyze as a regular site. Note that WordPress-specific recommendations could be provided with WP MCP tools. |
