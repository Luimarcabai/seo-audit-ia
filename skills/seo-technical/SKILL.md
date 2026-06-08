---
name: seo-technical
description: >
  Technical SEO audit across 9 categories: crawlability, indexability, security,
  URL structure, mobile, Core Web Vitals, structured data, JavaScript rendering,
  and IndexNow protocol. Use when user says "technical SEO", "technical audit",
  "crawl issues", "crawlability", "indexability", "robots.txt", "Core Web Vitals",
  "CWV audit", "site speed", "security headers", "mobile SEO", "JS rendering",
  "URL structure", "IndexNow", "Lighthouse audit", "page speed".
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "1.8.0"
  category: seo
---

# Technical SEO Audit

> **Graceful degradation policy:** If an MCP tool is unavailable, skip that enrichment and note the limitation in the report. Never error out. The skill works fully with native Claude Code tools alone; MCP tools are optional enrichments.

## Tools & Data Collection

### Native Tools (always available)
- `WebFetch` -- fetch raw HTML, headers, status codes, robots.txt, sitemaps
- `Bash` -- run `curl` for header inspection, `npx lighthouse` for lab audits, DNS checks
- `WebSearch` -- verify indexation status, search for cached pages
- `Read` / `Grep` -- analyze local project source code for SSR/CSR detection

### MCP Tools (optional enrichment)
See the "MCP Enrichment" section at the end for the full list.

## Categories

### 1. Crawlability
- robots.txt: exists, valid, not blocking important resources
- XML sitemap: exists, referenced in robots.txt, valid format
- Noindex tags: intentional vs accidental
- Crawl depth: important pages within 3 clicks of homepage
- JavaScript rendering: check if critical content requires JS execution
- Crawl budget: for large sites (>10k pages), efficiency matters

#### AI Crawler Management

As of 2025-2026, AI companies actively crawl the web to train models and power AI search. Managing these crawlers via robots.txt is a critical technical SEO consideration.

**Known AI crawlers:**

| Crawler | Company | robots.txt token | Purpose |
|---------|---------|-----------------|---------|
| GPTBot | OpenAI | `GPTBot` | Model training |
| ChatGPT-User | OpenAI | `ChatGPT-User` | Real-time browsing |
| ClaudeBot | Anthropic | `ClaudeBot` | Model training |
| PerplexityBot | Perplexity | `PerplexityBot` | Search index + training |
| Bytespider | ByteDance | `Bytespider` | Model training |
| Google-Extended | Google | `Google-Extended` | Gemini training (NOT search) |
| CCBot | Common Crawl | `CCBot` | Open dataset |

**Key distinctions:**
- Blocking `Google-Extended` prevents Gemini training use but does NOT affect Google Search indexing or AI Overviews (those use `Googlebot`)
- Blocking `GPTBot` prevents OpenAI training but does NOT prevent ChatGPT from citing your content via browsing (`ChatGPT-User`)
- ~3-5% of websites now use AI-specific robots.txt rules

**Example -- selective AI crawler blocking:**
```
# Allow search indexing, block AI training crawlers
User-agent: GPTBot
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: Bytespider
Disallow: /

# Allow all other crawlers (including Googlebot for search)
User-agent: *
Allow: /
```

**Recommendation:** Consider your AI visibility strategy before blocking. Being cited by AI systems drives brand awareness and referral traffic.

### 2. Indexability
- Canonical tags: self-referencing, no conflicts with noindex
- Duplicate content: near-duplicates, parameter URLs, www vs non-www
- Thin content: pages below minimum word counts per type
- Pagination: rel=next/prev or load-more pattern
- Hreflang: correct for multi-language/multi-region sites
- Index bloat: unnecessary pages consuming crawl budget

### 3. Security
- HTTPS: enforced, valid SSL certificate, no mixed content
- Security headers:
  - Content-Security-Policy (CSP)
  - Strict-Transport-Security (HSTS)
  - X-Frame-Options
  - X-Content-Type-Options
  - Referrer-Policy
- HSTS preload: check preload list inclusion for high-security sites

### 4. URL Structure
- Clean URLs: descriptive, hyphenated, no query parameters for content
- Hierarchy: logical folder structure reflecting site architecture
- Redirects: no chains (max 1 hop), 301 for permanent moves
- URL length: flag >100 characters
- Trailing slashes: consistent usage

### 4b. Internal Linking Architecture

Analyze internal link distribution by page type and detect structural issues:

**By page type:**
| Page Type | Expected Internal Links | Check |
|-----------|----------------------|-------|
| Homepage | Links to all main categories/services | Count and verify |
| Category/Service pages | Links to subcategories + breadcrumb to home | Verify bidirectional |
| Subcategory pages | Links to products/posts + breadcrumb chain | Verify depth |
| Blog posts | Links to related posts + transactional pages | Count and verify |
| Footer | Key pages, legal, sitemap | Verify no orphans |

**Detection checks:**
- Internal links pointing to redirects (301/302) — should link to final URL
- Internal links pointing to 404 pages — broken internal links
- Click depth of important pages: flag any page >3 clicks from homepage
- Orphan pages: pages with 0 internal links pointing to them (cross-reference with sitemap)
- Link equity distribution: pages with high backlinks but few internal links FROM them (wasted equity)

**Tools:**
- `WebFetch` to crawl and extract internal links from key pages
- `mcp__dataforseo-server__on_page_instant_pages` for status codes and redirect chains
- `mcp__gsc-server__get_search_analytics` with page dimension to identify high-value pages

### 5. Mobile Optimization

Google uses mobile-first indexing exclusively (100% complete as of July 5, 2024). Mobile is the primary version Google evaluates.

**Basic checks:**
- Responsive design: viewport meta tag, responsive CSS
- Touch targets: minimum 48x48px with 8px spacing
- Font size: minimum 16px base
- No horizontal scroll
- Content parity: same content on mobile and desktop

**Advanced mobile analysis:**
- CWV mobile vs desktop: compare Lighthouse scores for both. Flag if mobile LCP >2x desktop LCP.
- Viewport rendering: use browser MCP (Claude in Chrome) if available to screenshot mobile viewport (375x812 iPhone viewport)
- Font legibility: flag if base font <14px on mobile
- Contrast ratio: WCAG AA minimum (4.5:1 for normal text, 3:1 for large text)
- Tap target spacing: flag overlapping interactive elements
- Mobile popup/interstitial: detect intrusive interstitials that violate Google's mobile interstitial penalty (since Jan 2017)

**Mobile-specific MCP enrichment:**
| Tool | Purpose |
|------|---------|
| `mcp__dataforseo-server__on_page_lighthouse` | Run with `strategy: "mobile"` for mobile-specific scores |
| `mcp__Claude_Preview__preview_start` or `mcp__Claude_in_Chrome__computer` | Render page at mobile viewport for visual inspection |
| `mcp__gsc-server__get_search_analytics` with device filter | Compare mobile vs desktop CTR, position, clicks |

**Mobile diagnostic table (output):**
| Metric | Desktop | Mobile | Gap | Status |
|--------|---------|--------|-----|--------|
| LCP | Xs | Ys | +Zs | pass/warn/fail |
| INP | Xms | Yms | +Zms | pass/warn/fail |
| CLS | X | Y | +Z | pass/warn/fail |
| Lighthouse Performance | X | Y | -Z | pass/warn/fail |

### 6. Core Web Vitals

| Metric | Good | Needs Improvement | Poor |
|--------|------|-------------------|------|
| LCP (Largest Contentful Paint) | <=2.5s | 2.5s-4.0s | >4.0s |
| INP (Interaction to Next Paint) | <=200ms | 200ms-500ms | >500ms |
| CLS (Cumulative Layout Shift) | <=0.1 | 0.1-0.25 | >0.25 |

- INP replaced FID on March 12, 2024. FID was fully removed from all Chrome tools on September 9, 2024. Do NOT reference FID anywhere.
- Evaluation uses 75th percentile of real user data.
- Use `mcp__dataforseo-server__on_page_lighthouse` for Lighthouse scores, or fall back to `Bash` with `npx lighthouse <url> --output json`.
- Use `mcp__gsc-server__get_performance_overview` for field CWV data from Search Console if available.

#### LCP Subparts (diagnostic breakdown)

| Subpart | What It Measures | Target |
|---------|------------------|--------|
| TTFB | Server response time | <800ms |
| Resource Load Delay | TTFB to resource request start | Minimize |
| Resource Load Time | Download time for LCP resource | Depends on size |
| Element Render Delay | Resource loaded to rendered | Minimize |

### 7. Structured Data
- Detection: JSON-LD (preferred), Microdata, RDFa
- Validation against Google's supported types
- See seo-schema skill for full analysis

### 8. JavaScript Rendering
- Check if content visible in initial HTML vs requires JS
- Identify client-side rendered (CSR) vs server-side rendered (SSR)
- Flag SPA frameworks (React, Vue, Angular) that may cause indexing issues
- Verify dynamic rendering setup if applicable

#### JavaScript SEO: Canonical & Indexing Guidance (December 2025)

1. **Canonical conflicts:** If a canonical tag in raw HTML differs from one injected by JavaScript, Google may use EITHER one. Ensure canonical tags are identical between server-rendered HTML and JS-rendered output.
2. **noindex with JavaScript:** If raw HTML contains `<meta name="robots" content="noindex">` but JavaScript removes it, Google MAY still honor the noindex from raw HTML. Serve correct robots directives in the initial HTML response.
3. **Non-200 status codes:** Google does NOT render JavaScript on pages returning non-200 HTTP status codes. Any content or meta tags injected via JS on error pages will be invisible to Googlebot.
4. **Structured data in JavaScript:** Product, Article, and other structured data injected via JS may face delayed processing. For time-sensitive structured data (especially e-commerce Product markup), include it in the initial server-rendered HTML.

**Best practice:** Serve critical SEO elements (canonical, meta robots, structured data, title, meta description) in the initial server-rendered HTML rather than relying on JavaScript injection.

### 9. IndexNow Protocol
- Check if site supports IndexNow for Bing, Yandex, Naver
- Supported by search engines other than Google
- Recommend implementation for faster indexing on non-Google engines

## Execution Procedure

1. **Fetch basics** -- Use `WebFetch` to retrieve the target URL, robots.txt (`/robots.txt`), and sitemap (`/sitemap.xml`). Inspect HTTP response headers for security headers and redirect behavior.
2. **Crawlability analysis** -- Parse robots.txt directives, validate sitemap format, check for noindex tags in HTML, review AI crawler rules.
3. **Indexability analysis** -- Check canonical tags, detect duplicate content signals, review pagination, check hreflang if multi-language.
4. **Security check** -- Verify HTTPS enforcement, evaluate security headers from step 1, check for mixed content in HTML source.
5. **URL structure review** -- Analyze internal links for URL patterns, redirect chains, length, and consistency.
5b. **Internal linking analysis** -- Extract internal links from homepage and key pages. Check for links to redirects/404s. Calculate click depth for important pages. Identify orphan pages.
6. **Mobile check** -- Inspect viewport meta tag, check for responsive CSS patterns, validate touch target sizes. Run Lighthouse mobile if available. Compare CWV mobile vs desktop. Use browser MCP for mobile screenshot if available.
7. **Core Web Vitals** -- Run Lighthouse via MCP or CLI. Cross-reference with CrUX field data if GSC MCP is available.
8. **Structured data** -- Extract and validate JSON-LD/Microdata from HTML source.
9. **JS rendering** -- Compare raw HTML content vs what requires JS. Flag CSR frameworks.
10. **IndexNow** -- Check for IndexNow key file and integration.
11. **Compile report** -- Score each category, prioritize issues, generate the output table.

## Output

### Technical Score: XX/100

### Category Breakdown
| Category | Status | Score |
|----------|--------|-------|
| Crawlability | pass/warn/fail | XX/100 |
| Indexability | pass/warn/fail | XX/100 |
| Security | pass/warn/fail | XX/100 |
| URL Structure | pass/warn/fail | XX/100 |
| Mobile | pass/warn/fail | XX/100 |
| Core Web Vitals | pass/warn/fail | XX/100 |
| Structured Data | pass/warn/fail | XX/100 |
| JS Rendering | pass/warn/fail | XX/100 |
| IndexNow | pass/warn/fail | XX/100 |

### Critical Issues (fix immediately)
### High Priority (fix within 1 week)
### Medium Priority (fix within 1 month)
### Low Priority (backlog)

### Data Sources Used
List which MCP tools were available and used, and which checks relied on native tools only.

## MCP Enrichment (Optional)

All MCP integrations below are **optional**. The skill produces a complete audit using only native Claude Code tools (`WebFetch`, `Bash`, `WebSearch`). When available, MCP tools add richer data.

### DataForSEO MCP

| Tool | What It Adds |
|------|-------------|
| `mcp__dataforseo-server__on_page_lighthouse` | Full Lighthouse audit (performance, accessibility, SEO, best practices scores) |
| `mcp__dataforseo-server__on_page_instant_pages` | Real crawl data: status codes, page timing, broken links, on-page checks, redirect chains |
| `mcp__dataforseo-server__on_page_content_parsing` | Parsed page content, headings structure, word count, links |
| `mcp__dataforseo-server__domain_analytics_technologies_domain_technologies` | Technology stack detection (CMS, frameworks, analytics, CDN) |

### Google Search Console MCP

| Tool | What It Adds |
|------|-------------|
| `mcp__gsc-server__inspect_url_enhanced` | Real indexation status per URL (indexed, crawled, excluded, why) |
| `mcp__gsc-server__check_indexing_issues` | Batch indexing issue detection across the property |
| `mcp__gsc-server__get_performance_overview` | Field CWV data, impressions, clicks, CTR from real Search Console |
| `mcp__gsc-server__list_sitemaps_enhanced` | Sitemap submission status, errors, indexed vs submitted counts |
| `mcp__gsc-server__batch_url_inspection` | Bulk URL inspection for large-scale indexation audits |

### GA4 MCP

| Tool | What It Adds |
|------|-------------|
| `mcp__ga4-server__get_ga4_data` | Real user metrics (bounce rate, engagement, page load times) to validate CWV findings |

### WordPress MCP (if site is WordPress)

| Tool | What It Adds |
|------|-------------|
| `mcp__mcp-wordpress__wp_seo_site_audit` | WordPress-specific SEO audit |
| `mcp__mcp-wordpress__wp_performance_stats` | Server-side performance metrics |

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable | Report connection error with status code. Suggest verifying URL, checking DNS, confirming public accessibility. |
| robots.txt not found | Note absence. Recommend creating one. Continue audit on remaining categories. |
| HTTPS not configured | Flag as critical issue. Report HTTP-only, mixed content, or SSL certificate problems. |
| CWV data unavailable | Note CrUX data unavailable (common for low-traffic sites). Use Lighthouse lab data as proxy. |
| MCP tool unavailable | Skip that enrichment. Note the limitation in the report. Continue with native tools. |
| MCP tool returns error | Log the error, fall back to native tool equivalent, note in report. |
