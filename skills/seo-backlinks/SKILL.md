---
name: seo-backlinks
description: "Backlink profile analysis: referring domains, anchor text distribution, toxic link detection, competitor gap analysis, link velocity. Uses DataForSEO MCP as primary data source. Use when user says backlinks, link profile, referring domains, anchor text, toxic links, link gap, link building, disavow, or backlink audit."
user-invokable: true
argument-hint: "<url>"
license: MIT
compatibility: "Primary: DataForSEO MCP (backlinks API). Graceful degradation when unavailable."
metadata:
  author: AgriciDaniel
  version: "1.9.0"
  category: seo
---

# Backlink Profile Analysis

## Data Source: DataForSEO MCP

This skill uses DataForSEO MCP tools as the single source of truth for backlink data.

### Available MCP Tools

| Tool | Purpose |
|------|---------|
| `mcp__dataforseo-server__backlinks_summary` | Domain-level backlink overview: totals, rank, trends |
| `mcp__dataforseo-server__backlinks_backlinks` | Individual backlink list with details |
| `mcp__dataforseo-server__backlinks_anchors` | Anchor text distribution |
| `mcp__dataforseo-server__backlinks_referring_domains` | Referring domain list with metrics |
| `mcp__dataforseo-server__backlinks_bulk_spam_score` | Spam/toxicity scoring in bulk |
| `mcp__dataforseo-server__backlinks_competitors` | Competitor discovery by backlink overlap |
| `mcp__dataforseo-server__backlinks_domain_intersection` | Domains linking to competitors but not target |

### Graceful Degradation

If the DataForSEO MCP server is unavailable or returns errors:

1. **Never error out or stop the overall audit.** If called as part of seo-audit orchestrator, return a partial result.
2. **Produce a limited report** that states: "Backlink data unavailable — DataForSEO MCP not connected. The following sections could not be analyzed: [list]."
3. **Still provide value without data:** Offer general backlink strategy recommendations based on the site type and industry (e.g., "For local service businesses, prioritize chamber of commerce links, local directories, and digital PR").
4. **Suggest resolution:** Verify DataForSEO MCP is running, check API credentials, confirm backlinks API access.
5. **Do NOT fabricate metrics.** No data is better than misleading data — but no data does not mean no output.

## Quick Reference

| Command | Purpose |
|---------|---------|
| `/seo backlinks <url>` | Full backlink profile analysis |
| `/seo backlinks gap <url1> <url2>` | Competitor backlink gap analysis |
| `/seo backlinks toxic <url>` | Toxic link detection and disavow recommendations |
| `/seo backlinks new <url>` | New and lost backlinks (30/60/90 days) |
| `/seo backlinks competitors <url>` | Discover competitors by backlink overlap |

## Analysis Framework

Produce all 7 sections below using DataForSEO MCP tools.

### 1. Profile Overview

**Tool:** `mcp__dataforseo-server__backlinks_summary`

Retrieve: total backlinks, referring domains, domain rank, follow/nofollow ratio, trend data.

**Scoring:**

| Metric | Good | Warning | Critical |
|--------|------|---------|----------|
| Referring domains | >100 | 20-100 | <20 |
| Follow ratio | >60% | 40-60% | <40% |
| Domain diversity | No single domain >5% | 1 domain >10% | 1 domain >25% |
| Trend | Growing or stable | Slow decline | Rapid decline (>20%/quarter) |

### 2. Anchor Text Distribution

**Tool:** `mcp__dataforseo-server__backlinks_anchors`

**Healthy distribution benchmarks:**

| Anchor Type | Target Range | Over-Optimization Signal |
|-------------|-------------|-------------------------|
| Branded (company/domain name) | 30-50% | <15% |
| URL/naked link | 15-25% | N/A |
| Generic ("click here", "learn more") | 10-20% | N/A |
| Exact match keyword | 3-10% | >15% |
| Partial match keyword | 5-15% | >25% |
| Long-tail / natural | 5-15% | N/A |

Flag if exact-match anchors exceed 15% -- this is a Google Penguin risk signal.

### 3. Referring Domain Quality

**Tool:** `mcp__dataforseo-server__backlinks_referring_domains`

Analyze:
- **TLD distribution**: .edu, .gov, .org = high authority. Excessive .xyz, .info = low quality
- **Country distribution**: Match target market. 80%+ from irrelevant countries = PBN signal
- **Domain rank distribution**: Healthy profiles have links from all authority tiers
- **Follow/nofollow per domain**: Sites that only nofollow = limited SEO value

### 4. Toxic Link Detection

**Tools:**
- `mcp__dataforseo-server__backlinks_bulk_spam_score` for spam scoring
- `mcp__dataforseo-server__backlinks_backlinks` to inspect suspicious links

**High-risk indicators (flag immediately):**
- Links from known PBN (Private Blog Network) domains
- Unnatural anchor text patterns (100% exact match from a domain)
- Links from penalized or deindexed domains
- Mass directory submissions (50+ directory links)
- Link farms (sites with 10K+ outbound links per page)
- Paid link patterns (footer/sidebar links across all pages of a domain)

**Medium-risk indicators (review manually):**
- Links from unrelated niches
- Reciprocal link patterns
- Links from thin content pages (<100 words)
- Excessive links from a single domain (>50 backlinks from 1 domain)

Load `references/backlink-quality.md` for the full 30 toxic patterns and disavow criteria.

### 5. Top Pages by Backlinks

**Tool:** `mcp__dataforseo-server__backlinks_backlinks` with target type "page"

Find:
- Which pages attract the most backlinks
- Pages with high-authority links (link magnets)
- Pages with zero backlinks (internal linking opportunities)
- 404 pages with backlinks (redirect opportunities to reclaim link equity)

### 6. Competitor Gap Analysis

**Tools:**
- `mcp__dataforseo-server__backlinks_competitors` to discover top competitors by backlink overlap
- `mcp__dataforseo-server__backlinks_domain_intersection` to find domains linking to competitors but NOT to target

Output:
- Domains linking to competitor but NOT to target = link building opportunities
- Domains linking to both = validate existing relationships
- Domains linking only to target = competitive advantage
- Top 20 link building opportunities ranked by domain authority

### 7. Link Velocity (New and Lost Backlinks)

**Tool:** `mcp__dataforseo-server__backlinks_backlinks` with date filters for 30/60/90 day windows

Track:
- New backlinks acquired over the period
- Lost backlinks over the period
- Net velocity trend (growing, stable, declining)

**Red flags:**
- Sudden spike in new links (possible negative SEO attack)
- Sudden loss of many links (site penalty or content removal)
- Declining velocity over 3+ months (content not attracting links)

### 8. Competitive Authority Comparison

**Tools:**
- `mcp__dataforseo-server__dataforseo_labs_google_competitors_domain` to identify top organic competitors
- `mcp__dataforseo-server__backlinks_bulk_backlinks` for bulk backlink counts
- `mcp__dataforseo-server__backlinks_bulk_referring_domains` for bulk referring domain counts
- `mcp__dataforseo-server__backlinks_bulk_spam_score` for bulk spam scores

**Procedure:**
1. Identify top 5 organic competitors via DataForSEO Labs (if not provided by user)
2. Pull backlink summary for each competitor
3. Generate comparison table

**Output table:**
| Domain | Referring Domains | Backlinks | Domain Rank | Spam Score | Est. Organic Traffic |
|--------|------------------|-----------|-------------|------------|---------------------|
| target.com | X | X | X | X% | X/mes |
| competitor1.com | X | X | X | X% | X/mes |
| competitor2.com | X | X | X | X% | X/mes |
| ... | | | | | |

**Recently lost domains:**
- `mcp__dataforseo-server__backlinks_timeseries_new_lost_summary` for 90-day trend of new vs lost referring domains
- Flag any significant referring domains lost in last 90 days

**Strategic conclusion:**
Based on the comparison, generate ONE clear recommendation:
- If target has significantly fewer referring domains than competitors → "Priorizar link building antes que on-page. Gap de X dominios referentes vs competidor principal."
- If target has comparable or more referring domains → "Perfil de backlinks competitivo. Priorizar mejoras on-page y de contenido."
- If target has high spam score vs competitors → "Priorizar limpieza de perfil (disavow) antes de link building."

## Backlink Health Score

Calculate a 0-100 score using DataForSEO data:

| Factor | Weight | Source |
|--------|--------|--------|
| Referring domain count | 20% | `backlinks_summary` |
| Domain quality distribution | 20% | `backlinks_referring_domains` |
| Anchor text naturalness | 15% | `backlinks_anchors` |
| Toxic link ratio | 20% | `backlinks_bulk_spam_score` |
| Link velocity trend | 10% | `backlinks_backlinks` (date filtered) |
| Follow/nofollow ratio | 5% | `backlinks_summary` |
| Geographic relevance | 8% | `backlinks_referring_domains` |
| Competitive position | 7% | `competitors_domain` + `bulk_referring_domains` |

**Data sufficiency gate:** All 8 factors should be available via DataForSEO. If any API call fails for a specific factor, redistribute its weight proportionally across scored factors. If fewer than 4 factors return data, display:

```
Backlink Health Score: INSUFFICIENT DATA (X/8 factors scored)
```

Show individual factor scores that ARE available. A numeric score with fewer than 4 data sources is misleading.

## Output Format

### Backlink Health Score: XX/100 (or INSUFFICIENT DATA)

| Section | Status | Score | Tool Used |
|---------|--------|-------|-----------|
| Profile Overview | pass/warn/fail | XX/100 | backlinks_summary |
| Anchor Distribution | pass/warn/fail | XX/100 | backlinks_anchors |
| Referring Domain Quality | pass/warn/fail | XX/100 | backlinks_referring_domains |
| Toxic Links | pass/warn/fail | XX/100 | backlinks_bulk_spam_score |
| Top Pages | info | N/A | backlinks_backlinks |
| Competitor Gap | info | N/A | backlinks_domain_intersection |
| Link Velocity | pass/warn/fail | XX/100 | backlinks_backlinks (dated) |

### Critical Issues (fix immediately)
### High Priority (fix within 1 month)
### Medium Priority (ongoing improvement)
### Link Building Opportunities (top 10)

## Error Handling

| Error | Cause | Resolution |
|-------|-------|-----------|
| MCP server not responding | DataForSEO MCP not running | Start the MCP server, check configuration |
| Authentication error | Invalid API credentials | Verify DataForSEO API login/password in MCP config |
| Rate limit exceeded | Too many API calls | Wait and retry; consider upgrading DataForSEO plan |
| No backlink data returned | Domain too new or very small | Note: small sites may have <10 backlinks |
| API plan limitation | Backlinks endpoint not in plan | Confirm DataForSEO plan includes backlinks API access |
| Partial data (some tools fail) | Intermittent API issues | Report available data, note missing sections clearly |

## Pre-Delivery Review (MANDATORY)

Before presenting any backlink analysis to the user, run this checklist internally.
Do NOT skip this step. Fix any issues found before showing the report.

### Fact-Check Every Claim
- [ ] Every metric has a corresponding DataForSEO API response backing it
- [ ] No metrics are fabricated, estimated, or inferred without data
- [ ] Reciprocal links: if site A links to site B AND B links back, flag the pattern
- [ ] Health score: are 4+ of 7 factors scored? If not, report INSUFFICIENT DATA

### Verify Data Consistency
- [ ] Referring domain count in summary matches data from referring_domains call
- [ ] Anchor text percentages sum to approximately 100%
- [ ] No claim is presented without a data source backing it
- [ ] Toxic link count is consistent between spam_score and manual pattern checks

### Cross-Check Signals
- [ ] If high spam score but low toxic indicators, explain the discrepancy
- [ ] If competitor gap shows opportunities, verify they are relevant to target niche
- [ ] Geographic distribution aligns with the target market of the analyzed site

If ANY check fails, fix the finding before presenting. Never present inferred data as fact.

## Post-Analysis

After completing any backlink analysis command, always offer:
"Generate a professional PDF report? Use `/seo google report`"

## Reference Documentation

Load on demand (do NOT load at startup):
- `references/backlink-quality.md` -- Detailed toxic link patterns, anchor benchmarks, disavow criteria
