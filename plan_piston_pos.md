# PLAN ARQUITECTÓNICO — PISTON POS UNIVERSAL (AI Edition)

## 1. ESTRUCTURA DE CARPETAS

Siguiendo la arquitectura actual de la tienda (subcarpeta con `index.html`):

```
piston-store/
├── pos/
│   ├── index.html          ← Página del producto
│   ├── assets/             ← Imágenes propias del POS (opcional)
│   └── └── pos-hero.png    ← Mockup/screenshot del producto
├── index.html              ← Store principal (se modificará)
└── energia/, importaciones/, impresion-3d/  ← Verticales existentes
```

**URL final:** `pistonquarks.store/pos/`

**Integración en Store:** Se agregará una nueva `zone-card` en el grid de `index.html` con el acento Esmeralda (`#10b981`) que enlace a `/pos/`.

---

## 2. SEMÁNTICA HTML — ESTRUCTURA DE LA PÁGINA

### 2.1 Hero Section (Cobertura completa, impacto inmediato)

```
┌──────────────────────────────────────────────────┐
│  nav (logo + "POS" badge verde)                   │
├──────────────────────────────────────────────────┤
│  ┌─────────────────┐  ┌────────────────────────┐ │
│  │  TAG: "Terminal  │  │  Mockup/Demo visual    │ │
│  │  Transaccional   │  │  (captura de interfaz  │ │
│  │  Cognitiva"      │  │   POS con burbuja de   │ │
│  │  H1: "Pistón POS │  │   voz tipo asistente)  │ │
│  │  Universal"      │  │                        │ │
│  │  H1 accent:      │  │  Badge flotante:       │ │
│  │  "Habla. Vende.  │  │  "⚡ IA Multi-Modelo"  │ │
│  │  Factura."       │  │                        │ │
│  │  Stats: 3 columnas│  └────────────────────────┘ │
│  │  (0.3s / 98% /    │                            │
│  │   $0 OPEX)        │                            │
│  └──────────────────┘  └────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

**Elementos clave:**
- `.hero-tag` con texto "🧠 Terminal Transaccional Cognitiva"
- `.hero-h1` con dos líneas: "Pistón POS Universal" + `<span class="line-accent">Habla. Vende. Factura.</span>`
- `.hero-stats`: 3 stats (0.3s respuesta · 98% precisión · $0 OPEX en IA)
- `.hero-visual`: mockup con badge flotante "⚡ Cerebro Multi-Proveedor"

### 2.2 Bento Grid — 4 Diferenciadores Clave

En lugar de cards tradicionales, usaremos un **Bento Grid** (tipo Apple/Stripe) con 4 celdas de tamaños variables para los diferenciadores:

```
┌──────────────────────┬──────────────────────────┐
│  🎤 (1) FACTURACIÓN  │  🧠 (2) CEREBRO          │
│  POR VOZ              │  MULTI-PROVEEDOR         │
│  "Vendí 2 kilos de   │                          │
│   pecanas por Yape"   │  Gemini Nativo +         │
│  → La IA deduce stock,│  OpenRouter. Sin vendor  │
│    dinero y base de   │  lock-in. El modelo más  │
│    datos.             │  inteligente gana.       │
│                       │                          │
│  [badge: Lenguaje     │  [badge: Multi-Modelo]   │
│   Natural]            │                          │
├──────────────────────┴──────────────────────────┤
│  📊 (3) INGESTA MASIVA       🔐 (4) SEGURIDAD   │
│  DE EXCEL                    Y TRAZABILIDAD      │
│  Arrastra tu inventario      PIN de 6 dígitos +  │
│  completo. 10,000 filas      historial auditable │
│  en segundos. Sin Mapping.   por usuario. Cada   │
│  Sin Dolor.                  transacción firmada.│
│                            │                     │
│  [badge: Ingesta Rápida]   │ [badge: Zero-Trust] │
└────────────────────────────┴─────────────────────┘
```

**HTML semántico:**
- `<section id="diferenciadores">` con un contenedor `.bento-grid`
- Cada celda: `<article class="bento-cell">` con `data-feature="voice|brain|excel|security"`
- Celdas 1 y 2 en row superior (1: `col-span-2`, 2: `col-span-1` o similar)
- Celdas 3 y 4 en row inferior (split 50/50)

### 2.3 Sección Técnica — Especificaciones

```
┌──────────────────────────────────────────────────┐
│  Section Tag: "Ficha Técnica"                     │
│  H2: "Arquitectura del Sistema"                  │
│                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ Modelo   │ │ STT/TTS  │ │ Base de  │         │
│  │ Gemini   │ │ Local     │ │ Datos    │         │
│  │ 2.5 Flash│ │ Whisper   │ │ SQLite   │         │
│  │          │ │ + Edge    │ │ cifrada  │         │
│  │ $0/cons  │ │ Offline   │ │ AES-256  │         │
│  └──────────┘ └──────────┘ └──────────┘         │
│                                                   │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐         │
│  │ API REST │ │ Exporta  │ │ Multi-   │         │
│  │ GraphQL  │ │ PDF/XLS/ │ │ usuario  │         │
│  │          │ │ SUNAT XML│ │ con PIN  │         │
│  └──────────┘ └──────────┘ └──────────┘         │
└──────────────────────────────────────────────────┘
```

### 2.4 CTA Final

```
┌──────────────────────────────────────────────────┐
│  CTA Box con glow verde esmeralda                │
│  "¿Listo para facturar con la voz?"              │
│  [Solicitar Demo →] [Ver Ficha Técnica]          │
└──────────────────────────────────────────────────┘
```

---

## 3. SISTEMA CSS — ADAPTACIÓN DE PALETA

### 3.1 Nuevas variables CSS (locales en `/pos/index.html`)

```css
:root {
  /* Mantener variables base del store */
  --bg-deep:       #08080b;
  --bg-card:       #0f0f14;
  --bg-card-2:     #141419;
  
  /* Nuevo: paleta Esmeralda para POS */
  --accent-emerald:    #10b981;
  --accent-emerald-dim: rgba(16,185,129,0.1);
  --accent-emerald-glow: rgba(16,185,129,0.35);
  --accent-slate:      #94a3b8;
  --accent-slate-dim:  rgba(148,163,184,0.1);
  
  /* Mantener accent-cyan para elementos UI secundarios */
  --accent-cyan:   #00e5ff;
  --accent-cyan-dim: rgba(0,229,255,0.12);
}
```

### 3.2 Reglas de adaptación

| Elemento actual | Adaptación para POS |
|----------------|---------------------|
| `.btn-primary` | `background: linear-gradient(135deg, #10b981, #059669)` en vez de cyan |
| `.nav-cta` | Mismo gradiente esmeralda |
| `.hero-tag` | Color `var(--accent-emerald)` + fondo dim |
| `.section-tag` | Mismo: `var(--accent-emerald)` |
| `.line-accent` | `var(--accent-emerald)` en hero H1 |
| `.stat-num` | `var(--accent-emerald)` |
| `.nav-badge` | `var(--accent-emerald-dim)` + borde esmeralda, texto "POS" |
| `.btn-secondary:hover` | `border-color: var(--accent-emerald); color: var(--accent-emerald)` |
| Glow radial hero | `rgba(16,185,129,0.07)` |
| Bento cards hover | `box-shadow: 0 20px 60px rgba(16,185,129,0.08)` |
| Bento cards border-top | `3px solid var(--accent-emerald)` |
| Modal submit-btn | Gradiente esmeralda |
| Modal close:hover | `var(--accent-emerald-dim)` + `var(--accent-emerald)` |
| Footer logo | Mismo: 36px desde `/assets/logo.png` |
| Toast | `border: 1px solid rgba(16,185,129,0.3)`, color esmeralda |

### 3.3 Nuevas clases Bento Grid

```css
.bento-grid {
  display: grid;
  grid-template-columns: 1.5fr 1fr;
  gap: 20px;
}
.bento-cell {
  background: var(--bg-card);
  border: 1px solid var(--border-fine);
  border-radius: var(--radius-lg);
  padding: 36px 32px;
  backdrop-filter: blur(24px);
  transition: transform 0.3s, border-color 0.3s;
}
.bento-cell:hover {
  transform: translateY(-4px);
  border-color: var(--accent-emerald);
  box-shadow: 0 20px 60px rgba(16,185,129,0.08);
}
.bento-cell.feature-voice { border-top: 3px solid var(--accent-emerald); }
.bento-cell.feature-brain { border-top: 3px solid var(--accent-slate); }
.bento-cell.feature-excel,
.bento-cell.feature-security { border-top: 3px solid var(--accent-emerald); }

/* Celda expansiva (ocupa toda la fila en mobile) */
@media (max-width: 768px) {
  .bento-grid { grid-template-columns: 1fr; }
}
```

---

## 4. MODIFICACIONES A `index.html` (Store Principal)

### 4.1 Nueva Zone Card

Se insertará una séptima card (o reemplazar una existente) en `.zones-grid`:

```
Zona — PISTON POS UNIVERSAL (AI Edition)
Label: "🧠 POS Inteligente"
Color acento: Esmeralda (#10b981) — usar clase .zone-d (nueva)
Productos:
  - 🎤 Facturación por Voz (precio: "Demo gratuita")
  - 🧠 Cerebro Multi-Proveedor (precio: "Desde $0/consulta")
CTA: "Solicitar Demo →" (enlace a /pos/)
```

### 4.2 Nueva clase CSS `.zone-d`

```css
.zone-d { border-top: 3px solid var(--accent-emerald); }
.zone-d:hover { border-color: var(--accent-emerald); box-shadow: 0 20px 60px rgba(16,185,129,0.08); }
.zone-d .zone-label { color: var(--accent-emerald); }
.zone-d .zone-product-price { color: var(--accent-emerald); }
.zone-d .zone-cta { background: var(--accent-emerald); color: #08080b; }
.zone-d .zone-cta:hover { background: #34d399; box-shadow: 0 6px 20px rgba(16,185,129,0.3); }
```

---

## 5. PLAN DE EJECUCIÓN

| Paso | Archivo | Acción |
|------|---------|--------|
| 1 | `pos/index.html` | Crear archivo completo con toda la estructura anterior |
| 2 | `index.html` | Agregar variable `--accent-emerald` al root |
| 3 | `index.html` | Agregar clase `.zone-d` al CSS |
| 4 | `index.html` | Insertar nueva zone-card para POS después de las verticales |
| 5 | `netlify.toml` | Agregar redirect `/pos` → `/pos/` (301) |
| 6 | Terminal | `git add -A && git commit -m "feat: PISTON POS UNIVERSAL page"` |
| 7 | Terminal | `netlify deploy --prod` |

---

## 6. CONSIDERACIONES DE DISEÑO (para el Agente Estratega)

- **Voice burbuja animada:** Sugiero incluir un círculo pulsante con ondas de sonido animadas (CSS `@keyframes`) en el hero visual para representar la entrada por voz.
- **Bento cell hover:** Cada celda podría tener un micro-icono animado (SVG inline) que reaccione al hover.
- **Mockup POS:** Si no hay imagen real, un recuadro con gradiente esmeralda + texto "Interfaz Cognitiva" + `pulse-dot` verde sirve como placeholder.
- **Paleta oscura premium:** El negro puro `#050505` pedido se respeta en el fondo; las cards mantienen `#0f0f14` para diferenciación de capas.

---

*Documento generado el 2026-06-18 | Pendiente de aprobación del Agente Estratega*
