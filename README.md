# seo-audit-ia

Auditoría SEO completa de tu web con un comando, dentro de Claude Code.

`/seo-audit tudominio.com` reparte el trabajo en un equipo de skills especializadas —una por frente— y te devuelve un informe con nota de salud SEO (0–100) y un plan de acción priorizado por impacto en tu negocio: primero lo que toca tu facturación, después lo que puede esperar.

## Instalación

Dentro de Claude Code:

```
/plugin marketplace add Luimarcabai/seo-audit-ia
/plugin install seo-audit@seo-audit-ia
```

## Qué audita

Cada skill cubre un frente. El orquestador detecta tu tipo de negocio y enciende solo los que te aplican.

**Siempre:**
- `seo-technical` — rastreo, indexación, velocidad (Core Web Vitals), seguridad
- `seo-content` — calidad, E-E-A-T, palabras clave, enlaces internos
- `seo-page` — análisis a fondo de una página concreta
- `schema-markup` — datos estructurados (rich results)
- `seo-sitemap` — mapa XML del sitio
- `seo-images` — peso, formatos, texto alternativo, carga
- `seo-geo` — visibilidad en búsqueda con IA (AI Overviews, ChatGPT, Perplexity)

**Si vendes online o compites fuerte:**
- `seo-backlinks` — perfil de enlaces y enlaces tóxicos *(requiere DataForSEO)*

**Si tienes negocio local:**
- `seo-local` — ficha de Google, reseñas, NAP, búsqueda local
- `seo-maps` — posición en el mapa por zonas y competencia cercana *(requiere DataForSEO)*

**Si tu web es multi-idioma:**
- `seo-hreflang` — idiomas y países bien apuntados

Más `seo-baseline` (foto inicial del tráfico antes de auditar) y `seo-report` (informe visual en HTML).

## Conectores (opcional, pero suman)

Las skills usan tus datos a través de MCP:

- **DataForSEO** (competencia, keywords, enlaces) — de pago:
  ```
  claude mcp add --transport http dataforseo https://mcp.dataforseo.com/http --header "Authorization: Basic TU_TOKEN"
  ```
  `TU_TOKEN` = tu login y password de API (pestaña *API Access* de DataForSEO) en Base64, formato `login:password`.
- **Google Search Console** y **Google Analytics 4** — con tu cuenta de Google. Pídeselo a Claude: *"Quiero conectar Google Search Console a Claude por MCP, guíame paso a paso"*.

Sin conectores la auditoría funciona igual, con menos datos en esos frentes.

## Uso

```
/seo-audit tudominio.com
```

## Sígueme

Monto y pruebo sistemas de IA aplicada a negocio, y comparto lo que funciona. Si quieres más como este, sígueme en Instagram: **[@luimarc_ia](https://instagram.com/luimarc_ia)**.

## Créditos

Construido sobre skills MIT de [Corey Haines](https://github.com/coreyhaines31/marketingskills) (marketingskills) y [agricidaniel](https://github.com/AgriciDaniel/claude-seo) (claude-seo), adaptadas y ensambladas. Ver [NOTICE](NOTICE).

## Licencia

MIT — ver [LICENSE](LICENSE).
