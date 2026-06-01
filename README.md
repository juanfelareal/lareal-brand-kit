# LA REAL · Brand Kit

Sistema de identidad portable de LA REAL. Copia esta carpeta a cualquier proyecto, enlaza el CSS, y obtienes el look & feel oficial de la agencia en HTML/CSS puro (sin frameworks, sin build).

## Estructura

```
lareal-brand-kit/
├── README.md              ← Este archivo
├── starter-report.html    ← Plantilla lista para reportes mensuales
└── assets/
    ├── lr-brand.css       ← Sistema completo (tokens, componentes, animaciones)
    ├── iso.png            ← Isotipo (silueta — se recolorea por CSS mask)
    ├── iso-navy.png       ← Isotipo en tinta
    ├── iso-green.png      ← Isotipo en señal
    ├── iso-white.png      ← Isotipo en papel (para fondos oscuros)
    ├── charts.css         ← Librería de gráficos set 1 (KPIs, barras, esferas)
    ├── charts2.css        ← Set 2 (donut, gauge, embudo, waffle, heatmap…)
    └── charts3.css        ← Set 3 (radar, lollipop, sparklines, treemap, sankey…)
```

## Setup rápido (3 pasos)

1. **Copia** la carpeta `assets/` a tu proyecto.
2. **En tu HTML**, en `<head>`:
   ```html
   <link href="https://fonts.googleapis.com/css2?family=Inter+Tight:wght@400;500;600;700;800&family=Space+Mono:wght@400;700&display=swap" rel="stylesheet" />
   <link rel="stylesheet" href="assets/lr-brand.css" />
   ```
3. **En tu `<html>`**, declara el tema:
   ```html
   <html lang="es" data-theme="papel">
   ```

Listo. Tu página ya hereda fondo papel cream, tinta navy, Inter Tight, grano sutil y todos los componentes.

---

## Design tokens (custom properties)

Definidos en `:root` dentro de `lr-brand.css`. Sobrescríbelos en línea si necesitas variar.

### Colores
| Variable | Hex | Uso |
|---|---|---|
| `--navy` | `#0A192B` | Texto principal, fondos oscuros |
| `--green` | `#44BF47` | Acento, CTAs, datos destacados |
| `--paper` | `#ECE5D6` | Fondo base (cream) |
| `--salvia` | `#7FB9BC` | Secundario |
| `--gris` | `#E5E5E5` | Neutros |

Aliases temáticos: `--bg`, `--ink`, `--accent`, `--hairline`, `--soft`, `--on-accent`.

### Tipografía
| Variable | Familia | Uso |
|---|---|---|
| `--display` | Inter Tight (Helvetica Neue equivalent) | Títulos H1-H4 |
| `--body` | Inter Tight | Párrafos, UI |
| `--mono` | Space Mono | Labels editoriales, datos, fechas |

Defaults: `--display-weight: 700`, `--display-tracking: -0.035em`.

### Layout
- `--maxw: 1320px` — ancho máximo de contenido
- `--gutter: clamp(32px, 7vw, 128px)` — padding lateral responsive

---

## Color por servicio/marca

Cada página puede tener su propio "mundo" de color. Setea `--svc` en el `<html>`:

```html
<html lang="es" data-theme="papel" style="--svc: #44BF47"> <!-- verde -->
<html lang="es" data-theme="papel" style="--svc: #C8881F"> <!-- ámbar -->
<html lang="es" data-theme="papel" style="--svc: #7B5BC9"> <!-- violeta -->
<html lang="es" data-theme="papel" style="--svc: #2563CA"> <!-- azul -->
```

Todos los elementos con `var(--svc)` (CTAs, pills, accents, dots) toman este color. Lo demás (texto, fondo) sigue siendo navy/papel.

---

## Componentes que ya trae el CSS

### Layout
```html
<div class="wrap"> ... </div>            <!-- max-width + padding -->
<section class="section wrap"> ... </section>
```

### Logo lockup
```html
<span class="logo">
  <span class="iso"></span>
  LA REAL<span class="dot">.</span>
</span>
```

### Nav sticky
```html
<nav class="nav">
  <div class="wrap nav-inner">
    [logo]   [nav-right]
  </div>
</nav>
```

### Mono label (editorial marker)
```html
<div class="mono accent">· 01 / Sección</div>
```

### Hero
```html
<section class="hero wrap">
  <div class="hero-top"><span class="dot"></span> Eyebrow</div>
  <h1>Headline grande <em>con acento en color.</em></h1>
  <div class="hero-row">
    <p class="hero-lead">Bajada de 1-2 líneas.</p>
    <div>
      <div class="hero-meta">
        <span class="pill"><span class="dot"></span> Tag 1</span>
      </div>
      <div class="hero-ctas">
        <a class="cta primary lg" href="#">CTA principal →</a>
        <a class="cta ghost" href="#">CTA secundario</a>
      </div>
    </div>
  </div>
</section>
```

### Section header (con hairline divider)
```html
<div class="section-head">
  <div class="lead-col">
    <div class="mono accent">· 02 / Sección</div>
    <h2>Título grande <em>de la sección.</em></h2>
  </div>
  <div class="sub">Subtítulo o descripción a la derecha.</div>
</div>
```

### Pillars (3 columnas)
```html
<div class="pillars">
  <div class="pillar">
    <div class="ic">01 / Fase</div>
    <h4>Título</h4>
    <p>Descripción.</p>
  </div>
  ...
</div>
```

### Lista cualificadora
```html
<ul class="lr-list">
  <li>Punto 1.</li>
  <li>Punto 2.</li>
</ul>
```

### Steps grid (2 columnas)
```html
<div class="steps">
  <div class="step">
    <span class="n">01 / Etapa</span>
    <span class="dur">Semana 1</span>
    <h4>Nombre</h4>
    <p>Descripción.</p>
  </div>
  ...
</div>
```

### Includes grid (4 columnas)
```html
<div class="includes">
  <div class="include">
    <div class="ic">01</div>
    <div class="label">Item</div>
  </div>
  ...
</div>
```

### Price card
```html
<section class="price wrap">
  <div class="price-card">
    <div class="label">Inversión</div>
    <div class="amount"><em>$1.750.000</em></div>
    <div class="unit">COP / mes</div>
    <div class="usd">≈ $440 USD / mes</div>
    <div class="note">Nota fina con términos.</div>
  </div>
</section>
```

### Closing CTA
```html
<section class="close-cta wrap">
  <h2>¿Listo para <em>despegar?</em></h2>
  <p>Subtítulo.</p>
  <a class="cta primary lg" href="#">CTA →</a>
</section>
```

### Footer
```html
<footer class="foot">
  <div class="wrap foot-inner">
    <span class="logo">...</span>
    <div class="foot-meta">
      <a href="mailto:...">hola@lareal.co</a>
      <span>© 2026</span>
    </div>
  </div>
</footer>
```

### WhatsApp flotante (opcional)
```html
<a class="wa" href="https://wa.me/..." target="_blank">
  <svg viewBox="0 0 24 24" fill="currentColor"><!-- icon --></svg>
  <span class="wa-label">Escríbenos</span>
</a>
```

### Vectores animados (decorativos)
Hay 4 motifs disponibles. Cada uno usa `currentColor` y se anima solo. Inserta el SVG que necesites:

```html
<!-- Línea de crecimiento (Growth Advisor) -->
<svg class="lr-vector" viewBox="0 0 120 120" fill="none">
  <path d="M16 98 H104" stroke="currentColor" stroke-opacity=".22" stroke-width="2.5"/>
  <path class="draw" d="M20 90 L42 68 L62 78 L84 40 L102 24" stroke="currentColor" stroke-width="3.5"/>
  <circle class="tip" cx="102" cy="24" r="5.5" fill="currentColor"/>
</svg>

<!-- Target concéntrico (foco) -->
<svg class="lr-vector" viewBox="0 0 120 120" fill="none">
  <circle class="ring r3" cx="60" cy="60" r="46" stroke="currentColor" stroke-width="2.5"/>
  <circle class="ring r2" cx="60" cy="60" r="46" stroke="currentColor" stroke-width="2.5"/>
  <circle class="ring r1" cx="60" cy="60" r="46" stroke="currentColor" stroke-width="2.5"/>
  <circle cx="60" cy="60" r="9" fill="currentColor"/>
</svg>

<!-- Constelación de 5 nodos (proceso) -->
<svg class="lr-vector" viewBox="0 0 120 120" fill="none">
  <path d="M18 92 L40 52 L60 72 L82 32 L102 58" stroke="currentColor" stroke-opacity=".28" stroke-width="2.5"/>
  <circle class="node n1" cx="18" cy="92" r="6" fill="currentColor"/>
  <circle class="node n2" cx="40" cy="52" r="6" fill="currentColor"/>
  <circle class="node n3" cx="60" cy="72" r="6" fill="currentColor"/>
  <circle class="node n4" cx="82" cy="32" r="6" fill="currentColor"/>
  <circle class="node n5" cx="102" cy="58" r="6" fill="currentColor"/>
</svg>

<!-- Sistema orbital (ecosistema) -->
<svg class="lr-vector" viewBox="0 0 120 120" fill="none">
  <circle cx="60" cy="60" r="9" fill="currentColor"/>
  <g class="orbit">
    <circle cx="60" cy="60" r="38" stroke="currentColor" stroke-opacity=".22" stroke-width="2.5"/>
    <circle cx="98" cy="60" r="5.5" fill="currentColor"/>
  </g>
  <g class="orbit rev">
    <ellipse cx="60" cy="60" rx="50" ry="24" stroke="currentColor" stroke-opacity=".22" stroke-width="2.5"/>
    <circle cx="110" cy="60" r="4.5" fill="currentColor"/>
  </g>
</svg>
```

---

## Para reportes de cliente

Usa `starter-report.html` como punto de partida. Ya viene con:
- Hero con nombre del cliente + periodo
- **01 / Números del mes** — KPI strip de 4 columnas con deltas ↑↓
- **02 / Resultados por canal** — Cards lado a lado: Email vs Pauta digital (con sparkline + stats + nota)
- **03 / Productos más vendidos** — Ranking editorial Top 5 (rank + nombre + uds + revenue + barra + % del mes)
- **04 / Análisis** — Cards de insights (Lo bueno / A vigilar / Decisión)
- **05 / Próximo mes** — Prioridades como steps grid
- Footer

**Reemplaza los slots** `{{CLIENTE}}`, `{{PERIODO}}`, `{{HEADLINE}}`, `{{RESUMEN_EJECUTIVO}}`, etc.

Para gráficos avanzados, descomenta las 3 líneas de `charts*.css` en el head y úsalos según el Brand Book (~34 tipos disponibles).

### Channel card (Email / Pauta / cualquier canal)

```html
<article class="channel">
  <header class="channel-head">
    <span class="name">Email</span>
    <span class="channel-tag">Owned</span>
  </header>
  <div class="channel-metric">
    <span class="amount"><em>$33M</em></span>
    <span class="unit">COP en revenue atribuido</span>
    <span class="delta up">↑ +62% vs mes anterior</span>
  </div>
  <svg class="spark" viewBox="0 0 200 56" preserveAspectRatio="none">
    <path class="area" d="M0,42 L40,40 L80,30 L120,22 L160,14 L200,8 L200,56 L0,56 Z"/>
    <path class="line" d="M0,42 L40,40 L80,30 L120,22 L160,14 L200,8"/>
    <circle class="dot" cx="200" cy="8" r="3.5"/>
  </svg>
  <dl class="stats">
    <div><dt>Open rate</dt><dd>38.2%</dd></div>
    <div><dt>Click rate</dt><dd>4.1%</dd></div>
    <div><dt>Envíos</dt><dd>14</dd></div>
  </dl>
  <p class="channel-note">Nota cualitativa sobre el canal.</p>
</article>
```

Envuelve 2 o más en `<div class="channels">` para que se acomoden en grid (mobile colapsa a 1 columna).

Los estilos viven en el `<style>` del starter (no en `lr-brand.css` global, porque es específico de reportes). Cópialos cuando armes un reporte nuevo.

### Top products ranking

Ranking editorial responsive — mobile colapsa a 3 filas (rank+nombre+revenue / units+pct / bar full-width):

```html
<ol class="ranking">
  <li class="rank-row">
    <span class="rank">01</span>
    <span class="rank-name">Producto bestseller</span>
    <span class="rank-units">242 uds</span>
    <span class="rank-revenue"><em>$14.5M</em></span>
    <span class="rank-bar"><span class="rank-bar-fill" style="--p: 100%"></span></span>
    <span class="rank-pct">8% del mes</span>
  </li>
  <!-- repite por cada producto -->
</ol>
```

- `--p` en `.rank-bar-fill`: relativo al líder (el #1 = 100%, los demás escalados).
- `.rank-pct`: contribución del producto al revenue total del mes.
- Funciona con cualquier número de filas (no solo top 5).

---

## Reglas de oro

1. **Una página = un `--svc`.** Cada cliente o servicio = su propio color. El verde de marca (`#44BF47`) es default.
2. **Un gráfico = una escala de color.** Nunca uses la paleta completa en un solo chart. Resalta solo el dato que importa.
3. **Espacio antes que decoración.** Padding generoso > backgrounds elaborados.
4. **Mono para datos y labels.** Display solo para títulos. Body para todo lo demás.
5. **Hairlines, no bordes gruesos.** `1px solid var(--hairline)` siempre.
6. **El isotipo se recolorea con `currentColor`** (CSS mask). Ya configurado en `.iso`.

---

## Versionado

- **v1.0** (jun 2026) — Sistema papel base con Inter Tight, isotipo CSS mask, 4 vectores animados, kit de componentes.

Cuando actualices: dejá la versión vieja en `assets/lr-brand.v1.css` y publicá la nueva como `lr-brand.css`. Cada cliente puede congelar su versión.
