---
name: seo-sitemap
description: >
  Analyze existing XML sitemaps or generate new ones with industry templates.
  Validates format, URLs, and structure. Use when user says "sitemap",
  "generate sitemap", "sitemap issues", or "XML sitemap".
user-invokable: true
argument-hint: "[url or generate]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "1.7.0"
  category: seo
---

# Sitemap Analysis & Generation

## Graceful Degradation

If an MCP tool is unavailable, skip that enrichment and note the limitation in the report. Never error out. Always produce the best possible analysis with the tools available, clearly marking which checks were skipped and why.

## MCP Enrichment (Optional)

When available, use these MCP tools to enhance the analysis:

- **GSC Sitemaps** (`mcp__gsc-server__get_sitemaps`, `mcp__gsc-server__get_sitemap_details`, `mcp__gsc-server__submit_sitemap`, `mcp__gsc-server__list_sitemaps_enhanced`, `mcp__gsc-server__manage_sitemaps`): Fetch sitemap status from Google Search Console, check indexing coverage, and submit new sitemaps.
- **GSC URL Inspection** (`mcp__gsc-server__inspect_url_enhanced`, `mcp__gsc-server__batch_url_inspection`): Validate whether sitemap URLs are actually indexed by Google.
- **GSC Indexing Issues** (`mcp__gsc-server__check_indexing_issues`): Detect indexing problems that affect sitemap effectiveness.
- **DataForSEO On-Page** (`mcp__dataforseo-server__on_page_instant_pages`, `mcp__dataforseo-server__on_page_content_parsing`): Crawl site pages to compare against sitemap and detect missing URLs.
- **WordPress** (`mcp__mcp-wordpress__wp_list_posts`, `mcp__mcp-wordpress__wp_list_pages`): Pull all published content from WordPress to validate sitemap completeness.
- **WebFetch**: Fetch and parse raw sitemap XML from URLs.

If none of these MCP tools are available, perform the analysis based on provided sitemap XML content or manual URL checks, and note which validations were skipped.

## Mode 1: Analyze Existing Sitemap

### Validation Checks
- Valid XML format
- URL count <50,000 per file (protocol limit)
- All URLs return HTTP 200
- `<lastmod>` dates are accurate (not all identical)
- No deprecated tags: `<priority>` and `<changefreq>` are ignored by Google
- Sitemap referenced in robots.txt
- Compare crawled pages vs sitemap; flag missing pages

### Quality Signals
- Sitemap index file if >50k URLs
- Split by content type (pages, posts, images, videos)
- No non-canonical URLs in sitemap
- No noindexed URLs in sitemap
- No redirected URLs in sitemap
- HTTPS URLs only (no HTTP)

### Common Issues
| Issue | Severity | Fix |
|-------|----------|-----|
| >50k URLs in single file | Critical | Split with sitemap index |
| Non-200 URLs | High | Remove or fix broken URLs |
| Noindexed URLs included | High | Remove from sitemap |
| Redirected URLs included | Medium | Update to final URLs |
| All identical lastmod | Low | Use actual modification dates |
| Priority/changefreq used | Info | Can remove (ignored by Google) |

## Mode 2: Generate New Sitemap

### Process
1. Ask for business type (or auto-detect from existing site)
2. Interactive structure planning with user
3. Apply quality gates:
   - WARNING at 30+ location pages (require 60%+ unique content)
   - HARD STOP at 50+ location pages (require justification)
4. Generate valid XML output
5. Split at 50k URLs with sitemap index
6. Generate STRUCTURE.md documentation

### Safe Programmatic Pages (OK at scale)
- Integration pages (with real setup docs)
- Template/tool pages (with downloadable content)
- Glossary pages (200+ word definitions)
- Product pages (unique specs, reviews)
- User profile pages (user-generated content)

### Penalty Risk (avoid at scale)
- Location pages with only city name swapped
- "Best [tool] for [industry]" without industry-specific value
- "[Competitor] alternative" without real comparison data
- AI-generated pages without human review and unique value

## Sitemap Format

### Standard Sitemap
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://example.com/page</loc>
    <lastmod>2026-02-07</lastmod>
  </url>
</urlset>
```

### Sitemap Index (for >50k URLs)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<sitemapindex xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <sitemap>
    <loc>https://example.com/sitemap-pages.xml</loc>
    <lastmod>2026-02-07</lastmod>
  </sitemap>
  <sitemap>
    <loc>https://example.com/sitemap-posts.xml</loc>
    <lastmod>2026-02-07</lastmod>
  </sitemap>
</sitemapindex>
```

## Quality Gates Summary

| Gate | Threshold | Action |
|------|-----------|--------|
| Max URLs per file | 50,000 | Auto-split with sitemap index |
| Location pages warning | 30+ | Require 60%+ unique content proof |
| Location pages hard stop | 50+ | Require explicit justification |
| Non-200 URLs | Any | Flag for removal |
| Noindex in sitemap | Any | Flag for removal |

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report the HTTP status code and suggest checking if the site is live. |
| No sitemap found | Check common locations (/sitemap.xml, /sitemap_index.xml, robots.txt reference) before reporting "not found". |
| Invalid XML format | Report specific parsing errors with line numbers if possible. |
| Rate limiting detected | Back off and report partial results with a note about retry timing. |
| MCP tool unavailable | Skip that enrichment step, note it in the report, and continue with remaining checks. Never error out. |

## MCP Data Availability

Include this table in every report:

| Source | Status | Notes |
|--------|--------|-------|
| GSC Sitemaps | Available / Skipped | ... |
| GSC URL Inspection | Available / Skipped | ... |
| GSC Indexing Issues | Available / Skipped | ... |
| DataForSEO On-Page | Available / Skipped | ... |
| WordPress Content | Available / Skipped | ... |
| WebFetch | Available / Skipped | ... |

## Output

### For Analysis
- Validation report with all checks and their pass/fail status
- Issues list with severity
- MCP Data Availability table
- Prioritized recommendations

### For Generation
- `sitemap.xml` (or split files with index)
- `STRUCTURE.md`: site architecture documentation
- URL count and organization summary
