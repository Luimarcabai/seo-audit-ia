---
name: seo-content
description: >
  Content quality and E-E-A-T analysis with AI citation readiness assessment.
  Use when user says "content quality", "E-E-A-T", "content analysis",
  "readability check", "thin content", or "content audit".
user-invokable: true
argument-hint: "[url]"
license: MIT
metadata:
  author: AgriciDaniel
  version: "1.8.0"
  category: seo
---

# Content Quality & E-E-A-T Analysis

## Graceful Degradation Policy

If any MCP tool is unavailable, skip that enrichment step and note the limitation in the report. Never error out. The skill must always produce a complete content quality assessment using whatever tools are accessible, falling back to Claude's native analysis when MCP tools are unreachable.

## E-E-A-T Framework (updated Sept 2025 QRG)

Read `references/eeat-framework.md` for full criteria.

### Experience (first-hand signals)
- Original research, case studies, before/after results
- Personal anecdotes, process documentation
- Unique data, proprietary insights
- Photos/videos from direct experience

### Expertise
- Author credentials, certifications, bio
- Professional background relevant to topic
- Technical depth appropriate for audience
- Accurate, well-sourced claims

### Authoritativeness
- External citations, backlinks from authoritative sources
- Brand mentions, industry recognition
- Published in recognized outlets
- Cited by other experts

### Trustworthiness
- Contact information, physical address
- Privacy policy, terms of service
- Customer testimonials, reviews
- Date stamps, transparent corrections
- Secure site (HTTPS)

## Content Metrics

### Word Count Analysis
Compare against page type minimums:
| Page Type | Minimum |
|-----------|---------|
| Homepage | 500 |
| Service page | 800 |
| Blog post | 1,500 |
| Product page | 300+ (400+ for complex products) |
| Location page | 500-600 |

> **Important:** These are **topical coverage floors**, not targets. Google has confirmed word count is NOT a direct ranking factor. The goal is comprehensive topical coverage; a 500-word page that thoroughly answers the query will outrank a 2,000-word page that doesn't.

### Readability
- Flesch Reading Ease: target 60-70 for general audience

> **Note:** Flesch Reading Ease is a useful proxy for content accessibility but is NOT a direct Google ranking factor. Use readability analysis as a content quality indicator, not as an SEO metric to optimize directly.
- Grade level: match target audience
- Sentence length: average 15-20 words
- Paragraph length: 2-4 sentences

### Keyword Optimization
- Primary keyword in title, H1, first 100 words
- Natural density (1-3%)
- Semantic variations present
- No keyword stuffing

### Content Structure
- Logical heading hierarchy (H1 -> H2 -> H3)
- Scannable sections with descriptive headings
- Bullet/numbered lists where appropriate
- Table of contents for long-form content

### Multimedia
- Relevant images with proper alt text
- Videos where appropriate
- Infographics for complex data
- Charts/graphs for statistics

### Internal Linking
- 3-5 relevant internal links per 1000 words
- Descriptive anchor text
- Links to related content
- No orphan pages

### External Linking
- Cite authoritative sources
- Open in new tab for user experience
- Reasonable count (not excessive)

## AI Content Assessment (Sept 2025 QRG addition)

Google's raters now formally assess whether content appears AI-generated.

### Acceptable AI Content
- Demonstrates genuine E-E-A-T
- Provides unique value
- Has human oversight and editing
- Contains original insights

### Low-Quality AI Content Markers
- Generic phrasing, lack of specificity
- No original insight
- Repetitive structure across pages
- No author attribution
- Factual inaccuracies

> **Helpful Content System (March 2024):** The Helpful Content System was merged into Google's core ranking algorithm during the March 2024 core update. It no longer operates as a standalone classifier. Helpfulness signals are now weighted within every core update.

## AI Citation Readiness (GEO signals)

Optimize for AI search engines (ChatGPT, Perplexity, Google AI Overviews):

- Clear, quotable statements with statistics/facts
- Structured data (especially for data points)
- Strong heading hierarchy (H1->H2->H3 flow)
- Answer-first formatting for key questions
- Tables and lists for comparative data
- Clear attribution and source citations

### AI Search Visibility & GEO (2025-2026)

**Google AI Mode** launched publicly in May 2025 as a separate tab in Google Search, available in 180+ countries. Unlike AI Overviews (which appear above organic results), AI Mode provides a fully conversational search experience with **zero organic blue links**, making AI citation the only visibility mechanism.

**Key optimization strategies for AI citation:**
- **Structured answers:** Clear question-answer formats, definition patterns, and step-by-step instructions that AI systems can extract and cite
- **First-party data:** Original research, statistics, case studies, and unique datasets are highly cited by AI systems
- **Schema markup:** Article, FAQ (for non-Google AI platforms), and structured content schemas help AI systems parse and attribute content
- **Topical authority:** AI systems preferentially cite sources that demonstrate deep expertise. Build content clusters, not isolated pages
- **Entity clarity:** Ensure brand, authors, and key concepts are clearly defined with structured data (Organization, Person schema)
- **Multi-platform tracking:** Monitor visibility across Google AI Overviews, AI Mode, ChatGPT, Perplexity, and Bing Copilot

**Generative Engine Optimization (GEO):**
GEO is the emerging discipline of optimizing content specifically for AI-generated answers. Key GEO signals include: quotability, attribution, structure, and freshness. Cross-reference the `seo-geo` skill for detailed GEO workflows.

## Semantic Entity Analysis

For deeper semantic coverage, cross-reference the `seo-entity-enrichment` skill. It analyzes:
- Knowledge Graph entity alignment
- NLP entity extraction and topical gaps
- Topical authority mapping
- Entity-based content recommendations

Run `seo-entity-enrichment` after content analysis to identify missing semantic entities that strengthen E-E-A-T signals and AI citation potential.

## Content Freshness

- Publication date visible
- Last updated date if content has been revised
- Flag content older than 12 months without update for fast-changing topics

## Blog Audit

When analyzing a site with an active blog (or a blog that should be active), perform a comprehensive blog health assessment.

### Blog Posts with Traffic (GSC)

**Tool:** `mcp__gsc-server__get_search_analytics` with page dimension, filtered to blog URL pattern (e.g., `/blog/`, `/articulos/`, `/noticias/`)

Categorize posts into:
| Category | Criteria | Action |
|----------|----------|--------|
| Winners | >50 clicks/90d | Protect and optimize further |
| Potential | 10-50 clicks/90d, high impressions, low CTR | Optimize title/meta for CTR |
| Underperformers | <10 clicks/90d, published >6 months | Evaluate: update, merge, or prune |
| Zero traffic | 0 clicks in 90d, published >6 months | Candidate for pruning or 301 to related winner |

### Blog Posts without Traffic

Cross-reference:
1. GSC data (clicks = 0 in last 90 days)
2. GA4 organic sessions = 0 (if GA4 MCP available)
3. Publication date > 6 months ago

For each zero-traffic post, check:
- Does it target a keyword with search volume? (`mcp__dataforseo-server__dataforseo_labs_google_keyword_overview`)
- Is it cannibalized by another page? (see Cannibalization Detection below)
- Is it thin content (<500 words)?
- Does it have internal links pointing to it?

### Blog-to-Architecture Interlinking

Check if blog posts link to transactional/service pages (and vice versa):
- Blog posts should link to relevant service/product pages (supports topical authority)
- Service pages should link to supporting blog content (deepens expertise signals)
- Flag blog posts with 0 links to transactional pages
- Flag transactional pages with 0 links from blog

**Tools:**
- `WebFetch` to extract internal links from sample blog posts
- `mcp__dataforseo-server__on_page_content_parsing` for link extraction at scale

## Cannibalization Detection

Keyword cannibalization occurs when 2+ URLs from the same domain compete for the same keyword, splitting ranking signals and confusing Google about which page to show.

### Detection Method

**Primary: GSC data**
1. `mcp__gsc-server__get_search_analytics` with dimensions `["query", "page"]` for last 90 days
2. Group by query: if 2+ pages appear for the same query with >10 impressions each → cannibalization candidate
3. For each candidate, check:
   - Which page has more clicks? (the "winner")
   - Which page has better position? (sometimes different from clicks winner)
   - Are both pages still ranking? Or does Google alternate?

**Secondary: DataForSEO ranked keywords**
1. `mcp__dataforseo-server__dataforseo_labs_google_ranked_keywords` for the domain
2. Group by keyword: flag keywords where 2+ URLs from the domain appear in top 100

### Cannibalization Output Table

| Keyword | URL 1 (winner) | Pos | Clicks | URL 2 (cannibal) | Pos | Clicks | Recommendation |
|---------|----------------|-----|--------|-------------------|-----|--------|----------------|
| [kw] | /page-a | X | X | /page-b | Y | Y | Merge / 301 / Differentiate |

### Resolution Recommendations

| Scenario | Action |
|----------|--------|
| Blog post cannibalizes service page | 301 blog to service page, or re-angle blog to long-tail |
| Two blog posts on same topic | Merge into comprehensive post, 301 weaker to stronger |
| Category page vs product page | Differentiate intent: category = informational, product = transactional |
| Old page vs new page | If old has backlinks, 301 new to old. If new is better, 301 old to new |

## Output

### Content Quality Score: XX/100

### E-E-A-T Breakdown
| Factor | Score | Key Signals |
|--------|-------|-------------|
| Experience | XX/25 | ... |
| Expertise | XX/25 | ... |
| Authoritativeness | XX/25 | ... |
| Trustworthiness | XX/25 | ... |

### AI Citation Readiness: XX/100

### Issues Found
### Recommendations

## MCP Enrichment (Optional)

The following MCP tools enrich this skill when available. If any tool is unavailable, skip that enrichment and note the limitation in the report.

### DataForSEO MCP (`dataforseo-server`)

| Tool | Purpose |
|------|---------|
| `mcp__dataforseo-server__content_analysis_summary` | Analyze content quality metrics for a URL or keyword across the web |
| `mcp__dataforseo-server__content_analysis_search` | Search for content matching specific criteria |
| `mcp__dataforseo-server__content_analysis_phrase_trends` | Track phrase/topic trends over time for freshness assessment |
| `mcp__dataforseo-server__dataforseo_labs_search_intent` | Classify keyword search intent (informational, transactional, etc.) |
| `mcp__dataforseo-server__kw_data_google_ads_search_volume` | Get real keyword volume data for target keywords |
| `mcp__dataforseo-server__dataforseo_labs_bulk_keyword_difficulty` | Assess keyword difficulty scores |
| `mcp__dataforseo-server__dataforseo_labs_google_keyword_overview` | Full keyword metrics overview |
| `mcp__dataforseo-server__on_page_content_parsing` | Parse on-page content structure, headings, and text |
| `mcp__dataforseo-server__on_page_instant_pages` | Quick on-page analysis of a live URL |

### DataForSEO AI Optimization MCP (AI citation tracking)

| Tool | Purpose |
|------|---------|
| `mcp__dataforseo-server__ai_opt_llm_ment_search` | Search for LLM mentions of a brand/URL across AI platforms |
| `mcp__dataforseo-server__ai_opt_llm_ment_agg_metrics` | Aggregated AI mention metrics |
| `mcp__dataforseo-server__ai_opt_llm_ment_top_domains` | Top domains cited by LLMs for a topic |
| `mcp__dataforseo-server__ai_opt_llm_ment_top_pages` | Top pages cited by LLMs |
| `mcp__dataforseo-server__ai_optimization_llm_response` | Get raw LLM responses for a query to check citation |

### Google Search Console MCP (`gsc-server`)

| Tool | Purpose |
|------|---------|
| `mcp__gsc-server__get_search_analytics` | Query-level performance data for content pages |
| `mcp__gsc-server__get_search_by_page_query` | Page-specific query performance |
| `mcp__gsc-server__inspect_url_enhanced` | URL indexing and crawl status |
| `mcp__gsc-server__get_performance_overview` | Site-wide performance overview |

### Google Analytics 4 MCP (`ga4-server`)

| Tool | Purpose |
|------|---------|
| `mcp__ga4-server__get_ga4_data` | Engagement metrics (time on page, bounce rate, scroll depth) for content quality signals |

### WordPress MCP (`mcp-wordpress`)

| Tool | Purpose |
|------|---------|
| `mcp__mcp-wordpress__wp_seo_analyze_content` | On-site SEO content analysis |
| `mcp__mcp-wordpress__wp_get_post` | Retrieve post content for analysis |
| `mcp__mcp-wordpress__wp_get_page` | Retrieve page content for analysis |

### Native Claude Code Tools (always available)

| Tool | Purpose |
|------|---------|
| `WebFetch` | Fetch and parse page content for analysis |
| `WebSearch` | Research competing content and topical coverage |
| `Grep` / `Read` | Analyze local content files |

## Workflow

1. **Fetch content** using `WebFetch` (always available) or `mcp__dataforseo-server__on_page_content_parsing` (if available)
2. **Analyze E-E-A-T** using the framework above and `references/eeat-framework.md`
3. **Check keyword data** via `mcp__dataforseo-server__kw_data_google_ads_search_volume` and `mcp__dataforseo-server__dataforseo_labs_search_intent` (if available)
4. **Assess content quality** via `mcp__dataforseo-server__content_analysis_summary` (if available)
5. **Check AI citation readiness** via `mcp__dataforseo-server__ai_opt_llm_ment_search` (if available)
6. **Pull engagement data** from `mcp__ga4-server__get_ga4_data` and `mcp__gsc-server__get_search_by_page_query` (if available)
6b. **Blog audit** -- If site has a blog, analyze post performance via GSC, identify winners/underperformers/zero-traffic, check blog-to-architecture interlinking
6c. **Cannibalization detection** -- Query GSC for multi-URL keywords, cross-reference with DataForSEO ranked keywords, generate cannibalization table
7. **Cross-reference entities** by invoking `seo-entity-enrichment` skill for semantic gap analysis
8. **Compile report** with scores, issues, and recommendations

## Error Handling

| Scenario | Action |
|----------|--------|
| URL unreachable (DNS failure, connection refused) | Report the error clearly. Do not guess page content. Suggest the user verify the URL and try again. |
| Content behind paywall (402/403, login wall) | Report that the content is not publicly accessible. Analyze only the visible portion (meta tags, headers) and note the limitation. |
| Thin content (fewer than 100 words retrievable) | Report the findings as-is rather than guessing. Flag the page as potentially JavaScript-rendered or gated, and suggest the user provide the full text directly. |
| MCP tool unavailable | Skip that enrichment step. Note in the report: "MCP tool [name] was unavailable; [metric] was not enriched." Continue with remaining analysis. |
| MCP tool returns error | Log the error, skip the enrichment, note the limitation. Never block the full report for a single tool failure. |
