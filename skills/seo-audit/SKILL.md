---
name: seo-audit
description: "SEO audit orchestrator: full website audit OR granular module selection. Detects business type, delegates to specialized skills (technical, content, page, schema, images, sitemap, backlinks, geo, local, maps, hreflang), aggregates SEO Health Score 0-100. Triggers: audit, full SEO check, analyze my site, website health check, SEO issues, why am I not ranking, traffic dropped, lost rankings, not showing up in Google, SEO health check, core web vitals, crawl errors, indexing issues, audit tecnico, audit contenido, on-page SEO."
user-invokable: true
argument-hint: "[url] [modules?]"
metadata:
  version: "2.1.0"
  category: seo
---

# SEO Audit Orchestrator v2

Modular SEO audit system. Runs a full audit across all modules OR lets the user pick specific ones. Each module is a separate installed skill invoked via the Skill tool or Agent subprocess.

---

## 1. Mode Selection

Parse the user's request to determine mode:

| User says | Mode | Action |
|-----------|------|--------|
| "full audit", "audit completo", "analyze my site" | **Full** | Run all applicable modules |
| "audit tecnico", "technical audit" | **Single** | Run `seo-technical` only |
| "audit contenido", "content audit" | **Single** | Run `seo-content` only |
| "audit de pagina [url]", "page audit" | **Single** | Run `seo-page` only |
| "audit schema", "structured data check" | **Single** | Run `schema-markup` only |
| "audit imagenes", "image audit" | **Single** | Run `seo-images` only |
| "audit sitemap" | **Single** | Run `seo-sitemap` only |
| "audit backlinks", "link profile" | **Single** | Run `seo-backlinks` only |
| "audit GEO", "AI search readiness" | **Single** | Run `seo-geo` only |
| "audit local" | **Single** | Run `seo-local` only |
| "audit hreflang", "international SEO" | **Single** | Run `seo-hreflang` only |
| "audit maps", "geo-grid" | **Single** | Run `seo-maps` only |
| Lists specific modules | **Multi** | Run only those modules |
| Ambiguous / no modules specified | **Ask** | Present module picker (section 2) |

**Single module mode:** invoke the skill inline (use the Skill tool directly).
**Full/Multi module mode:** invoke skills as Agent subprocesses for parallelism when possible.

---

## 2. Module Picker (when mode = Ask)

Present this menu:

```
Que modulos quieres incluir? (o escribe "todos" para audit completo)

Core:
  [1] Technical   — crawlability, indexability, security, CWV
  [2] Content     — E-E-A-T, readability, AI citation readiness
  [3] Page        — deep single-page analysis
  [4] Schema      — structured data detection & validation
  [5] Sitemap     — XML sitemap analysis
  [6] Images      — alt text, formats, file sizes, lazy loading

Extended:
  [7] Backlinks   — referring domains, anchor text, toxic links
  [8] GEO         — AI search readiness (AEO, AI Overviews, Perplexity)

Conditional:
  [9] Local       — GBP, NAP, citations (local businesses only)
  [10] Maps       — geo-grid rank tracking (local + DataForSEO)
  [11] Hreflang   — international/multi-language sites only

Escribe numeros separados por coma, o "todos".
```

---

## 3. Available Modules

Each module maps to an installed skill:

| # | Module | Skill name | Required MCP | Conditional |
|---|--------|-----------|-------------|-------------|
| 1 | Technical SEO | `seo-technical` | web_fetch | No |
| 2 | Content Quality | `seo-content` | web_fetch | No |
| 3 | Page Analysis | `seo-page` | web_fetch | No |
| 4 | Schema Markup | `schema-markup` | web_fetch, browser (preferred) | No |
| 5 | Sitemap | `seo-sitemap` | web_fetch | No |
| 6 | Images | `seo-images` | web_fetch | No |
| 7 | Backlinks | `seo-backlinks` | DataForSEO (enriches) | No |
| 8 | GEO / AI Search | `seo-geo` | DataForSEO (enriches) | No |
| 9 | Local SEO | `seo-local` | DataForSEO (enriches) | Local business detected |
| 10 | Maps Intel | `seo-maps` | DataForSEO (required) | Local business + DataForSEO available |
| 11 | Hreflang | `seo-hreflang` | web_fetch | Multi-language detected |

---

## 4. Full Audit Flow

### Step 1: Gather Context + Baseline

**1a. Baseline automatico:**
Look for a recent baseline report in `{project_dir}/auditorias/seo-baseline-{dominio}-*.md`.
- If exists and is < 30 days old: read it and use as context (skip running baseline again)
- If exists but > 30 days old: run `seo-baseline` automatically to refresh it
- If not found: **run `seo-baseline` automatically** before continuing with the audit. Invoke the skill via the Skill tool with `seo-baseline` and pass the domain. Wait for it to complete, then read the generated report and use it as context for the rest of the audit.

**1b. Check for product marketing context:**
If `.agents/product-marketing-context.md` exists (or `.claude/product-marketing-context.md`), read it before asking questions. Use that context and only ask for information not already covered.

**1c. If context is still insufficient** after baseline, ask only what's missing:
1. Any recent changes or migrations?
2. Who are your top organic competitors? (skip if DataForSEO detected them in baseline)

### Step 2: Fetch & Detect

1. **Fetch homepage** using `web_fetch` or browser MCP
2. **Detect business type** from homepage signals:
   - **SaaS**: pricing page, /features, /integrations, /docs, "free trial", "sign up"
   - **E-commerce**: /products, /collections, /cart, "add to cart", product schema
   - **Local Service**: phone number, address, service area, "serving [city]", Google Maps embed
   - **Publisher**: /blog, /articles, article schema, author pages, publication dates
   - **Agency**: /case-studies, /portfolio, /industries, client logos
3. **Detect multi-language**: hreflang tags, language switcher, /es/ /fr/ path patterns
4. **Check available MCPs**: DataForSEO, GSC, GA4, browser tool

### Step 3: Determine Modules

For full audit:
- Always run: Technical, Content, Page (homepage), Schema, Sitemap, Images, GEO
- If backlink APIs available: add Backlinks
- If local business detected: add Local
- If local business + DataForSEO available: add Maps
- If multi-language detected: add Hreflang

### Step 4: Execute Modules

**Full audit** — run modules as Agent subprocesses for parallelism:
- Pass each agent the URL and business type context
- Each module skill handles its own analysis independently

**Single module** — invoke the skill inline via the Skill tool.

**Multi module (2-3 selected)** — invoke sequentially via Skill tool for clarity.

### Step 5: Aggregate & Score

Collect results from all modules and compute the **SEO Health Score (0-100)**.

#### Scoring Weights

| Category | Weight | Source Module |
|----------|--------|---------------|
| Technical SEO | 22% | seo-technical |
| Content Quality | 23% | seo-content |
| On-Page SEO | 20% | seo-page |
| Schema / Structured Data | 10% | schema-markup |
| Performance (CWV) | 10% | seo-technical (CWV section) |
| AI Search Readiness | 10% | seo-geo |
| Images | 5% | seo-images |

Each module reports a sub-score (0-100). Weighted average = overall score.

#### Score Interpretation

| Range | Label | Meaning |
|-------|-------|---------|
| 90-100 | Excellent | Minor optimizations only |
| 70-89 | Good | Some improvements needed |
| 50-69 | Needs Work | Significant issues to address |
| 30-49 | Poor | Major problems blocking performance |
| 0-29 | Critical | Fundamental SEO issues present |

### Step 6: Generate Markdown Report

**Save location:** Write the markdown report to `{project_dir}/auditorias/`. Create the folder if it doesn't exist. All audit outputs (markdown + HTML) go in the same `auditorias/` folder. Filename: `seo-audit-{domain}-{YYYY-MM-DD}.md`

Present results in the conversation as structured markdown:

```markdown
# SEO Audit Report: [domain]
**Date:** [date] | **Score:** [X]/100 ([label]) | **Business Type:** [type]

## Executive Summary
- Overall health assessment
- Top 5 critical issues
- Top 5 quick wins

## Module Results
### [Module Name] (score/100 — weight X%)
[Findings from module]
(repeat per module)

## Prioritized Action Plan (por impacto en negocio)

> Priorizacion basada en datos del baseline (trafico, conversiones, revenue).
> "Pierna rota primero, dedo roto despues" — pero ambos aparecen.

### Rango A — Impacto directo en facturacion (fix inmediato)
{Issues que afectan a paginas que generan conversiones/revenue segun baseline}
### Rango B — Impacto en trafico cualificado (fix en 1-2 semanas)
{Issues en landing pages con trafico organico alto segun GSC/GA4}
### Rango C — Mejoras tecnicas (fix en 1 mes)
{Issues tecnicos que no afectan directamente a paginas de conversion}
### Rango D — Backlog
{Optimizaciones menores, nice-to-have}

## Modules Not Run
[List any skipped modules and why]
```

### Step 7: Generate Visual HTML Report

After presenting the markdown report, **always offer** to generate the visual HTML report:

> "Quieres que genere el informe visual en HTML? (sidebar, graficos, KPIs — se abre en el navegador)"

If the user says yes (or if they requested it upfront), invoke the **seo-report** skill with all the audit data. The HTML report uses a clean report design system: sidebar navigation, KPI cards, Chart.js radar chart, semaphore tags, and action plan cards. Output: a single `.html` file.

To invoke: use the Skill tool with `seo-report` and pass the domain.

---

## 5. Schema Markup Detection Limitation

**`web_fetch` and `curl` cannot reliably detect structured data / schema markup.**

Many CMS plugins (AIOSEO, Yoast, RankMath) inject JSON-LD via client-side JavaScript — it won't appear in static HTML or `web_fetch` output (which strips `<script>` tags during conversion).

**To accurately check for schema markup, use one of these methods:**
1. **Browser tool** — render the page and run: `document.querySelectorAll('script[type="application/ld+json"]')`
2. **Google Rich Results Test** — https://search.google.com/test/rich-results
3. **Screaming Frog export** — if the client provides one (SF renders JavaScript)

Reporting "no schema found" based solely on `web_fetch` or `curl` leads to false audit findings.

---

## 6. Graceful Degradation

| Scenario | Action |
|----------|--------|
| URL unreachable (DNS, connection refused) | Report error clearly. Do not guess content. Suggest user verify URL. |
| Required MCP unavailable for a module | Run the module anyway using available tools. Note reduced accuracy. |
| A module fails entirely | Log the failure, continue with other modules. Note it in "Modules Not Run". |
| robots.txt blocks crawling | Report blocked paths. Analyze accessible pages. Note limitation. |
| DataForSEO unavailable | Skip enrichment data. Use free alternatives where possible. |
| Rate limiting (429) | Back off. Report partial results with explanation. |
| Ambiguous business type | Present top 2 detected types with signals. Ask user to confirm. |

**Always produce a report with whatever data is available.** Partial data is better than no report.

---

## 7. Common Issues by Site Type

### SaaS / Product Sites
- Product pages lack content depth
- Blog not integrated with product pages
- Missing comparison/alternative pages
- Feature pages thin on content
- No glossary/educational content

### E-commerce
- Thin category pages
- Duplicate product descriptions
- Missing product schema
- Faceted navigation creating duplicates
- Out-of-stock pages mishandled

### Content / Blog Sites
- Outdated content not refreshed
- Keyword cannibalization
- No topical clustering
- Poor internal linking
- Missing author pages

### Local Business
- Inconsistent NAP
- Missing local schema
- No Google Business Profile optimization
- Missing location pages
- No local content

---

## 8. Priorizacion por Negocio (requiere baseline)

Cuando hay datos de baseline disponibles, el action plan se prioriza asi:

1. **Identificar paginas de conversion**: Desde el baseline, extraer las landing pages con conversiones/revenue > 0
2. **Identificar paginas de trafico alto**: Top 20 landing pages por clicks (GSC) o usuarios (GA4)
3. **Clasificar cada finding**:
   - Si afecta a pagina de conversion → Rango A
   - Si afecta a pagina de trafico alto → Rango B
   - Si es error tecnico general → Rango C
   - Si es optimizacion menor → Rango D
4. **Dentro de cada rango**, ordenar por severidad tecnica (Critical > High > Medium > Low)

**REGLA: Mostrar TODOS los errores encontrados.** No ocultar nada. La priorizacion es de orden, no de filtrado. Un error en una pagina sin trafico sigue apareciendo — solo va al Rango D.

Sin baseline: usar la priorizacion clasica (Critical/High/Medium/Low por severidad tecnica) y notar que falta contexto de negocio.

---

## 9. Quality Gates

- WARNING at 30+ location pages (enforce 60%+ unique content)
- HARD STOP at 50+ location pages (require user justification)
- Never recommend HowTo schema (deprecated Sept 2023)
- FAQ schema for Google rich results: only government/healthcare sites (Aug 2023 restriction)
  - Existing FAQPage on commercial sites: flag as Info priority (AI/LLM citation benefit only)
  - Adding new FAQPage on commercial sites: not recommended for Google benefit
- All Core Web Vitals references use INP, never FID
- INP threshold: < 200ms (good), 200-500ms (needs improvement), > 500ms (poor)
- LCP: < 2.5s | CLS: < 0.1

---

## 9. NO Python Scripts

This orchestrator uses **native tools + MCPs only**. No Python scripts required.
- Fetch pages: `web_fetch` MCP or browser tool
- Check schema: browser tool or Rich Results Test
- CWV data: DataForSEO Lighthouse MCP, PageSpeed Insights, or GSC MCP
- Backlinks: DataForSEO backlinks MCP or GSC
- Local/Maps: DataForSEO business listings and SERP MCPs

---

## References

- [AI Writing Detection](references/ai-writing-detection.md): Common AI writing patterns to avoid (em dashes, overused phrases, filler words)
- For AI search optimization details, see the **seo-geo** skill
- For strategic SEO planning, see the **seo-plan** skill

---

## Related Skills

- **seo-baseline**: Foto inicial del estado organico — ejecutar ANTES de la auditoria
- **seo-technical**: Technical SEO audit (crawlability, indexability, security, CWV)
- **seo-content**: Content quality and E-E-A-T analysis
- **seo-page**: Deep single-page analysis
- **schema-markup**: Structured data implementation
- **seo-images**: Image optimization
- **seo-sitemap**: XML sitemap analysis and generation
- **seo-backlinks**: Backlink profile analysis
- **seo-geo**: AI search readiness (AEO, GEO, LLMO)
- **seo-local**: Local SEO (GBP, NAP, citations)
- **seo-maps**: Geo-grid rank tracking
- **seo-hreflang**: International/multi-language SEO
- **seo-plan**: Strategic SEO planning
- **seo-programmatic**: Programmatic SEO at scale
- **seo-competitor-pages**: Competitor comparison pages
- **page-cro**: Conversion optimization (not just ranking)
- **analytics-tracking**: Measuring SEO performance
