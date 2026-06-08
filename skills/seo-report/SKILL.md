---
name: seo-report
description: "Generate a visual HTML report from SEO audit results. Clean report design system: sidebar navigation, KPI cards, Chart.js gauges, semaphore tags, callouts. Single self-contained HTML file. Use after seo-audit completes."
user-invokable: true
argument-hint: "[domain] [output-path?]"
metadata:
  version: "1.1.0"
  category: seo
---

# SEO Report Generator v1.0

Generate a professional HTML report from SEO audit results. Clean, self-contained `.html` file that opens in any browser.

---

## When to Use

- After `seo-audit` completes (orchestrator calls this as final step)
- User asks for "informe visual", "HTML report", "report bonito"
- User runs `/seo-report domain.com`

---

## Input

The report needs these data points from the audit:

| Data | Source | Required |
|------|--------|----------|
| Domain | User / audit | Yes |
| Overall score (0-100) | seo-audit aggregation | Yes |
| Module sub-scores | Each module result | Yes |
| Findings per module | Each module result | Yes |
| Business type detected | seo-audit Step 2 | Yes |
| Modules run / skipped | seo-audit execution | Yes |
| Prioritized action plan | seo-audit Step 6 | Yes |

---

## Output

A single `.html` file. Save path logic:

1. **If the project has an `auditorias/` folder** → save there
2. **If the project directory exists but no `auditorias/`** → create `auditorias/` and save there
3. **If user specifies a path** → use that path
4. **Fallback** → current working directory

**Always create the `auditorias/` folder if it doesn't exist.** All audit outputs (markdown and HTML) go in the same folder.

Default filename: `seo-audit-{domain}-{YYYY-MM-DD}.html`

---

## HTML Template Structure

Generate an HTML file following this **exact** design system. All CSS is inline (in `<style>`). Chart.js loaded via CDN.

### Design Tokens (CSS Variables)

```css
:root {
  --primary: #0170B9;
  --primary-light: #e8f4fc;
  --navy: #032259;
  --heading: #3a3a3a;
  --body: #333740;
  --bg: #FFFFFF;
  --bg-alt: #F5F5F5;
  --border: #E5E5E5;
  --white: #FFFFFF;
  --success: #2E7D32;
  --warning: #F57C00;
  --danger: #C62828;
  --sidebar-width: 250px;
}
```

### Page Layout

```
┌──────────┬────────────────────────────────────────┐
│ SIDEBAR  │  MAIN CONTENT                          │
│ (fixed)  │  max-width: 940px                      │
│          │  padding: 40px 48px                     │
│ Logo     │                                        │
│ Domain   │  [Header: title + date + score badge]  │
│ Date     │                                        │
│          │  [Section per module]                   │
│ Nav:     │                                        │
│ 01 Over  │  [Action Plan]                         │
│ 02 Tech  │                                        │
│ 03 Cont  │  [Footer]                              │
│ ...      │                                        │
└──────────┴────────────────────────────────────────┘
```

### Sidebar

```html
<aside class="sidebar">
  <div class="sidebar-logo">
    <h2>SEO AUDIT</h2>
    <h3>{domain}</h3>
    <p class="sidebar-date">{date}</p>
  </div>
  <nav>
    <a href="#overview" class="active"><span class="nav-number">01</span> Overview</a>
    <!-- One link per module that was executed -->
    <a href="#technical"><span class="nav-number">02</span> Technical</a>
    <a href="#content"><span class="nav-number">03</span> Content</a>
    <!-- ... -->
    <a href="#actions"><span class="nav-number">N</span> Action Plan</a>
  </nav>
</aside>
```

Only include nav links for modules that actually ran. Number sequentially.

### Sidebar CSS

```css
.sidebar {
  position: fixed; top: 0; left: 0;
  width: var(--sidebar-width); height: 100vh;
  background: var(--navy); color: var(--white);
  overflow-y: auto; padding: 24px 0; z-index: 100;
}
.sidebar-logo { padding: 0 20px 20px; border-bottom: 1px solid rgba(255,255,255,0.1); margin-bottom: 16px; }
.sidebar-logo h2 { font-size: 13px; font-weight: 700; letter-spacing: 0.5px; text-transform: uppercase; color: rgba(255,255,255,0.5); }
.sidebar-logo h3 { font-size: 15px; font-weight: 700; margin-top: 4px; }
.sidebar-date { font-size: 12px; color: rgba(255,255,255,0.4); margin-top: 4px; }
.sidebar nav a {
  display: block; padding: 10px 20px;
  color: rgba(255,255,255,0.7); text-decoration: none;
  font-size: 13px; border-left: 3px solid transparent; transition: all 0.2s;
}
.sidebar nav a:hover, .sidebar nav a.active {
  background: rgba(255,255,255,0.08); color: var(--white); border-left-color: var(--primary);
}
.sidebar nav a .nav-number { display: inline-block; width: 22px; color: rgba(255,255,255,0.35); font-size: 11px; }
```

### Score Badge (Header)

After the report title, show the overall score as a large colored badge:

```html
<div class="score-badge score-{level}">
  <span class="score-value">{score}</span>
  <span class="score-max">/100</span>
  <span class="score-label">{label}</span>
</div>
```

Score level classes:
- `score-excellent` (90-100): `background: #e8f5e9; color: #2E7D32; border-color: #2E7D32`
- `score-good` (70-89): `background: #e8f5e9; color: #2E7D32; border-color: #2E7D32`
- `score-needs-work` (50-69): `background: #fff3e0; color: #F57C00; border-color: #F57C00`
- `score-poor` (30-49): `background: #ffebee; color: #C62828; border-color: #C62828`
- `score-critical` (0-29): `background: #ffebee; color: #C62828; border-color: #C62828`

```css
.score-badge {
  display: inline-flex; align-items: baseline; gap: 4px;
  padding: 12px 24px; border-radius: 10px; border: 2px solid;
  margin: 16px 0;
}
.score-value { font-size: 42px; font-weight: 700; }
.score-max { font-size: 18px; font-weight: 400; opacity: 0.6; }
.score-label { font-size: 14px; font-weight: 600; margin-left: 12px; }
```

### Overview Section

The first section shows:

1. **Sub-score KPI cards** in a grid — one card per module that ran:

```html
<div class="kpi-grid">
  <div class="kpi-card">
    <div class="kpi-value">{sub_score}</div>
    <div class="kpi-label">{module_name}</div>
    <div class="kpi-change {level}">{weight}% weight</div>
  </div>
  <!-- repeat per module -->
</div>
```

KPI card level: `positive` (>=70), `neutral` (50-69), `negative` (<50).

2. **Radar chart** (Chart.js) showing all sub-scores:

```html
<div class="chart-container">
  <canvas id="radarChart" width="400" height="400"></canvas>
</div>
<script>
new Chart(document.getElementById('radarChart'), {
  type: 'radar',
  data: {
    labels: [/* module names */],
    datasets: [{
      label: 'Score',
      data: [/* sub-scores */],
      backgroundColor: 'rgba(1, 112, 185, 0.15)',
      borderColor: '#0170B9',
      borderWidth: 2,
      pointBackgroundColor: '#0170B9'
    }]
  },
  options: {
    scales: { r: { beginAtZero: true, max: 100, ticks: { stepSize: 20 } } },
    plugins: { legend: { display: false } }
  }
});
</script>
```

3. **Executive summary** paragraph + top 5 critical issues as callout-danger + top 5 quick wins as callout-success.

### Module Sections

Each module that ran gets its own `<div class="section">` with:

```html
<div class="section" id="{module_id}">
  <h2 class="section-title">{Module Name} <span class="tag tag-{level}">{sub_score}/100</span></h2>

  <!-- Findings table -->
  <table>
    <thead>
      <tr>
        <th>Issue</th>
        <th>Severity</th>
        <th>Impact</th>
        <th>Status</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td>{finding description}</td>
        <td><span class="tag tag-{severity}">{Critical|High|Medium|Low}</span></td>
        <td>{impact description}</td>
        <td><span class="tag tag-danger">Needs Fix</span></td>
      </tr>
      <!-- repeat per finding -->
    </tbody>
  </table>

  <!-- Recommendations as callouts -->
  <div class="callout callout-{type}">
    <strong>{recommendation title}</strong><br>
    {recommendation detail}
  </div>
</div>
```

Severity tag mapping:
- Critical: `tag-danger`
- High: `tag-warning`
- Medium: `tag-info`
- Low: `tag-success`

### Action Plan Section

```html
<div class="section" id="actions">
  <h2 class="section-title">Action Plan</h2>

  <h3 class="subsection-title">Critical — fix immediately</h3>
  <!-- action-item cards for critical issues -->

  <h3 class="subsection-title">High — fix within 1 week</h3>
  <!-- action-item cards -->

  <h3 class="subsection-title">Medium — fix within 1 month</h3>
  <!-- action-item cards -->

  <h3 class="subsection-title">Low — backlog</h3>
  <!-- action-item cards -->
</div>
```

Each action:
```html
<div class="action-item">
  <h4>{action title}</h4>
  <p>{what to do + why}</p>
  <p><span class="tag tag-info">{source module}</span></p>
</div>
```

### Component CSS (report design system)

Include these component styles exactly:

```css
/* Reset + base */
* { margin: 0; padding: 0; box-sizing: border-box; }
body { font-family: 'Open Sans', sans-serif; font-size: 14px; line-height: 1.65; color: var(--body); background: var(--bg-alt); }
.main { margin-left: var(--sidebar-width); padding: 40px 48px 80px; max-width: 940px; }

/* Sections */
.section { margin-bottom: 48px; scroll-margin-top: 24px; }
.section-title { font-size: 20px; font-weight: 700; color: var(--navy); padding-bottom: 10px; border-bottom: 2px solid var(--primary); margin-bottom: 24px; }
.subsection-title { font-size: 15px; font-weight: 700; color: var(--heading); margin: 24px 0 12px; }

/* KPI cards */
.kpi-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(160px, 1fr)); gap: 16px; margin: 20px 0; }
.kpi-card { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 16px; text-align: center; }
.kpi-card .kpi-value { font-size: 26px; font-weight: 700; color: var(--navy); }
.kpi-card .kpi-label { font-size: 12px; color: var(--body); margin-top: 4px; }
.kpi-card .kpi-change { font-size: 12px; font-weight: 600; margin-top: 4px; }
.kpi-change.positive { color: var(--success); }
.kpi-change.negative { color: var(--danger); }
.kpi-change.neutral { color: var(--warning); }

/* Tables */
table { width: 100%; border-collapse: collapse; margin: 16px 0; font-size: 13px; }
thead th { background: var(--navy); color: var(--white); padding: 10px 12px; text-align: left; font-weight: 600; font-size: 12px; text-transform: uppercase; letter-spacing: 0.3px; }
thead th:first-child { border-radius: 6px 0 0 0; }
thead th:last-child { border-radius: 0 6px 0 0; }
tbody tr:nth-child(even) { background: var(--bg-alt); }
tbody td { padding: 9px 12px; border-bottom: 1px solid var(--border); }

/* Tags */
.tag { display: inline-block; padding: 2px 8px; border-radius: 4px; font-size: 11px; font-weight: 600; }
.tag-success { background: #e8f5e9; color: var(--success); }
.tag-warning { background: #fff3e0; color: var(--warning); }
.tag-danger { background: #ffebee; color: var(--danger); }
.tag-info { background: var(--primary-light); color: var(--primary); }

/* Charts */
.chart-container { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 20px; margin: 20px 0; }
.chart-row { display: grid; grid-template-columns: 1fr 1fr; gap: 20px; margin: 20px 0; }
.chart-title { font-size: 13px; font-weight: 700; color: var(--heading); margin-bottom: 12px; text-align: center; }

/* Callouts */
.callout { padding: 14px 18px; border-radius: 6px; margin: 16px 0; font-size: 13px; }
.callout-info { background: var(--primary-light); border-left: 3px solid var(--primary); }
.callout-success { background: #e8f5e9; border-left: 3px solid var(--success); }
.callout-warning { background: #fff3e0; border-left: 3px solid var(--warning); }
.callout-danger { background: #ffebee; border-left: 3px solid var(--danger); }

/* Action items */
.action-item { background: var(--white); border: 1px solid var(--border); border-radius: 8px; padding: 16px; margin: 12px 0; }
.action-item h4 { font-size: 14px; font-weight: 700; color: var(--navy); margin-bottom: 6px; }
.action-item p { font-size: 13px; margin-bottom: 4px; }

/* Lists */
ul, ol { margin: 8px 0 12px 20px; }
li { margin-bottom: 4px; }
p { margin-bottom: 12px; }
strong { color: var(--heading); font-weight: 600; }
```

### Responsive

Include this media query block:

```css
@media (max-width: 768px) {
  .sidebar { position: sticky; top: 0; width: 100%; height: auto; padding: 16px 0; }
  .sidebar nav { display: flex; flex-wrap: wrap; gap: 4px; padding: 0 12px; }
  .sidebar nav a { padding: 6px 10px; font-size: 12px; border-left: none; border-radius: 4px; }
  .sidebar nav a .nav-number { display: none; }
  .main { margin-left: 0; padding: 20px 16px 60px; }
  .kpi-grid { grid-template-columns: repeat(2, 1fr); }
  .chart-row { grid-template-columns: 1fr; }
  table { display: block; overflow-x: auto; }
}
```

### Active Nav Tracking (JavaScript)

Add this script at the bottom of `<body>`:

```html
<script>
// Highlight active nav link on scroll
const sections = document.querySelectorAll('.section');
const navLinks = document.querySelectorAll('.sidebar nav a');
const observer = new IntersectionObserver(entries => {
  entries.forEach(entry => {
    if (entry.isIntersecting) {
      navLinks.forEach(l => l.classList.remove('active'));
      const link = document.querySelector('.sidebar nav a[href="#' + entry.target.id + '"]');
      if (link) link.classList.add('active');
    }
  });
}, { rootMargin: '-20% 0px -60% 0px' });
sections.forEach(s => observer.observe(s));
</script>
```

### External Dependencies

Only two:
```html
<link href="https://fonts.googleapis.com/css2?family=Open+Sans:wght@400;600;700&display=swap" rel="stylesheet">
<script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.7/dist/chart.umd.min.js"></script>
```

---

## Rules

1. **Only include sections for modules that ran.** If backlinks didn't run, no backlinks section.
2. **Sidebar nav is dynamic.** Number and list only the sections present.
3. **All data comes from the audit.** Never invent scores or findings.
4. **One HTML file.** No external CSS files, no images, no build step.
5. **Spanish by default.** Labels, section titles, action plan — all in Spanish. Switch to English if user requests.
6. **Score colors are semantic.** Green >= 70, orange 50-69, red < 50.
7. **Chart.js radar chart in overview.** Shows all sub-scores at a glance.
8. **Findings table per module.** Issue | Severity | Impact | Status columns.
9. **Action plan consolidated.** All findings grouped by priority (Rango A-D if baseline available, else Critical/High/Medium/Low), with source module tagged.
10. **Implementation timeline.** Always include the Gantt chart after the action plan. Map tasks to weeks based on priority ranking.
11. **File name format:** `seo-audit-{domain}-{YYYY-MM-DD}.html`

---

## Implementation Timeline (Gantt)

After the Action Plan section, include a visual implementation timeline. This helps clients understand the execution order and expected delivery windows.

### Gantt Section HTML

```html
<div class="section" id="timeline">
  <h2 class="section-title">Cronograma de Implementacion</h2>
  <p style="margin-bottom: 20px; font-size: 13px; color: var(--body);">
    Estimacion de tiempos basada en la priorizacion del action plan. Las tareas de Rango A arrancan inmediatamente.
  </p>

  <div class="gantt-container">
    <div class="gantt-header">
      <div class="gantt-label-col">Tarea</div>
      <div class="gantt-timeline-col">
        <div class="gantt-week">S1</div>
        <div class="gantt-week">S2</div>
        <div class="gantt-week">S3</div>
        <div class="gantt-week">S4</div>
        <div class="gantt-week">S5</div>
        <div class="gantt-week">S6</div>
        <div class="gantt-week">S7</div>
        <div class="gantt-week">S8</div>
      </div>
    </div>

    <!-- Rango A -->
    <div class="gantt-group-label">Rango A — Impacto directo en facturacion</div>
    <!-- Repeat for each Rango A task -->
    <div class="gantt-row">
      <div class="gantt-label-col">{task name}</div>
      <div class="gantt-timeline-col">
        <div class="gantt-bar gantt-bar-a" style="grid-column: {start} / {end};">{duration}</div>
      </div>
    </div>

    <!-- Rango B -->
    <div class="gantt-group-label">Rango B — Impacto en trafico cualificado</div>
    <!-- Rango B tasks -->

    <!-- Rango C -->
    <div class="gantt-group-label">Rango C — Mejoras tecnicas</div>
    <!-- Rango C tasks -->
  </div>
</div>
```

### Gantt CSS

```css
/* Gantt timeline */
.gantt-container { background: var(--white); border: 1px solid var(--border); border-radius: 8px; overflow: hidden; margin: 20px 0; }
.gantt-header { display: grid; grid-template-columns: 220px 1fr; border-bottom: 2px solid var(--border); }
.gantt-header .gantt-label-col { padding: 10px 14px; font-weight: 700; font-size: 12px; color: var(--navy); text-transform: uppercase; }
.gantt-header .gantt-timeline-col { display: grid; grid-template-columns: repeat(8, 1fr); }
.gantt-week { padding: 10px 4px; text-align: center; font-size: 11px; font-weight: 600; color: var(--body); border-left: 1px solid var(--border); }
.gantt-group-label { padding: 8px 14px; font-size: 12px; font-weight: 700; color: var(--navy); background: var(--bg-alt); border-bottom: 1px solid var(--border); }
.gantt-row { display: grid; grid-template-columns: 220px 1fr; border-bottom: 1px solid var(--border); min-height: 36px; align-items: center; }
.gantt-row:hover { background: var(--bg-alt); }
.gantt-row .gantt-label-col { padding: 6px 14px; font-size: 12px; color: var(--body); }
.gantt-row .gantt-timeline-col { display: grid; grid-template-columns: repeat(8, 1fr); padding: 4px 0; position: relative; }
.gantt-bar { border-radius: 4px; padding: 3px 8px; font-size: 10px; font-weight: 600; color: var(--white); white-space: nowrap; }
.gantt-bar-a { background: var(--danger); }
.gantt-bar-b { background: var(--warning); }
.gantt-bar-c { background: var(--primary); }
.gantt-bar-d { background: #9E9E9E; }
```

### Timeline Logic

1. Map each action plan item to the gantt based on its Rango (A/B/C/D)
2. Estimate durations:
   - Rango A tasks: start week 1, 1-2 weeks each
   - Rango B tasks: start after Rango A completes, 1-2 weeks each
   - Rango C tasks: start after Rango B, 2-3 weeks each
   - Rango D tasks: backlog marker at weeks 7-8
3. Use `grid-column: {start} / {end}` to position bars
4. If audit used business-priority ranking (from baseline), group by Rango A-D
5. If audit used classic priority (no baseline), group by Critical/High/Medium/Low

### Sidebar Nav Update

Add the timeline as the last section before the footer:
```html
<a href="#timeline"><span class="nav-number">N</span> Cronograma</a>
```

---

## Footer

```html
<div style="margin-top: 60px; padding-top: 20px; border-top: 1px solid var(--border); font-size: 12px; color: #999;">
  Generated with seo-audit-ia &middot; {date} &middot; <a href="https://github.com/Luimarcabai/seo-audit-ia" style="color: var(--primary);">github.com/Luimarcabai/seo-audit-ia</a>
</div>
```

---

## Related Skills

- **seo-audit**: Orchestrator that generates the data for this report
- All module skills provide the findings data
