---
name: seo-baseline
description: >
  SEO baseline: foto inicial del estado organico de un dominio antes de cualquier auditoria.
  GA4 (trafico organico, canales, conversiones, dispositivos), GSC (keywords, landing pages, CTR, posicion media),
  DataForSEO (visibilidad dominio, ranked keywords, competidores). Conclusiones de negocio.
  Triggers: baseline, foto inicial, estado organico, antes de auditar, organic snapshot, traffic baseline,
  como estoy en organico, de donde viene mi trafico, que keywords posiciono.
user-invokable: true
argument-hint: "[url] [periodo?]"
license: MIT
metadata:
  author: Luis
  version: "1.0.0"
  category: seo
  tokens_estimate: 450
---

# SEO Baseline — Foto Inicial del Estado Organico

Genera un diagnostico completo del estado organico actual de un dominio ANTES de hacer cualquier auditoria tecnica. Es el contexto que hace que los findings de la auditoria tengan sentido.

---

## 1. Cuando usar esta skill

- **Antes de una auditoria SEO** (seo-audit) — proporciona el contexto de negocio
- **Cuando el cliente pregunta "como estoy en organico?"**
- **Para establecer KPIs base** antes de empezar a trabajar un proyecto SEO
- **Comparativa periodica** — ejecutar cada 3-6 meses para medir evolucion

---

## 2. Input

| Parametro | Requerido | Default | Ejemplo |
|-----------|-----------|---------|---------|
| URL/dominio | Si | — | `tudominio.com` |
| Periodo | No | 12 meses | `6m`, `3m`, `12m` |
| Competidores | No | Auto-detect via DataForSEO | `competidor1.com, competidor2.com` |
| Propiedad GSC | No | Auto-detect via list_properties | `sc-domain:tudominio.com` |

---

## 3. Graceful Degradation

| Fuente | Disponible | No disponible |
|--------|-----------|---------------|
| GA4 MCP | Trafico organico completo, canales, conversiones, dispositivos, paises | Saltar seccion GA4. Notar limitacion. |
| GSC MCP | Keywords reales, landing pages, CTR, posicion media | Saltar seccion GSC. Notar limitacion. |
| DataForSEO MCP | Visibilidad dominio, ranked keywords, competidores | Saltar seccion competitiva. Notar limitacion. |
| Ninguno disponible | — | Informar que esta skill requiere al menos 1 MCP de datos. No fabricar datos. |

**Regla:** Nunca inventar datos. Nunca bloquear el informe por un MCP caido. Producir valor con lo disponible.

---

## 4. Procedimiento de Ejecucion

### Paso 1: Identificar dominio y propiedades

1. Extraer dominio limpio de la URL proporcionada
2. Si GSC MCP disponible: `list_properties` para encontrar la propiedad correcta
3. Confirmar dominio con el usuario si hay ambiguedad (www vs no-www, subdominio)

### Paso 2: GA4 — Trafico Organico y Canales

Si GA4 MCP disponible, ejecutar estas consultas:

**2a. Trafico organico historico (tendencia mensual)**
```
get_ga4_data:
  dimensions: ["yearMonth"]
  metrics: ["totalUsers", "sessions", "engagedSessions", "bounceRate", "averageSessionDuration"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
  dimension_filter: {"filter": {"fieldName": "sessionDefaultChannelGroup", "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}}}
```

**2b. Canales de trafico (distribucion)**
```
get_ga4_data:
  dimensions: ["sessionDefaultChannelGroup"]
  metrics: ["totalUsers", "sessions", "conversions", "totalRevenue"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
```

**2c. Trafico organico por dispositivo**
```
get_ga4_data:
  dimensions: ["deviceCategory"]
  metrics: ["totalUsers", "sessions", "bounceRate"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
  dimension_filter: {"filter": {"fieldName": "sessionDefaultChannelGroup", "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}}}
```

**2d. Trafico organico por pais (top 10)**
```
get_ga4_data:
  dimensions: ["country"]
  metrics: ["totalUsers", "sessions"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
  dimension_filter: {"filter": {"fieldName": "sessionDefaultChannelGroup", "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}}}
  limit: 10
```

**2e. Landing pages organicas top (por trafico)**
```
get_ga4_data:
  dimensions: ["landingPagePlusQueryString"]
  metrics: ["totalUsers", "sessions", "bounceRate", "averageSessionDuration", "conversions"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
  dimension_filter: {"filter": {"fieldName": "sessionDefaultChannelGroup", "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}}}
  limit: 20
```

**2f. Conversiones organicas (si hay eventos de conversion configurados)**
```
get_ga4_data:
  dimensions: ["eventName"]
  metrics: ["eventCount", "totalRevenue"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
  dimension_filter: {"filterExpression": {"andGroup": {"expressions": [{"filter": {"fieldName": "sessionDefaultChannelGroup", "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}}}, {"filter": {"fieldName": "isConversionEvent", "stringFilter": {"matchType": "EXACT", "value": "true"}}}]}}}
```

**2g. Buscadores (Google vs Bing vs otros)**
```
get_ga4_data:
  dimensions: ["sessionSource"]
  metrics: ["totalUsers", "sessions"]
  date_range_start: "{periodo_inicio}"
  date_range_end: "yesterday"
  dimension_filter: {"filter": {"fieldName": "sessionDefaultChannelGroup", "stringFilter": {"matchType": "EXACT", "value": "Organic Search"}}}
```

### Paso 3: GSC — Keywords y Landing Pages Reales

Si GSC MCP disponible:

**3a. Performance overview**
```
get_performance_overview:
  site_url: "{propiedad_gsc}"
  days: 90
```

**3b. Top keywords (por clicks, ultimos 90 dias)**
```
get_search_analytics:
  site_url: "{propiedad_gsc}"
  start_date: "{90_dias_atras}"
  end_date: "{ayer}"
  dimensions: ["query"]
  row_limit: 50
  sort_by: "clicks"
  sort_direction: "descending"
```

**3c. Top landing pages (por clicks)**
```
get_search_analytics:
  site_url: "{propiedad_gsc}"
  start_date: "{90_dias_atras}"
  end_date: "{ayer}"
  dimensions: ["page"]
  row_limit: 30
  sort_by: "clicks"
  sort_direction: "descending"
```

**3d. Distribucion por dispositivo**
```
get_search_analytics:
  site_url: "{propiedad_gsc}"
  start_date: "{90_dias_atras}"
  end_date: "{ayer}"
  dimensions: ["device"]
```

**3e. Distribucion por pais**
```
get_search_analytics:
  site_url: "{propiedad_gsc}"
  start_date: "{90_dias_atras}"
  end_date: "{ayer}"
  dimensions: ["country"]
  row_limit: 10
  sort_by: "clicks"
  sort_direction: "descending"
```

**3f. Comparativa periodo anterior (tendencia)**
```
compare_search_periods:
  site_url: "{propiedad_gsc}"
  period1_start: "{90_dias_atras}"
  period1_end: "{ayer}"
  period2_start: "{180_dias_atras}"
  period2_end: "{91_dias_atras}"
```

### Paso 4: DataForSEO — Visibilidad y Competidores

Si DataForSEO MCP disponible:

**4a. Domain rank overview**
```
dataforseo_labs_google_domain_rank_overview:
  target: "{dominio}"
  language_code: "es"
  location_code: 2724  (Espana — ajustar segun mercado)
```

**4b. Ranked keywords (top 50)**
```
dataforseo_labs_google_ranked_keywords:
  target: "{dominio}"
  language_code: "es"
  location_code: 2724
  limit: 50
  order_by: ["keyword_data.keyword_info.search_volume,desc"]
```

**4c. Competidores organicos**
```
dataforseo_labs_google_competitors_domain:
  target: "{dominio}"
  language_code: "es"
  location_code: 2724
  limit: 10
```

**4d. Estimacion de trafico (dominio + competidores detectados)**
```
dataforseo_labs_bulk_traffic_estimation:
  targets: ["{dominio}", "{competidor1}", "{competidor2}", "{competidor3}"]
```

**4e. Historical rank overview (para ver tendencia)**
```
dataforseo_labs_google_historical_rank_overview:
  target: "{dominio}"
  language_code: "es"
  location_code: 2724
```

### Paso 5: Analisis y Conclusiones de Negocio

Con todos los datos recopilados, generar conclusiones accionables:

1. **Peso del organico en el negocio**: "Organico representa X% del trafico total y Y% de las conversiones"
2. **Tendencia**: "El trafico organico esta [creciendo/estancado/cayendo] un Z% vs periodo anterior"
3. **Dependencia de marca vs genericas**: Separar keywords de marca de genericas en GSC. "X% del trafico organico viene de busquedas de marca"
4. **Concentracion de trafico**: "Las top 5 landing pages concentran X% del trafico organico — riesgo de concentracion [alto/medio/bajo]"
5. **Gap mobile**: "Mobile representa X% de las impresiones pero solo Y% de los clicks — CTR mobile es Z% vs W% en desktop"
6. **Posicion competitiva**: "El dominio tiene X ranked keywords vs Y del competidor principal. Visibilidad estimada: Z"
7. **Potencial sin cubrir**: "Los competidores posicionan para N keywords donde este dominio no aparece — oportunidad estimada de K visitas/mes"
8. **Quick diagnostic**: Una frase que resuma la situacion. Ej: "Negocio altamente dependiente de trafico de marca con potencial organico generico sin explotar"

### Paso 6: Guardar Informe

Guardar el informe markdown en `{project_dir}/auditorias/seo-baseline-{dominio}-{YYYY-MM-DD}.md`

Crear la carpeta `auditorias/` si no existe.

---

## 5. Formato de Salida

```markdown
# SEO Baseline: {dominio}
**Fecha:** {fecha} | **Periodo analizado:** {periodo}

---

## Resumen Ejecutivo
{Quick diagnostic en 2-3 frases con datos clave}

---

## 1. Trafico Organico (GA4)

### Tendencia mensual
| Mes | Usuarios | Sesiones | Engaged Sessions | Bounce Rate | Duracion media |
|-----|----------|----------|-----------------|-------------|----------------|
{tabla con datos mensuales}

### Distribucion por canal
| Canal | Usuarios | % Total | Sesiones | Conversiones | Revenue |
|-------|----------|---------|----------|-------------|---------|
{tabla — organico resaltado}

### Dispositivos (organico)
| Dispositivo | Usuarios | % | Bounce Rate |
|-------------|----------|----|-------------|

### Paises (organico, top 10)
| Pais | Usuarios | Sesiones |
|------|----------|----------|

### Buscadores
| Buscador | Usuarios | % |
|----------|----------|----|

### Top landing pages organicas
| URL | Usuarios | Bounce Rate | Duracion | Conversiones |
|-----|----------|-------------|----------|-------------|

---

## 2. Search Console (GSC)

### Metricas generales (90 dias)
- Clicks totales: X
- Impresiones totales: X
- CTR medio: X%
- Posicion media: X

### vs periodo anterior
- Clicks: X% [arriba/abajo]
- Impresiones: X% [arriba/abajo]

### Top keywords (por clicks)
| Keyword | Clicks | Impresiones | CTR | Posicion |
|---------|--------|-------------|-----|----------|
{top 30 keywords}

### Keywords de marca vs genericas
- Marca: X clicks (Y%)
- Genericas: X clicks (Y%)

### Top landing pages (por clicks)
| URL | Clicks | Impresiones | CTR | Posicion media |
|-----|--------|-------------|-----|----------------|

### Dispositivos (GSC)
| Dispositivo | Clicks | Impresiones | CTR | Posicion |
|-------------|--------|-------------|-----|----------|

---

## 3. Visibilidad y Competencia (DataForSEO)

### Domain overview
- Ranked keywords: X
- Estimated organic traffic: X/mes
- Domain rank: X

### Tendencia historica de visibilidad
{datos de historical rank overview}

### Top keywords por volumen (DataForSEO)
| Keyword | Posicion | Volumen | CPC | URL |
|---------|----------|---------|-----|-----|

### Competidores organicos
| Dominio | Keywords comunes | Est. traffic | Relevancia |
|---------|-----------------|-------------|-----------|

### Comparativa trafico estimado
| Dominio | Est. monthly traffic |
|---------|---------------------|

---

## 4. Conclusiones de Negocio

### Peso del organico
{analisis con datos}

### Tendencia
{crecimiento/estancamiento/caida con %%}

### Dependencia marca vs genericas
{ratio y riesgo}

### Concentracion de trafico
{top pages y riesgo}

### Gap mobile
{diferencia CTR mobile vs desktop}

### Posicion competitiva
{vs competidores principales}

### Potencial sin cubrir
{keywords de competidores donde no aparece}

---

## 5. Datos Disponibles / Limitaciones
- GA4: [disponible/no disponible]
- GSC: [disponible/no disponible]
- DataForSEO: [disponible/no disponible]
- Notas: {limitaciones encontradas}
```

---

## 6. Integracion con seo-audit

Cuando `seo-audit` se ejecuta en modo Full, debe:
1. Verificar si existe un baseline reciente (< 30 dias) en `auditorias/`
2. Si existe: leer y usar como contexto para priorizar findings
3. Si no existe: sugerir ejecutar `seo-baseline` primero
4. Los datos del baseline alimentan la priorizacion por negocio del action plan

---

## 7. Notas Tecnicas

- **Fechas GA4**: Usar formato YYYY-MM-DD para date_range_start/end. Relativos: "7daysAgo", "30daysAgo", "365daysAgo", "yesterday"
- **Location codes DataForSEO**: Espana = 2724, Mexico = 2484, Colombia = 2170, Argentina = 2032, USA = 2840
- **Language codes**: es, en, pt, fr, de
- **Separar marca de genericas**: Buscar en las keywords de GSC las que contienen el nombre de marca/dominio. Todo lo demas es generico.
- **NO fabricar datos**: Si un MCP no responde, dejar la seccion vacia con nota. Nunca estimar manualmente.
- **Periodo default**: 12 meses para GA4 (tendencia), 90 dias para GSC (datos mas fiables), historico completo para DataForSEO

---

## Related Skills

- **seo-audit**: Orquestador — usa baseline como contexto
- **seo-technical**: Audit tecnico (se beneficia del contexto baseline)
- **seo-content**: Calidad contenido (cruza con landing pages del baseline)
- **seo-backlinks**: Perfil de enlaces (comparte datos competitivos)
- **seo-report**: Genera el informe visual HTML
