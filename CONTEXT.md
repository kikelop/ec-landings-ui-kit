# CONTEXT · Landings de Suscripciones · El Confidencial

> **Este archivo es el punto único de entrada** para que un LLM (idealmente Claude Code con MCP de Figma) genere landings `/suscribete` y `/regala` fieles al sistema de diseño. Lee este archivo entero antes de empezar.

**Última actualización:** 8 de mayo de 2026
**Estado del sistema:** v0.21 · 9 component sets activos
**Audiencia primaria:** Claude Code con MCP de Figma. Audiencia secundaria: cualquier LLM con acceso al UI Kit web.

---

## 1. Objetivo y audiencia

Generar landings de Suscripciones (`/suscribete` y `/regala`) **respetando estrictamente el sistema de diseño**. No inventes componentes, tokens, fonts ni colores que no estén documentados aquí.

**El LLM no decide el formato de salida.** El dev/usuario te dirá qué quiere (HTML, JSX, instrucciones para Figma plugin, spec Markdown). Tu trabajo es producir contenido que respete:
- Los componentes existentes y sus variants Figma
- Los tokens de tipografía, color, spacing y radius
- La estructura de bloques de cada variante de landing
- Las reglas responsive (3 breakpoints obligatorios)

Si el brief pide algo que el sistema no soporta — un componente nuevo, un color fuera de Marshall 3, un tamaño tipográfico intermedio — **avisa al usuario y propón alternativa con lo existente**, no improvises.

---

## 2. Recursos disponibles

| Recurso | Ubicación |
|---|---|
| Figma file principal | `vxsBIea26DQWgdLHM5EDpC` (SDD-Suscripciones-Landings) — página `🧩 Components` |
| UI Kit live (preview render) | https://landings-ui-kit-app.vercel.app |
| Spec viva (decisiones D1–D48) | `el-confidencial/sdd/Landings · ESTADO.md` |
| UI Kit reference Markdown | `el-confidencial/sdd/Landings · UI KIT.md` |
| Tokens Marshall 3 (Brandfor Light) | Figma file `MBaHuH8034s6Pg7BgvaJPc` |
| Fonts Confi (woff2) | `el-confidencial/sdd/fonts/` (12 archivos) |
| HTML UI kit deployable | `el-confidencial/sdd/landings-ui-kit-app/` (Vite + React + agentation dev-only) |

---

## 3. Cómo invocarte

El usuario te llamará con un **brief libre en lenguaje natural**, opcionalmente acompañado de un schema YAML/JSON con campos fijos.

### 3.1 Brief libre (ejemplo)

```
"Hazme una landing /suscribete con oferta especial 50% descuento sobre el plan anual.
Hero: 'Black Friday en El Confidencial'. CTA 'Quiero esta oferta'."
```

### 3.2 Schema opcional (campos que el usuario puede fijar)

```yaml
tipo: suscribete | regala
variante: principal | oferta-1-precio | oferta-2-precios | cobrand
breakpoint: desktop | tablet | mobile | all   # default: all
precios:
  - label: "Cuota anual"
    valor: "25€"
    cadencia: "/ mes"
    destacada: true
    sale_text: "Ahorras un 40%"
copy:
  hero_titulo: "Suscríbete al mejor precio"
  hero_subtitulo: "Elige tu plan y accede de manera ilimitada"
  cta_principal: "Quiero esta oferta"
cobrand:
  partner: WSJ | FT | NYT | null
ilustracion_hero: null   # ruta a imagen o null
incluir:
  manifesto: true
  photo_strip: false
  google_signup: true
  como_funciona: false   # solo /regala
```

### 3.3 Defaults si el usuario no fija campos

| Campo no fijado | Default |
|---|---|
| `breakpoint` | `all` (genera desktop + tablet + mobile) |
| `copy.*` | Placeholder del sistema con `[TODO COPY: ...]` |
| `cobrand.partner` | null (no incluir cobrand) |
| `incluir.manifesto` | `true` para Suscríbete principal · `false` para ofertas especiales |
| `incluir.photo_strip` | `true` para Suscríbete principal · `false` resto |
| `incluir.google_signup` | `true` solo para Suscríbete principal |
| `incluir.como_funciona` | `true` solo para /regala |

---

## 4. Componentes disponibles

Página Figma: `🧩 Components` del file `vxsBIea26DQWgdLHM5EDpC`.

### 4.1 Tabla maestra

| Componente | Figma ID | Properties | Cuándo usar |
|---|---|---|---|
| **PlanCard** | `34:1490` | `variant` (destacada / estandar) · `slot` (texto / logo) | Cualquier landing con tarjetas de plan |
| **PlanCardCompact** | `48:1885` | `tamaño` (grande / pequeña) | Variante compacta del PlanCard. Usar en /regala (3 períodos), Black Friday (3 ofertas paralelas), oferta especial multi-precio, o cuando se necesite densidad mayor que PlanCard estándar |
| **PlanCardRadio** | `140:1317` (set) · 4 variants (desktop/mobile × marcada/desmarcada) | `estado` (marcada / desmarcada) · `breakpoint` (desktop / mobile) | Card seleccionable en grupo (radio button). Para landing oferta especial multi-opción con CTA único "Continuar". Solo una marcada por grupo |
| **IconCircle** | `164:2112` | `Icon` (INSTANCE_SWAP → cualquiera del set `54:1763`) | Círculo 52×52 con icono swappable dentro. Usado dentro de BenefitItem; reutilizable en cualquier patrón "icono destacado en círculo" |
| **BenefitItem** | `164:2116` | `Label` (TEXT) · slot interno IconCircle swappable | Row de beneficio: IconCircle + label. Para BeneficiosList nuevo estilo (icon circle grande vs CheckItem que usa checkmark inline) |
| **SectionHeader** | `41:1841` | `tamaño` (hero / seccion) · `subtitulo` (con / sin) | Hero + headings de sección |
| **Button** | `54:1541` | `variant` (primary / featured) · `icon` (true / false) | Todos los CTAs y "Otras opciones" |
| **CheckItem** | `56:1824` | — | BeneficiosList, listas en PlanCardCompact |
| **Icon** | `54:1763` | `name` (checkmark-circle / briefcase / school / gift / chevron-down / play-circle) | Iconos del sistema |
| **AuthorCard** | `75:1599` | — | Firma editorial en ManifestoBlock |
| **FAQItem** | `81:1771` | `state` (closed / open) | Cada pregunta del FAQ |
| **FAQBlock** | `77:1742` | `breakpoint` (desktop / tablet / mobile) | Bloque FAQ completo multi-breakpoint |
| **MuroInline** | `447:2971` (set) · 4 variants (Desktop/Tablet × Google No/Si) | `Property 1` (Desktop / Tablet) · `Google` (No / Si) | **Widget embed dentro de artículos** para usuarios no-suscritos. NO es landing. Hereda visualmente de PlanCard pero con Serif title + tipografía 18 + color #828282 |
| **ColPrecio** | `447:2910` (master) | `Dispositivo` (Desktop y tablet) | Slot de precio reutilizable dentro del MuroInline. Title 18 + price 78/40 + meta "Después X€/mes" + Button featured 48h |
| **ComoFunciona** | `54:2252` (mobile) · `54:2258` (tablet) · `54:2264` (desktop) | — | /regala — sección 3 pasos numerados |

### 4.2 Detalle por componente

#### PlanCard (`34:1490`)

- **Variants reales en uso (3 de 4 combinaciones)**:
  - `destacada · texto` → plan recomendado, h4 + price/xl 98 + Button.featured "Quiero suscribirme"
  - `estandar · texto` → plan estándar, h5 + price/lg 78 + Button.primary "Quiero esta oferta"
  - `estandar · logo` → cobrand (slot=logo muestra wordmark partner)
- **Placeholder texts**:
  - title: "Cuota anual" / "Cuota mensual"
  - price: 25 (destacada) / 1 (estandar)
  - cadence: "/ mes"
  - sale text: "Ahorras un 40%" (destacada) / "Sin permanencia" (estandar)
  - CTA label: "Quiero suscribirme" (featured) / "Quiero esta oferta" (primary)
- **Solo una destacada por landing**.
- La combinación `destacada + slot=logo` no se usa.

##### Slot `texto` vs `logo` — contrato

| Slot | Qué muestra | Estructura |
|---|---|---|
| `texto` | Título del plan + precio grande | `title` (h4 destacada / h5 estandar) ↑ `price/xl` o `price/lg` ↓ `price/cadence` |
| `logo` | Cobrand: "El Confidencial" arriba + wordmark partner debajo | header fijo "El Confidencial" (parrafo-bold) → wordmark partner (frame con `fill type=IMAGE` o text plain, ancho ~140px max) → resto del card idéntico al slot=texto debajo |

**Para cambiar el wordmark del partner**:
- Si existe asset oficial → `swapComponent` del nested wordmark al variant correspondiente, o reemplaza el `fill IMAGE` por el SVG/PNG del partner.
- Si no existe → texto plano "Financial Times" / "The New York Times" en Confi Sans Bold 15 / `Text/Primary`. Marca como `[TEMPORAL: sustituir por wordmark oficial]`.
- "El Confidencial" arriba **es fijo** — no es parte del slot, no se sustituye por el partner.

##### SaleText — color, fórmula, semántica

- **Color**: `Text/Secondary` `#737373` por defecto. **El veto al rojo / color de alarma en SaleText es absoluto** — si una campaña requiere color de oferta, ese color iría en un componente nuevo (sticker / badge), nunca recolorearía el SaleText.
- **Tipografía**: `parrafo-bold` (Confi Sans Bold 15).
- **Fórmulas canónicas** (en orden de preferencia):
  1. `Ahorras un X%` (destacada con descuento %)
  2. `X% de descuento` (destacada con descuento %, alternativa)
  3. `Sin permanencia` (estandar, sin descuento)
  4. `Oferta navidad` / `Oferta verano` / etc. (estacional, sin %)
- **No usar**: `-X%`, `XX,XX€/mes antes XX,XX€`, "Solo hoy", "Última oportunidad" (urgencia agresiva no es estilo EC).

#### PlanCardCompact (`48:1885`)

- **2 variants**:
  - `grande` → Button.featured, padding 32 vertical, gap 24
  - `pequeña` → Button.primary, padding 24 vertical, gap 20
- **Placeholders**: title "Cuota anual", price "14,99€", subtitle "Acceso ilimitado…", CTA "Quiero suscribirme" / "Quiero esta oferta"
- Layout left-aligned (a diferencia del PlanCard, centrado).
- La pill MÁS POPULAR fue eliminada del componente (D24/D32). Si la pides en una landing, override manual o aviso.
- **No tiene slot SaleText nativo**. Si necesitas un texto promocional ("Oferta navidad", "30% descuento"), añádelo en el `subtitle` (Confi Sans Regular 15 / `Text/Secondary`) o pídele al diseñador que añada un slot SaleText al master. No improvises un text node fuera del componente.

#### PlanCardRadio (`140:1317` set · 4 variants)

Card seleccionable en grupo. Pensada para landing **oferta especial multi-opción** donde el usuario elige entre 2+ planes con un único CTA "Continuar" debajo. Component Set con dos properties: `estado` + `breakpoint`.

**Variants** (4 combinaciones):

| ID | estado | breakpoint | Size |
|---|---|---|---|
| `140:1315` | marcada | desktop | 523×134 |
| `140:1316` | desmarcada | desktop | 523×134 |
| `142:1401` | marcada | mobile | 343×130 |
| `142:1402` | desmarcada | mobile | 343×134 |

**Solo una marcada por grupo** (radio button semantics).

##### Tokens de color (todos los fills y strokes vinculados a variables Marshall 3)

| Slot | Variable Marshall 3 | Hex resuelto |
|---|---|---|
| Border marcada (desktop 4px / mobile 3px) | `Core/Steel/200` | `#bfc7ce` |
| Border desmarcada desktop (1px) | `Core/Steel/200` | `#bfc7ce` |
| Border desmarcada mobile (1px) | `Core/Steel/150` | `#d2d8dd` (más claro) |
| Title + meta-bold + price | `Semantic/Text/Primary` | `#121212` |
| Price-strike (tachado) | `Semantic/Text/Tertiary` | `#a3a3a3` (resuelve a Neutral/300) |
| Meta-regular | `Semantic/Text/Secondary` | `#737373` |
| Radio dot desmarcada (border 2px) | `Semantic/Border/Default` | `#bfc7ce` (resuelve a Steel/200) |
| Radio dot marcada (border 2px + dot inner) | `Semantic/Text/Primary` | `#121212` |
| Badge marcada (bg) | `Core/Steel/200` | `#bfc7ce` |
| Badge marcada (texto) | `Core/Blue/900` | `#0f2124` |
| Badge desmarcada (texto) | `Semantic/Text/Primary` | `#121212` |

##### Layout desktop (breakpoint=desktop)

- **Layout horizontal**: radio dot · body · badge absolute en esquina inferior-derecha
- **Padding**: 24px. En estado `marcada` se compensa a 21px para que el contenido no se mueva al cambiar de border 1→4px
- **Border marcada**: 4px `Core/Steel/200` · radius 8 completo
- **Border desmarcada**: 1px `Core/Steel/200` · radius 8 completo
- **Badge**: padding 14×20, radius asimétrico (top-left 8 + bottom-right 8)
- **Tipografía**:
  - title: Confi Sans Bold 22 / `Semantic/Text/Primary`
  - price: Confi Sans Bold 28 / `Semantic/Text/Primary`
  - price-strike: Confi Sans Medium 24 line-through / `Semantic/Text/Tertiary`
  - meta-bold: Confi Sans Bold 13 / `Semantic/Text/Primary`
  - meta-regular: Confi Sans Regular 14 / line-height 19.6 / `Semantic/Text/Secondary`
  - badge: Confi Sans Bold 13

##### Layout mobile (breakpoint=mobile)

- **Layout vertical**: badge ARRIBA pegada al card · debajo el card con radio + body. Cambio estructural respecto a desktop.
- **Padding del card**: 16px (no 24)
- **Border marcada**: 3px `Core/Steel/200` (no 4px) · radius `tr-8 bl-8 br-8` (tl-0 porque pega al badge arriba)
- **Border desmarcada**: 1px `Core/Steel/150` (más claro que el 200 del desktop) · radius 8 completo
- **Badge**: padding `pt-6 pb-4 px-15` · radius `tl-8 tr-8` (esquinas superiores)
- **Tipografía** (mobile reduce 1 paso):
  - title: Confi Sans Bold **18** (no 22)
  - price: Confi Sans Bold **24** (no 28)
  - price-strike: Confi Sans Medium **24** line-through
  - meta-bold: Confi Sans Bold 13 (igual)
  - meta-regular: Confi Sans Regular **13** (no 14)
- **Title text**: la versión mobile omite "Suscríbete" — placeholders del master son `"6 meses"` / `"1 año"` (no `"Suscríbete 6 meses"` como en desktop)

##### Spacing

- **Padding card**: `spacing24` desktop / `spacing16` mobile
- **Gap radio↔body**: `spacing12` desktop / `spacing8` mobile
- **Gap interno del body** (rows): `spacing8` · `spacing16` entre top-section y meta-regular
- **Gap entre cards en stack vertical**: `spacing16` (recomendado, no fijado por el componente)

##### General

- **Radius del card**: 8px (`radius/lg`), no 2/3 como el resto.
- **Border thickness**: 1px (desmarcada) / 3-4px (marcada). Es **excepción del sistema** (§5.8 dice `0.7px` único). Documentada aquí como parte del componente.
- **Tokens tipográficos**: 18, 22, 24, 28, 13, 14 — fuera de la escala oficial §5.1, scoped al componente. Deuda en §15.11.
- **Cuando NO usar**: para landings donde solo hay un plan (usa PlanCard destacada §6.2). Para 3+ planes en columna densa (usa PlanCardCompact). PlanCardRadio es específica de **selección entre opciones** con CTA único.

#### SectionHeader (`41:1841`)

- **4 variants**:
  - `tamaño=hero, subtitulo=con` → h3 32 + parrafo 15 (text/secondary)
  - `tamaño=hero, subtitulo=sin` → h3 32
  - `tamaño=seccion, subtitulo=con` → h4 24 + parrafo 15
  - `tamaño=seccion, subtitulo=sin` → h4 24
- Alineación center por defecto.
- Gap interno fijo: 8 (`spacing8`).

#### Button (`54:1541`)

- **2 variants × 2 estados de icono**:
  - `variant=primary` (outlined) — bg Neutral/0 + border 0.7px Text/Primary
  - `variant=featured` (filled) — bg Steel/200 + sin border
  - Boolean `icon` (true/false) controla la visibilidad del slot icon a la izquierda
- **Tipografía del label unificada**: Confi Sans Medium 15 / `Text/Primary` para ambos variants. Solo cambia el bg/border, no el peso ni tamaño del texto.
- **Botón principal** = `featured` · **botón secundario** = `primary` (no al revés).
- Padding 14×24, radius 2.
- Para activar icono custom: setProperty `icon=true` y `swapComponent` del nested icon a la variante correcta del Icon set.

#### CheckItem (`56:1824`)

- Icon checkmark-circle filled 24×24 + label parrafo-bold 15 (Sans Bold).
- Gap entre icon y label: 8.
- Color icon y label: Marshall 3 / Semantic/Text/Primary.

#### IconCircle (`164:2112`)

Círculo 52×52 con icono dentro. Componente atómico para patrones de "icono destacado".

- **Background**: 52×52 frame con `cornerRadius: 26` (círculo perfecto) + fill `Core/Neutral/50` (`#efefef`)
- **Padding interno**: 14px en los 4 lados (deja 24×24 visible para el icon)
- **Icon nested**: instance del Icon set `54:1763`, swappable vía property `Icon` (INSTANCE_SWAP). Default `checkmark-circle`.
- **Property**: `Icon` (INSTANCE_SWAP) — se puede swappear a cualquiera de las 6 variants del Icon set sin detach.

#### BenefitItem (`164:2116`)

Row horizontal de beneficio: IconCircle + label.

- **Layout**: HORIZONTAL auto-layout, items center, gap `Spacing 12px`
- **Slot izquierda**: instance de IconCircle (con su property `Icon` swappable propagada)
- **Slot derecha**: label TEXT (Confi Sans Bold 15 / `Semantic/Text/Primary`)
- **Property**: `Label` (TEXT) — texto editable como property de la instance, default "Acceso ilimitado a todo el contenido".
- **Cuándo usar vs CheckItem**: BenefitItem para BeneficiosList nuevo estilo (icon en círculo grande, más visual, espacio entre items mayor). CheckItem para listas inline más compactas con checkmark sencillo. Decidir según contexto de landing.

#### Icon (`54:1763`)

- 6 variants: `checkmark-circle` · `briefcase` · `school` · `gift` · `chevron-down` · `play-circle`.
- Todos en variante **filled** (Ionicons sin sufijo `-outline`).
- Tamaño base 24×24.
- Color por defecto: Marshall 3 / Semantic/Text/Primary.
- Si necesitas un icono que no está en la lista: NO lo inventes. Avisa al diseñador para añadirlo al set.

#### AuthorCard (`75:1599`)

- Avatar circular 100×100 + nombre + rol.
- Avatar tiene border 0.7px Text/Primary.
- Gap externo 15, gap interno (nombre/rol) 10.
- Alineación center.
- Placeholder: "Nacho Cardero" / "Director de El Confidencial".

#### FAQItem (`81:1771`)

- 2 variants:
  - `state=closed` → pregunta + chevron-down (a la derecha)
  - `state=open` → pregunta + chevron-up (rotado 180°) + respuesta + dividers
- Pregunta: Confi Sans Bold 15.
- Respuesta: parrafo (Sans Regular 15, color text/secondary).

#### FAQBlock (`77:1742`)

- 3 variants por breakpoint: `desktop` (2 cols, heading izq + accordion der) · `tablet` (2 cols estrecho) · `mobile` (1 col apilada).
- Placeholders: 4–5 preguntas por defecto.
- Internamente ya consume FAQItem instances.

#### ComoFunciona (`54:2252` / `54:2258` / `54:2264`)

- 3 masters separados (uno por breakpoint), no es un set con property `breakpoint` formal.
- Cada uno tiene 3 instances de `como-funciona/paso` (`54:2237`).
- Cada paso: círculo numerado (Text/Primary, número blanco) + texto Confi Sans Regular 15.
- Líneas conectoras entre círculos en desktop/tablet, ocultas en mobile.
- Background: Marshall 3 / Core/Neutral/100 (#efefef · "blanco mate").
- Padding: 64 vertical, 32 horizontal en desktop.

#### MuroInline (`447:2971` set) · ColPrecio (`447:2910`)

> **⚠️ Widget embed, NO landing.** Se inserta **dentro de artículos** como paywall para usuarios no-suscritos (anónimos o con suscripción expirada). Hereda diseño de las cards de precios pero con cambios deliberados de tipografía y color para sintonía editorial. Página Figma: `🧱 Muros`.

##### Variants del set MuroInline (`447:2971`)

| ID | Property 1 | Google | Size |
|---|---|---|---|
| `447:2972` | Desktop | No | 640×509 |
| `447:2987` | Variant6 (= Desktop) | Si | 640×637 |
| `447:3013` | Tablet | No | 389×833 |
| `447:3027` | Variant5 (= Tablet) | Si | 389×1029 |

`Google=Si` añade un slot extra "Suscríbete con Google" debajo del CTA principal. Aumenta la altura del muro (~128 desktop / ~196 tablet).

##### Estructura (variant Desktop · Google=No)

- **Wrapper**: bg `Semantic/Background/Primary` (#fff) · `pt-24 pb-21` · flex column items-center · width 640
- **Header** (`px-60`, items center, gap 16):
  - Title: `"Artículo para suscriptores"` · Confi Serif Bold 24 · `Semantic/Text/Primary`
  - Subtitle: `"Elige el plan que mejor se adapta a ti..."` · Confi Sans Regular 18 · color `#828282` (deuda — ver §15.12)
  - Login line: `"¿Ya eres suscriptor? "` Sans Regular 15 · `Inicia sesión` Sans Regular 15 / `Semantic/Link/Default`
- **2 columnas ColPrecio** lado a lado con vertical divider 1px Steel/200 entre ellas (gap 12, pb-36):
  - Col-Precio izq: `Cuota/Oferta mensual` · 0,99€/mes · `Después 9€/mes`
  - Col-Precio der: `Oferta anual` · 59€ · `1er año` · `Después 89€/mes`
- **Footer line**: `"¿Tienes dudas? "` Sans Regular 15 · `Contacta con nosotros` Link/Default

##### Estructura de ColPrecio (`447:2910` master, 308×216)

- Title `Sans Bold 18` / Text/Primary · width 248
- Precio frame (h=90, w=248):
  - Número: Confi **Serif Bold 78** (= `price/lg`) / Text/Primary
  - €: Confi **Serif Bold 40** (token nuevo, no en escala — ver §15.12) / Text/Primary
  - Cadence: `"1er mes"` / `"1er año"` Serif Regular 18 / Text/Secondary
- Meta: `"Después X€/mes"` · Sans Regular 18 / Text/Secondary
- Button: bg `Core/Steel/200` · padding 14×24 · radius 2 · h=48 · label Sans Medium 18 / Text/Primary (label canónico: `"Suscríbete"` o `"Quiero suscribirme"`)

##### Tablet (variant `447:3013` · 389×833)

- Mismo contenido pero **2 columnas apiladas verticalmente** (stack 1×2) con divider horizontal entre cols
- Width 389 · ColPrecio ocupa full-width

##### Diferencias clave vs cards de precios (la razón del componente)

| | PlanCard / ColPrecio (Muro) | Diferencia |
|---|---|---|
| Title | h4 24 Sans Bold (PlanCard) | **Serif Bold 24** en muro — sintonía editorial |
| Subtitle/meta color | `Text/Secondary` #737373 | `#828282` (deuda visual ~14 delta) |
| Body/CTA size | 15 estándar | **18** en muro — legible inline en artículo |
| € del precio | `price/unit-lg` 42 (estandar) o `price/unit-xl` 53 (featured) | **40 Serif Bold** intermedio — token nuevo |
| Spacing lateral header | spacing24 estándar | **60** (padding-x del header) — fuera de escala |

##### Cuándo usar

- ✅ Embed inline en artículos para paywall de usuarios no-suscritos
- ✅ Cards con 1-2 precios sin badge ni promociones agresivas (no usa SaleText)
- ❌ NO para landings completas (usa PlanCard / PlanCardCompact / PlanCardRadio)
- ❌ NO para más de 2 opciones (las 2 cols están hardcoded en la estructura)

---

## 5. Tokens

### 5.1 Tipografía — escala oficial (frame `1:9868`)

| Token | Family | Size / Line | Tracking | Color por defecto |
|---|---|---|---|---|
| `h1` | Confi Serif Bold | 48 / 52 | -2 | `#121212` |
| `h2` | Confi Serif Bold | 40 / 52 | -2 | `#121212` |
| `h3` | Confi Serif Bold | 32 / normal | 0 | `#121212` |
| `h4` | Confi Sans Bold | 24 / normal | 0 | `#121212` |
| `h5` | Confi Sans Bold *o Regular* | 20 / normal | 0 | `#121212` |
| `parrafo` | Confi Sans Regular | 15 / normal | 0 | `#737373` |
| `parrafo-bold` | Confi Sans Bold | 15 / normal | 0 | `#121212` |

> **Nota sobre h5**: el master del PlanCard.estandar usa Sans Regular 20 (no Bold). En el resto de contextos, `h5` es Sans Bold 20. Documentado como excepción en D9/D16.

### 5.2 Tipografía — escala paralela de precios (D19)

| Token | Family | Size / Line | Uso |
|---|---|---|---|
| `price/xl` | Confi Serif Bold | 98 / 68 | PlanCard featured número |
| `price/lg` | Confi Serif Bold | 78 / 48 | PlanCard estandar número |
| `price/unit-xl` | Confi Serif Bold | 53 / 41 | € en PlanCard featured |
| `price/unit-lg` | Confi Serif Bold | 42 / 41 | € en PlanCard estandar |
| `price/cadence` | Confi Serif Regular | 18 / 14 | "/ mes" |

> El símbolo `€` y la cadencia `/mes` van **alineados**: `€` arriba, `/mes` al baseline del número. Para esto, el wrapper del `€ + /mes` tiene altura igual al número y `justify-content: space-between`.

### 5.3 Colores — prioritarios (★ en uso en Landings)

| Token | Hex | Uso |
|---|---|---|
| `Marshall 3 / Semantic/Text/Primary` | `#121212` | h1–h5, parrafo-bold, label de Button, números de precio |
| `Marshall 3 / Semantic/Text/Secondary` | `#737373` | parrafo (cuerpo por defecto), meta, /mes |
| `Marshall 3 / Core/Neutral/0` | `#ffffff` | canvas, fondo PlanCard, fondo Button.primary |
| `Marshall 3 / Core/Neutral/50` | `#efefef` | "blanco mate" — fondo alternativo (Cómo funciona, wrappers de cards) |
| `Marshall 3 / Core/Steel/200` | `#bfc7ce` | borders sutiles, dividers, fondo Button.featured |

### 5.4 Colores — paleta completa Marshall 3 (Brandfor Light)

Disponible si surge un caso, pero **no usar sin justificación**.

- **Blue**: 100 `#65A6D2` · 400 `#576466` · 450 `#399ADB` · 500 `#2380BE` · 700 `#1D4044` · 750 `#1C282A` · 800 `#152E32` · 900 `#0F2124` · 950 `#0A1618`
- **Bronze**: 400 `#DBA281` · 700 `#CC7A4B` (Ámbar) · 800 `#A16946` (Bronce) · 900 `#805134` (Bronce oscuro)
- **Steel**: 150 `#D2D8DD` · 200 `#BFC7CE` · 400 `#99A2AB` · 600 `#687476` · 900 `#484F54`
- **Neutral**: 0 `#FFFFFF` · 25 `#F9F9F9` · 50 `#EFEFEF` · 100 `#E2E2E2` · 200 `#D4D4D4` · 300 `#A3A3A3` · 400 `#737373` · 600 `#404040` · 750 `#292929` · 900 `#121212`
- **Red**: 600 `#FFA7A7` · 700 `#FF2D16` · 800 `#B62828`
- **Green**: 600 `#4CC9A7` · 700 `#06A77D`
- **Semantic/Link/Default**: `#2380BE` (azul de enlace en cuerpo editorial)

### 5.5 Spacing — escala numérica directa

`spacing8` (8px) · `spacing12` (12) · `spacing16` (16) · `spacing20` (20) · `spacing24` (24) · `spacing32` (32) · `spacing40` (40) · `spacing48` (48) · `spacing64` (64)

Reglas comunes:
- Padding lateral viewport mobile: `spacing16`
- Padding lateral viewport desktop: `spacing24`
- Gap interno PlanCard: `spacing20` (estandar) / `spacing24` (destacada)
- Gap entre PlanCards: `spacing32`
- Gap entre bloques de landing: `spacing64`

### 5.6 Radius

| Token | Valor | Uso |
|---|---|---|
| `radius/sm` | 2px | Default — Button, Cards, FAQ items, inputs |
| `radius/md` | 4px | Casos puntuales más redondeados |
| `radius/lg` | 8px | Cards de "Otras opciones", contenedores destacados |
| `radius/full` | 999px | Pills, círculos, avatares |

> El border-radius del PlanCard es **3px** (excepción menor heredada del frame original — D3 superseded por D22).

### 5.7 Iconografía

- **Sistema**: Ionicons en variante **filled** (sin sufijo `-outline`).
- **Tamaños**: `icon/sm` 20px · `icon/md` 24px (default).
- **Color por defecto**: Marshall 3 / Semantic/Text/Primary.
- **Set actual** (`54:1763`): checkmark-circle, briefcase, school, gift, chevron-down, play-circle.
- Si necesitas otro icono: NO lo inventes. Avisa al diseñador.

### 5.8 Líneas / borders

- **Grosor único**: `0.7px` (D23 — antes había `0.5px` y `1px` mezclados, unificado).
- Color subtle: Marshall 3 / Core/Steel/200 (`#bfc7ce`)
- Color strong: Marshall 3 / Semantic/Text/Primary (`#121212`)

---

## 6. Variantes /suscribete (4)

### 6.1 Suscríbete principal · 3 planes (default · frame `1:3510`)

**Cuándo se usa**: la landing de pricing por defecto cuando el usuario no especifica oferta concreta.

**Bloques en orden** (desktop):
1. Header (logo centrado)
2. Hero · `SectionHeader hero+con` ("Suscríbete al mejor precio" + sub)
3. PlanCards row (3): `estandar+texto` (mensual) · `destacada+texto` (anual con SaleText) · `estandar+logo` (cobrand WSJ)
4. GoogleSignup button (`Button.primary` con icon=logo-google)
5. SectionHeader seccion+con "Beneficios de la suscripción"
6. BeneficiosList — 5 CheckItems horizontales con dividers verticales
7. SectionHeader seccion+sin "Otras opciones"
8. OtrasOpciones — 3 `Button.primary icon=true` (briefcase, school, gift)
9. SectionHeader seccion+con "Historias que deben ser contadas"
10. (opcional) Bloque vídeo / ilustración editorial
11. AuthorCard
12. SectionHeader seccion+sin "Una historia escrita a muchas manos"
13. ManifestoBlock (texto largo + "Leer más")
14. PhotoStrip (3 imágenes editoriales)
15. FAQBlock (`breakpoint=desktop` / tablet / mobile)
16. Footer "¿Necesitas ayuda?"

**Variants Figma a usar**:
- 3 instances de `PlanCard 34:1490` con properties (estandar+texto, destacada+texto, estandar+logo)
- 1 instance de `Button 54:1541` con icon=true para Google
- 3 instances de `Button 54:1541` con icon=true + swapComponent del icon nested a briefcase/school/gift
- 5 instances de `CheckItem 56:1824`
- 1 instance de `AuthorCard 75:1599`
- 1 instance de `FAQBlock 77:1742` con variant correcta

**Brief mínimo que activa esta variante**:
```
"Hazme la landing /suscribete completa"
"Crea la landing principal de suscripciones"
```

### 6.2 Oferta especial · 1 precio destacado

**Cuándo se usa**: campañas mono-oferta (Black Friday, oferta semanal, etc.) — máxima conversión, sin distracciones.

**Bloques en orden**:
1. Header
2. Hero · `SectionHeader hero+con` con copy de la oferta
3. PlanCard única, `destacada+texto`, centrada
4. SectionHeader seccion+con "Beneficios de la suscripción"
5. BeneficiosList (5 CheckItems)
6. FAQBlock
7. Footer

**No incluir**: GoogleSignup, OtrasOpciones, Manifesto, PhotoStrip.

**Brief mínimo**:
```
"Landing /suscribete oferta especial 50% descuento anual"
"Black Friday oferta única 14,99€/mes"
```

### 6.3 Oferta especial · 2 precios

**Cuándo se usa**: comparativa simple anual vs mensual con uno destacado.

**Bloques en orden**:
1. Header
2. Hero
3. PlanCards row (2): `estandar+texto` (mensual) + `destacada+texto` (anual con SaleText "Ahorras X%")
4. BeneficiosList
5. FAQBlock
6. Footer

**No incluir**: cobrand card, GoogleSignup, OtrasOpciones.

**Brief mínimo**:
```
"Landing /suscribete con plan mensual y anual con descuento 40%"
"Comparativa precios anual vs mensual"
```

### 6.4 Cobrand específico (WSJ, FT, NYT…)

**Cuándo se usa**: campaña dedicada a un partner editorial.

**Bloques en orden**:
1. Header
2. Hero — copy gira alrededor del partner ("Acceso a EC + WSJ desde 39€/mes")
3. PlanCard `estandar+logo` como protagonista (centrada o como única)
4. BeneficiosList con beneficios del partner incluidos (idealmente 1-2 específicos del partner)
5. FAQBlock — incluir mínimo 1-2 preguntas específicas del cobrand
6. Footer (con atribución legal si aplica — ver §15.10)

**Cuidado con cobrand**: el sistema actual solo tiene **wordmark de Wall Street Journal**. Para FT, NYT u otros → ver tabla y protocolo en §11.2.

#### Cobrand + descuento %

Caso válido: el `slot=logo` admite SaleText igual que el `slot=texto` (§4.2 contrato). Si la campaña combina cobrand + descuento:
- SaleText canónico: `"Ahorras un X%"` en `parrafo-bold` / `Text/Secondary` (no rojo).
- El precio mostrado es el precio final (lo que paga el usuario). **Nunca mostrar tarifa habitual tachada** — el sistema actual no lo soporta (§11.1 + §4.2 prohíben "antes/ahora").
- Si la regulación de la campaña obliga a mostrar precio de referencia (ej. directiva UE 2019/2161), levanta como bloqueante con legal antes de cerrar — el sistema no lo cubre todavía.

**Brief mínimo**:
```
"Landing /suscribete cobrand FT 39€/mes"
"Promo conjunta El Confidencial + NYT"
"Cobrand WSJ con 30% de descuento"
```

### 6.5 Oferta especial multi-opción (radio + CTA único)

**Cuándo se usa**: campaña donde el usuario elige entre 2-3 planes (ej. mensual vs semestral vs anual) con descuento agresivo, y un único CTA "Continuar" que confirma la opción seleccionada. Patrón "paywall stackeado" típico de oferta especial / promoción cerrada.

**Diferencia con §6.3 (2 precios)**: en §6.3 cada PlanCard tiene su propio CTA ("Quiero esta oferta"). Aquí las cards son seleccionables y el CTA es único y compartido — fuerza decisión consciente, mayor conversión en ofertas multi-opción.

**Bloques en orden**:
1. Header
2. Hero · `SectionHeader hero+con` con copy de la oferta (h2 puede ser Confi Serif Bold + segunda línea italic — ver landing `1:5296` ejemplo)
3. Stack vertical de `PlanCardRadio` (2-3 cards) — una marcada por defecto (la recomendada), el resto desmarcadas
4. Button "Continuar" — **full-width negro filled** (variante de Button no documentada todavía — ver §15.11)
5. BeneficiosList opcional
6. FAQBlock
7. Footer

**Variants Figma**:
- 2-3 instances de `PlanCardRadio` (`132:7096` / `132:7111`) en column stack
- Solo una con `estado=marcada` (la recomendada — típicamente la de mayor descuento o mayor compromiso)
- Button "Continuar" como Button.featured pero con override de bg Text/Primary + color Neutral/0 → **registrar como deuda de Button variant** (§15.11)

**Brief mínimo**:
```
"Landing /suscribete oferta especial con 2 planes a elegir"
"Paywall semestral vs anual con descuento — el usuario elige"
```

### 6.6 Campañas con presión comercial (Black Friday, Navidad, ofertas agresivas)

**Cuándo aplica**: BF, Cyber Monday, Día de la Madre/Padre, San Valentín, Navidad, oferta agresiva genérica. El brief tipo "haz lo que creas mejor para campaña X" cae aquí.

**Variante a usar por defecto**: §6.2 Oferta especial · 1 precio destacado (mono-oferta concentra conversión). Para Navidad regalo → §7.2.

**Lo que el sistema RECHAZA por defecto** (no añadir sin abrir D nueva):

| Pedido típico | Decisión | Regla |
|---|---|---|
| Countdown timer "termina en 23h" | ❌ No existe componente | §9.1 |
| Precio tachado "antes 25€ ahora 15€" | ❌ Prohibido | §4.2 + §11.1 |
| Sticker rojo neón sobre card | ⚠️ Patrón con barandilla — ver §11.7 |
| Urgencia "Solo hoy", "Última oportunidad" | ❌ Prohibido en SaleText | §4.2 |
| Banner sticky con contador | ❌ No existe + Header no es sticky | §15.4 |
| `-40%`, `40% OFF`, `40% dto.` en SaleText | ❌ Fórmula prohibida | §4.2 |
| Cadencia `/ año` para mostrar precio total | ❌ Solo `/ mes` | §11.1 |

**Lo que SÍ se puede hacer dentro del sistema**:
- Copy del Hero adaptado al contexto: `"Black Friday en El Confidencial"` / `"Regala periodismo esta Navidad"`.
- Ventana temporal en subtítulo del Hero como copy editorial: `"Solo durante esta semana"`. Tono editorial, no urgencia agresiva.
- SaleText canónico `Ahorras un X%` o `X% de descuento`.
- Sticker con barandilla (§11.7) si la campaña lo justifica y se registra como D nueva.

**Aviso legal sobre precio de referencia (UE 2019/2161)**:
- En España, una campaña con descuento puede requerir mostrar el precio anterior (precio mínimo de los últimos 30 días).
- El sistema actual no soporta mostrarlo. Si la campaña lo necesita, **levanta como bloqueante con legal antes de cerrar** y propón:
  1. Mostrarlo en la FAQ ("¿Cuál es el precio sin descuento?")
  2. Letra pequeña debajo del PlanCard (parrafo 15 / `Text/Secondary`)
  3. Pedir al diseñador que añada un slot `priceRef` al PlanCard como D nueva

---

## 7. Variantes /regala (4)

### 7.1 3 períodos (3/6/12 meses)

**Cuándo se usa**: la landing de regalo principal, ofreciendo 3 períodos.

**Bloques en orden**:
1. Header
2. Hero · `SectionHeader hero+con` ("Regala una suscripción" + sub)
3. PlanCardCompact row (3): `pequeña` (3 meses 15€) · `pequeña` (6 meses 29€) · `grande` (12 meses 59€)
4. ComoFunciona (3 pasos numerados: Compra → Email → Canjeo) — **OBLIGATORIA**
5. SectionHeader seccion+con "Beneficios de la suscripción"
6. BeneficiosList
7. FAQBlock
8. Footer

**Decisión histórica**: la pill MÁS POPULAR fue eliminada del componente PlanCardCompact (D24/D32). El plan "12 meses" se destaca **sólo por ser variant=grande** (Button.featured). Si el brief pide explícitamente la pill MÁS POPULAR, avisa que no está en el sistema y propón:
- Override manual desde la UI de Figma (añadir pill como elemento inline)
- O proponer recrear el componente con la pill (decisión de diseño, no del LLM)

**Brief mínimo**:
```
"Landing /regala completa con 3 períodos"
"Regala 3, 6 o 12 meses"
```

### 7.2 Estacional / Navidad

**Cuándo se usa**: campaña Navidad, San Valentín, Día del Padre, etc.

**Bloques**: igual que 7.1 pero con copy hero adaptado a la temporada.

**Posibles añadidos**:
- Ilustración hero editorial (out of scope componentes — usar imagen externa)
- SaleText "Oferta navidad" en alguna PlanCardCompact

**Brief mínimo**:
```
"Landing /regala temporada navidad"
"Regalo Día del Padre con descuento"
```

### 7.3 1 plan único de regalo

**Cuándo se usa**: campaña simplificada (solo anual, por ejemplo).

**Bloques**:
1. Header
2. Hero
3. PlanCardCompact `grande` única, centrada
4. ComoFunciona (opcional — no obligatoria como en 7.1)
5. BeneficiosList
6. FAQBlock
7. Footer

**Brief mínimo**:
```
"Landing /regala plan anual único"
"Regalo de 12 meses solo"
```

### 7.4 Regalo + canjeo (formulario activación)

**Cuándo se usa**: usuario que ya tiene un código de regalo y quiere canjearlo.

**ATENCIÓN**: el componente formulario **no existe en el sistema**. Si el brief lo pide:
- **Aviso obligatorio** al usuario
- Propuestas:
  1. Usar texto + input nativo HTML siguiendo la spec mínima de §15.9
  2. Pedir al diseñador que cree un componente FormField antes de continuar
  3. Detach una instance y construir el formulario inline

**Bloques** (versión sin componente formulario, fallback):
1. Header (§15.4)
2. Hero "¿Tienes un código de regalo?"
3. Form fields inline — ver §15.9 spec mínima provisional
4. Button.featured "Canjear"
5. FAQBlock con preguntas sobre canjeo
6. Footer (§15.6)

**Brief mínimo**:
```
"Landing /regala con formulario de canjeo"
"Página de activación de código regalo"
```

---

## 8. Reglas responsive — 3 breakpoints obligatorios

Cada landing debe entregarse en las 3 versiones: **desktop 1440** · **tablet 768** · **mobile 375**.

### 8.1 Reglas por bloque

| Bloque | Desktop 1440 | Tablet 768 | Mobile 375 |
|---|---|---|---|
| Hero | Centrado, max-width ~700 | Centrado, max-width 600 | Padding 16 lateral, max-width 343 |
| PlanCards (3 en fila) | 295/318/295 | 224/244/224 | 1 col stack vertical, ancho = viewport − padding lateral |
| PlanCard única (oferta 1 precio) | **Mantener 318** centrada (no ensanchar) | 244 centrada | full-width respetando padding 16 |
| PlanCards (2 en fila — oferta 2p) | 318/318 centradas, gap 32 | 244/244 centradas | 1 col stack vertical |
| PlanCardCompact (row de 3) | 3 en fila (308/308/308) | 3 en fila estrechas o 2+1 stack | 1 col stack vertical, **orden = orden desktop** (3m → 6m → 12m, no invertir) |
| BeneficiosList | 5 items horizontales con dividers verticales 0.7px | 5 items horizontales | 5 items vertical stack (sin dividers) |
| OtrasOpciones | 3 cards horizontales | 3 cards horizontales más estrechas | 3 cards vertical stack |
| FAQBlock | 2 cols (heading izq · accordion der) | 2 cols estrecho | 1 col apilada |
| ComoFunciona | 3 pasos horizontales con líneas conectoras | 3 pasos horizontales | 3 pasos vertical stack (sin líneas) |
| ManifestoBlock | Centrado, max-width ~760 | max-width 672 | Padding 16 lateral, full-width |
| PhotoStrip | 3 imágenes en fila | 3 imágenes | 1 imagen + scroll horizontal o 1 stack |

### 8.2 Layout shifts típicos

- **Mobile** prioriza vertical stack — todo en una columna apilada
- **Tablet** mantiene horizontalidad pero con anchos reducidos (224 vs 295 en PlanCards)
- **Desktop** es la versión "canónica" con todo el espacio disponible

---

## 9. Reglas inviolables

**No hagas estas cosas. Si el brief lo pide, avisa y propón alternativa.**

1. **No inventes componentes nuevos.** Si el caso pide algo que no existe en §4, propón usar lo existente o pedir al diseñador que cree el componente primero.
2. **No uses tipografías fuera de la escala oficial.** Solo h1–h5, parrafo, parrafo-bold, price/xl, price/lg, price/unit-xl, price/unit-lg, price/cadence. Tamaños intermedios (16, 17, 18, 22, 26, 36) no son válidos — mapéalos al más cercano.
3. **Roboto está prohibido** (D11). Solo Confi Serif y Confi Sans.
4. **No uses colores fuera de Marshall 3** (§5.3 + §5.4). Excepción única: brand assets externos (logo Google #4285F4/#EA4335/#FBBC05/#34A853, WSJ wordmark negro estándar). Cualquier otro brand partner requiere asset oficial.
5. **No mezcles Confi Sans con Roboto, Inter, system fonts u otras**. La única alternativa es Confi Serif/Sans.
6. **No edites placeholders del Figma master directamente desde el plugin** si requiere `loadFontAsync` con Confi (falla — ver §15). Soluciones documentadas en §12.

---

## 10. Copy y placeholders del sistema

Si el usuario no proporciona copy, **rellena con placeholders del sistema y marca cada uno con `[TODO COPY: descripción]`**.

### 10.1 Placeholders por bloque

| Bloque | Placeholder | TODO sugerido |
|---|---|---|
| Hero h3 | "Suscríbete al mejor precio" | `[TODO COPY: título oferta hero]` |
| Hero parrafo | "Elige tu plan y accede de manera ilimitada y sin permanencia" | `[TODO COPY: subtítulo / claim]` |
| PlanCard title (estandar) | "Cuota mensual" | `[TODO COPY: nombre plan estandar]` |
| PlanCard title (destacada) | "Cuota anual" | `[TODO COPY: nombre plan destacado]` |
| PlanCard price (destacada) | "25€" | `[TODO COPY: precio destacado]` |
| PlanCard price (estandar) | "1€" o "39€" | `[TODO COPY: precio estandar]` |
| PlanCard SaleText (destacada) | "Ahorras un 40%" | `[TODO COPY: texto descuento o vacío]` |
| PlanCard SaleText (estandar) | "Sin permanencia" | `[TODO COPY: meta condición]` |
| Button.featured CTA | "Quiero suscribirme" | `[TODO COPY: CTA principal]` |
| Button.primary CTA | "Quiero esta oferta" | `[TODO COPY: CTA secundario]` |

> **Nota sobre el CTA**: la asociación label↔variant es orientativa, no rígida. En contextos mono-oferta (§6.2, §6.6), `"Quiero esta oferta"` puede usarse sobre `Button.featured` aunque el placeholder canónico sea `"Quiero suscribirme"`. El copy del CTA **depende del contexto de campaña**, no del variant del Button. Decide y registra la elección.
| PlanCardCompact title | "Cuota anual" | `[TODO COPY: período de regalo (ej. "12 meses")]` |
| BeneficiosList items (5) | "Acceso ilimitado", "Newsletters exclusivas", "Eventos presenciales", "Opinión y análisis", "Comentar noticias" | `[TODO COPY: lista 5 beneficios]` |
| OtrasOpciones labels | "Suscripciones para empresas", "Oferta para estudiantes", "Regala una suscripción" | `[TODO COPY: label por opción]` |
| Manifesto título | "Una historia escrita a muchas manos" | `[TODO COPY: título manifesto]` |
| AuthorCard nombre | "Nacho Cardero" | `[TODO COPY: autor]` |
| AuthorCard rol | "Director de El Confidencial" | `[TODO COPY: rol del autor]` |
| FAQ pregunta default | "¿Qué es 'Suscríbete con Google'?" | `[TODO COPY: pregunta]` |
| FAQ respuesta default | "Puedes cancelar tu suscripción directamente con Google…" | `[TODO COPY: respuesta]` |
| ComoFunciona pasos | "Compra la suscripción y personalízala con un mensaje" / "Enviaremos un e-mail al receptor con el código" / "El receptor solo tendrá que canjearlo" | `[TODO COPY: 3 pasos del flujo]` |

### 10.2 Reglas generales para copy

- Idioma: **solo ES**. No multi-idioma actualmente.
- Tono: editorial, claro, sobrio. Evitar exclamaciones múltiples.
- Sin emojis en copy de UI (sí en titles de pages internas, no aplica aquí).

---

## 11. Casos de borde

### 11.1 Precios

- **Sin descuento**: omite SaleText "Ahorras X%". Mantén "Sin permanencia" como meta o vacío.
- **Decimales**: formato ES con coma — `14,99€` (no `14.99€`). El símbolo € va pegado al número (`14,99€` no `14,99 €`).
- **Cadencia**: solo `/ mes`. No `/ año`, `/ mes facturado anualmente` ni similares — el sistema asume facturación mensual visual.
- **Currencies**: solo €. No hay variantes USD/GBP/CHF.

### 11.2 Cobrands

#### Tabla viva de partners

| Partner | Wordmark en sistema | Estado | Notas |
|---|---|---|---|
| WSJ (Wall Street Journal) | ✅ Sí | Producción | Wordmark `THE WALL STREET JOURNAL` Sans Bold, negro estándar |
| FT (Financial Times) | ❌ No | Pendiente | Serif salmón propio (Financier) — copyright propio, requiere asset oficial |
| NYT (New York Times) | ❌ No | Pendiente | Cheltenham serif — requiere asset oficial |
| Le Monde | ❌ No | Pendiente | — |
| Reuters / Bloomberg / otros | ❌ No | Pendiente | — |

#### Si el partner no existe — protocolo

1. **No descargues el wordmark del partner por tu cuenta** (copyright + posible riesgo legal).
2. **Avisa al usuario** con dos rutas:
   - **Ruta A (recomendada)**: pedir al diseñador que importe el SVG/asset oficial del partner al file Figma `vxsBIea26DQWgdLHM5EDpC` y lo añada como nueva opción del slot=logo en el PlanCard `34:1490`.
   - **Ruta B (fallback temporal)**: nombre del partner en **texto plano** dentro del slot=logo, en Confi Sans Bold 15 / `Text/Primary` `#121212`. Etiquetado en el output como `[TEMPORAL: sustituir por wordmark oficial]`.
3. **Avanza el resto de bloques** (hero, beneficios, FAQ, footer, breakpoints) — solo el PlanCard cobrand queda bloqueado hasta resolver.

### 11.3 Ilustraciones / imágenes

- Ilustraciones hero (Navidad, manifestos visuales, etc.) **no son componentes del sistema** — son assets externos. Documenta el placeholder de imagen pero no inventes el contenido visual.
- Foto del director (AuthorCard) y PhotoStrip son imágenes con `fill type=IMAGE` en Figma. El LLM debe dejar el placeholder y avisar al usuario que reemplace con la imagen real.

### 11.4 Naming de campañas

- El nombre de la campaña va en el copy del Hero, no afecta a estructura ni componentes.
- Ejemplo: "Black Friday en El Confidencial" → solo cambia el texto del SectionHeader hero.

### 11.5 A/B variants

- Si el usuario pide A/B variants, **genera dos landings completas** (no una con tabs). Cada variante es un archivo / frame Figma independiente.

### 11.6 Idioma

- Solo ES. No hay versions multi-idioma actualmente.

### 11.7 Color de oferta — no hay token semántico (todavía)

Si el brief pide "rojo intenso de oferta", "color llamativo de descuento", etc.:

1. **No uses `#FF0000` ni colores fuera de Marshall 3** (§9.4).
2. **Mapea al token Marshall 3 más cercano**:
   - Rojo intenso → `Red/700` `#FF2D16`
   - Naranja/cálido oferta → `Bronze/700` `#CC7A4B` (Ámbar)
   - Verde éxito/ahorro → `Green/700` `#06A77D`
3. **Por defecto, no recolorees el SaleText** — sigue siendo `Text/Secondary` siempre (§4.2 veto absoluto). Si la campaña requiere acento de color, va en un sticker/badge **fuera** del SaleText.

#### Patrón sticker/badge con barandilla

Si la campaña justifica un sticker (BF, oferta agresiva, lanzamiento), no improvises libre — aplica este patrón seguro:

| Atributo | Valor |
|---|---|
| Posición | Top-right de la card a la que pertenece, con offset `-8 / -8` (sobresale ligeramente) |
| Forma | Pill `radius/full` 999px |
| Padding | 6px vertical · 12px horizontal |
| Color de fondo | `Red/700` `#FF2D16` (BF / urgencia) · `Bronze/700` `#CC7A4B` (cálido) · `Green/700` `#06A77D` (ahorro) — elegir según semántica |
| Color del texto | `Core/Neutral/0` `#FFFFFF` |
| Tipografía | Confi Sans Bold 13 — **es la única excepción a §9.2** dentro del sticker. Si te incomoda, sube a 15. |
| Label | Máximo 12 caracteres. Mayúsculas. Sin emojis. Ej: `"BLACK FRIDAY"`, `"OFERTA"`, `"-40%"` |
| Z-index | Por encima del card |

**Después de usarlo**: registra como decisión D nueva en `Landings · ESTADO.md` para que quede trazable y se promueva a componente formal cuando se repita.

### 11.8 Equivalencias hex → token Marshall 3 (rechazo educado)

Si el usuario pasa un hex que no está en el sistema, propón el token más cercano:

| Hex pedido | Token Marshall 3 propuesto |
|---|---|
| `#000000`, `#111`, `#1a1a1a` | `Semantic/Text/Primary` `#121212` |
| `#666`, `#777`, `#888` | `Semantic/Text/Secondary` `#737373` |
| `#FFFFFF` | `Core/Neutral/0` `#FFFFFF` |
| `#F0F0F0`, `#EEE`, `#F5F5F5` | `Core/Neutral/50` `#EFEFEF` |
| `#CCC`, `#BBB`, `#C0C7CE` | `Core/Steel/200` `#BFC7CE` |
| `#FF0000`, `#E53935`, `#F00` | `Red/700` `#FF2D16` |
| `#FFC107`, `#FFA500`, `#FF9800` | `Bronze/700` `#CC7A4B` |
| `#00C853`, `#4CAF50`, `#2ECC71` | `Green/700` `#06A77D` |
| `#1976D2`, `#2196F3`, `#1E88E5` | `Semantic/Link/Default` `#2380BE` |

---

## 12. Workflow Claude Code con MCP de Figma

Pasos detallados para generar una landing nueva desde Figma con instances reales.

### 12.1 Setup

```js
// 1. Confirmar página Components
const componentsPage = figma.root.children.find(p => p.name === '🧩 Components');
await figma.setCurrentPageAsync(componentsPage);

// 2. Obtener masters por ID
const planCardSet = figma.getNodeById('34:1490');
const buttonSet = figma.getNodeById('54:1541');
const sectionHeaderSet = figma.getNodeById('41:1841');
// ... etc
```

### 12.2 Crear instances con properties

```js
// PlanCard variant=destacada, slot=texto
const destacada = planCardSet.children.find(v => v.name === 'variant=destacada, slot=texto');
const inst = destacada.createInstance();

// Para activar property booleana en Button (icon=true)
const buttonInst = buttonPrimaryVariant.createInstance();
buttonInst.setProperties({ 'icon#58:0': true });  // el property ID puede variar — leer de master.componentPropertyDefinitions

// Para swap del icon nested
const innerIcon = buttonInst.findOne(n => n.type === 'INSTANCE' && n.name === 'icon');
const briefcaseMain = figma.getNodeById('1:489');  // briefcase main
innerIcon.swapComponent(briefcaseMain);
```

### 12.3 Limitación crítica: text overrides con Confi

**Confi está linked al doc, `loadFontAsync` falla en el sandbox del plugin.** Cualquier escritura de `.characters`, `setProperties` con TEXT, `fontSize`, etc. tira:
```
"Cannot write to node with unloaded font 'Confi Sans Bold'."
```

**Soluciones**:

1. **Aceptar placeholders del master**. Las instances heredan el texto del master ("Cuota anual", "Quiero suscribirme", etc.). Si coinciden con lo que el brief pide, listo.
2. **Detach + replace text**. Detach la instance (pierde binding) y reemplaza el text node con un clone de otro text que tenga el contenido correcto + Confi cargada (clone preserva la font del original).
   - Pre-clone los text sources ANTES de eliminar el frame original (sino se borran).
3. **Override manual desde la UI**. Crea instances limpias y deja que el usuario haga overrides desde el panel de propiedades de Figma.
4. **Instalar Confi local en macOS**. Los `.woff2` están en `el-confidencial/sdd/fonts/`. Doble-click + Font Book → Instalar. Tras esto, el plugin sí podrá cargar la font.

### 12.4 Verificación

```js
// Screenshot del frame final
await frame.screenshot();

// O get_screenshot externo
get_screenshot({ fileKey: 'vxsBIea26DQWgdLHM5EDpC', nodeId: frame.id });
```

### 12.5 Naming de los frames generados

- Frame raíz: `Landing/Suscribete - {Variante} - {Breakpoint}` (ej. `Landing/Suscribete - Oferta Especial 1 Precio - Mobile`)
- Sub-frames internos: nombrados según los blocks de §6/§7
- Instances: name = `{ComponentName} ({contexto})` (ej. `PlanCard (anual destacada)`, `Button (CTA principal)`)

---

## 13. Workflow LLM sin MCP de Figma

Si trabajas como ChatGPT, Claude.ai genérico, o Claude Code sin Figma plugin:

1. **Lee este CONTEXT.md entero** (sección 1–11 son las críticas).
2. **Visita el UI Kit live** en https://landings-ui-kit-app.vercel.app para ver render real de los componentes.
3. **Genera HTML / JSX / Markdown** según pida el usuario, referenciando:
   - Componentes documentados en §4
   - Tokens de §5 como CSS vars (`--m3-text-primary: #121212`, etc.)
   - Bloques en orden según §6/§7
4. **Usa Confi como font-family** con fallback Source Serif / Inter / Georgia. Los `.woff2` se sirven desde `/fonts/` en el UI kit live.
5. **Respeta las reglas inviolables** de §9 sin excepción.

---

## 14. Ejemplos concretos

### 14.1 Ejemplo 1 · /suscribete principal (brief mínimo)

**Brief del usuario**:
```
"Hazme la landing /suscribete principal completa con cobrand WSJ"
```

**Output del LLM** (estructura del plan, no código todavía):
```
Variante detectada: §6.1 Suscríbete principal · 3 planes
Breakpoints: 1440 / 768 / 375 (todos)

Bloques en orden:
1. Header (logo EC centrado)
2. SectionHeader hero+con
   - title: "Suscríbete al mejor precio"  [TODO COPY: confirmar]
   - subtitle: "Elige tu plan y accede de manera ilimitada y sin permanencia"  [TODO COPY: confirmar]
3. PlanCards row:
   - PlanCard variant=estandar slot=texto: title "Cuota mensual" / price "1€" / SaleText "Sin permanencia" / CTA "Quiero esta oferta"
   - PlanCard variant=destacada slot=texto: title "Cuota anual" / price "25€" / SaleText "Ahorras un 40%" / CTA "Quiero suscribirme"
   - PlanCard variant=estandar slot=logo (cobrand): logo "El Confidencial / THE WALL STREET JOURNAL" / price "39€" / SaleText "Sin permanencia" / CTA "Quiero esta oferta"
4. Button variant=primary icon=true (Google logo asset externo): "Suscríbete con Google"
5. SectionHeader seccion+con: "Beneficios de la suscripción" / "Suscríbete y accede a todo el contenido en web y app"
6. BeneficiosList (5 CheckItems): Acceso ilimitado / Newsletters exclusivas / Eventos presenciales / Opinión y análisis / Comentar noticias
7. SectionHeader seccion+sin: "Otras opciones"
8. OtrasOpciones (3 Buttons icon=true): briefcase "Suscripciones para empresas" / school "Oferta para estudiantes" / gift "Regala una suscripción"
9. SectionHeader seccion+con: "Historias que deben ser contadas" / "Creemos en un periodismo que no se conforma…"
10. AuthorCard: "Nacho Cardero" / "Director de El Confidencial"
11. SectionHeader seccion+sin: "Una historia escrita a muchas manos"
12. ManifestoBlock: texto largo + "Leer más"  [TODO COPY]
13. PhotoStrip: 3 imágenes editoriales  [TODO ASSET]
14. FAQBlock breakpoint=desktop (con 4-5 preguntas placeholder)
15. Footer: "¿Necesitas ayuda? Escríbenos a ayuda@elconfidencial.com…"

Figma IDs a usar:
- PlanCard 34:1490 (3 instances)
- Button 54:1541 (4 instances + 1 con Google logo)
- SectionHeader 41:1841 (4 instances)
- CheckItem 56:1824 (5 instances)
- AuthorCard 75:1599 (1 instance)
- FAQBlock 77:1742 (1 instance per breakpoint)

Aplicar reglas responsive §8 para tablet y mobile.
```

### 14.2 Ejemplo 2 · /regala estacional (brief libre)

**Brief**:
```
"Crea landing /regala campaña navidad con descuento 30% en plan anual"
```

**Output del LLM**:
```
Variante detectada: §7.2 Estacional/Navidad
Breakpoints: 1440 / 768 / 375 (todos)

Bloques en orden:
1. Header
2. SectionHeader hero+con:
   - title: "Regala periodismo esta Navidad"  [TODO COPY: confirmar]
   - subtitle: "Suscripción de 12 meses con 30% de descuento"  [TODO COPY]
3. (Opcional) Ilustración hero navideña  [TODO ASSET]
4. PlanCardCompact row (3 períodos):
   - PlanCardCompact tamaño=pequeña: "3 meses" / price "15€"
   - PlanCardCompact tamaño=pequeña: "6 meses" / price "29€"
   - PlanCardCompact tamaño=grande (destacada): "12 meses" / price "59€" / SaleText destacable "30% descuento navidad"
5. ComoFunciona (3 pasos numerados): Compra → Email → Canjeo  (OBLIGATORIO en /regala)
6. SectionHeader seccion+con: "Beneficios de la suscripción"
7. BeneficiosList (5 CheckItems)
8. FAQBlock con preguntas sobre regalo
9. Footer

Figma IDs:
- PlanCardCompact 48:1885 (3 instances)
- ComoFunciona 54:2264 / 54:2258 / 54:2252 (uno por breakpoint)
- SectionHeader 41:1841
- CheckItem 56:1824 (5)
- FAQBlock 77:1742

Avisos:
- Pill "MÁS POPULAR" no está en el componente — si el brief la pide, override manual
- Ilustración navideña requiere asset externo
```

---

## 15. Limitaciones conocidas

### 15.1 Confi linked al doc · plugin sandbox

El file Figma tiene Confi Serif y Confi Sans **linked al documento**, no instaladas localmente. Eso significa:
- Los frames existentes renderizan correctamente
- Pero `figma.loadFontAsync({family: 'Confi Sans', style: 'Bold'})` **falla** en el plugin sandbox
- Cualquier escritura de `.characters`, `fontSize`, `textAlignHorizontal` → error

**Workaround**: instalar Confi en macOS (Font Book) o aceptar las soluciones alternativas de §12.3.

### 15.2 Pill "MÁS POPULAR" eliminada

En versiones tempranas el PlanCardCompact tenía un variant con pill "MÁS POPULAR" (D24). Se eliminó (D32). Si el brief la pide, override manual o proponer recrear.

### 15.3 No hay variant `oauth` del Button

El "Suscríbete con Google" actual es un `Button.primary` con icon=logo-google + clases adicionales. **No hay un variant oauth formal**. Deuda registrada.

### 15.4 No hay componente Header oficial

Logo + divider están **inline** en cada landing (sin componentizar). Pendiente.

**Spec mínima provisional** (mientras no se componentiza):
- Logo `EL CONFIDENCIAL` centrado, Confi Serif Bold ~20px / `Text/Primary`
- Padding vertical: `spacing24` (24px arriba/abajo)
- Divider 0.7px `Steel/200` `#bfc7ce` debajo del header (full-width viewport, sin margen lateral)
- No sticky en desktop; en mobile tampoco (decisión actual)
- Sin enlace de "Iniciar sesión" inline — si se necesita, va al final como link en el Footer

### 15.5 ComoFunciona tiene 3 masters separados

A diferencia del FAQBlock (un set con property `breakpoint`), ComoFunciona tiene 3 masters independientes (`54:2252` mobile, `54:2258` tablet, `54:2264` desktop). Para usarlo, instancia el correcto según el breakpoint.

### 15.6 Algunos blocks no tienen componente

- ManifestoBlock (foto autor + título + texto largo + "Leer más"): existe AuthorCard pero el resto del bloque vive inline.
- PhotoStrip (3 imágenes editoriales): inline.
- Footer "¿Necesitas ayuda?": inline.

Si el brief lo requiere, replicar la estructura inline siguiendo los tokens. No componentizar a menos que el usuario lo pida explícitamente.

**Spec mínima Footer "¿Necesitas ayuda?"** (mientras no se componentiza):
- Background: `Core/Neutral/50` `#efefef` (blanco mate)
- Padding vertical: `spacing48` (48px) — lateral según viewport (`spacing24` desktop / `spacing16` mobile)
- Texto centrado, Confi Sans Regular 15 / `Text/Secondary`
- Email "ayuda@elconfidencial.com" como `<a>` con color `Semantic/Link/Default` `#2380BE`, sin underline por defecto, underline al hover
- Estructura literal: `¿Necesitas ayuda? Escríbenos a ayuda@elconfidencial.com o llámanos al 91 308 76 25 (lunes a viernes de 9 a 18h)`
- Idéntico en /suscribete y /regala (no hay variantes por landing).

### 15.7 No hay token semántico de oferta

El sistema actual no tiene un token tipo `Marshall 3 / Semantic/Sale/Default` para destacar precio rebajado, urgencia, descuento. Solo hay neutros + steel + text en uso (§5.3).

Si una campaña pide color de oferta:
- Por defecto, **no añadir color** — usar tipografía bold + SaleText canónico (§4.2 PlanCard).
- Si insiste, mapear desde paleta cruda (§5.4) según §11.7.
- Cualquier introducción de color de acento es deuda nueva del sistema — registrar como decisión D nueva en `Landings · ESTADO.md` para que quede trazable.

### 15.8 Tabla de pesos Confi disponibles

Los `.woff2` en `el-confidencial/sdd/fonts/` (12 archivos):

| Family | Weight | Style | Uso |
|---|---|---|---|
| Confi Serif | Regular (400) | normal | Cuerpo editorial, cadencia precio |
| Confi Serif | Regular (400) | italic | Citas, énfasis |
| Confi Serif | Bold (700) | normal | h1, h2, h3, números de precio |
| Confi Serif | Bold (700) | italic | (raro — uso editorial específico) |
| Confi Sans | Regular (400) | normal | parrafo, label Button.primary |
| Confi Sans | Regular (400) | italic | (raro) |
| Confi Sans | Medium (500) | normal | label Button.featured |
| Confi Sans | Medium (500) | italic | (raro) |
| Confi Sans | Bold (700) | normal | h4, h5, parrafo-bold, CheckItem label |
| Confi Sans | Bold (700) | italic | (raro) |
| Confi Sans | Black (800) | normal | (excepcional — no se usa en landings) |
| Confi Sans | Black (800) | italic | (excepcional) |

**No usar Light, Thin, ExtraBold u otros pesos** — no existen en el sistema. Si un comp pide weight intermedio (300, 600), mapéalo al más cercano disponible (Regular o Medium).

### 15.9 No hay componente FormField · spec mínima provisional

El sistema actual no tiene componente Input / FormField / Form. Si una landing lo necesita (típicamente §7.4 regalo+canjeo, futuras landings con captura de email), aplica esta spec mínima **provisional** mientras se componentiza:

#### Input

| Atributo | Valor |
|---|---|
| HTML | `<input type="email">`, `<input type="text" autocomplete="off">`, etc. |
| Tipografía valor | Confi Sans Regular 15 / `Text/Primary` `#121212` |
| Tipografía placeholder | Confi Sans Regular 15 / `Text/Secondary` `#737373`, sin italic |
| Border | `0.7px` `Steel/200` `#bfc7ce` |
| Border radius | `radius/sm` 2px |
| Background | `Core/Neutral/0` `#ffffff` |
| Padding | 14px vertical · 16px horizontal |
| Height (derivada) | ~44px |
| Outline navegador | `outline: none` (delegar affordance al border) |

#### Estados

| Estado | Border |
|---|---|
| Default | `0.7px Steel/200 #bfc7ce` |
| Focus | `0.7px Text/Primary #121212` (cambio de color, mismo grosor) |
| Error | `0.7px Red/700 #FF2D16` *(precedente nuevo — registrar en `Landings · ESTADO.md`)* |
| Disabled | `0.7px Steel/150 #d2d8dd` + `opacity 0.5` *(derivado, sin token oficial)* |

#### Label arriba del input (no placeholder-as-label)

- Tipografía: `parrafo-bold` (Confi Sans Bold 15) / `Text/Primary` `#121212`
- Gap label↔input: `spacing8` (8px)

#### Mensaje de error / helper text

- Tipografía: `parrafo` (Confi Sans Regular 15) — el sistema no tiene escala 12-14, así que el error queda denso. Si el caso lo requiere, abrir deuda para `parrafo-sm 13`.
- Color error: `Red/700 #FF2D16`
- Color helper neutro: `Text/Secondary #737373`
- Gap input↔mensaje: `spacing8`

#### Espaciado entre campos

- Input ↔ input: `spacing16` (16px)
- Último input ↔ botón submit: `spacing24` (24px)

#### Conflicto iOS — zoom on focus

iOS hace zoom automático en `<input>` con `font-size < 16px`. La escala oficial fija 15. **Decisión actual**: aceptar zoom (15px). Si bloquea UX en producción, escalar mobile a 16px aunque rompa §9.2 — registrar como deuda y abrir excepción puntual.

#### Botón submit del form

- `Button.featured` (`54:1541`) sin icon
- Mobile: full-width
- Tablet/Desktop: ancho contenido (auto)
- Label canónicos: "Canjear", "Suscríbete", "Activar suscripción", "Recibir email"

### 15.10 Cobrand · atribución legal en footer

Algunas campañas cobrand requieren atribución legal del partner ("Financial Times es marca registrada de…"). El sistema actual **no lo contempla**. Si legal lo pide:

- Añadir párrafo extra al final del Footer existente (§15.6)
- Tipografía: Confi Sans Regular 15 / `Text/Secondary` (mismo nivel que el cuerpo del footer)
- Texto literal lo proporciona el equipo legal — no inventar
- Marcar como `[TODO LEGAL: confirmar atribución obligatoria con equipo legal de EC]`

### 15.11 PlanCardRadio · deuda residual

**Component Set creado** (`140:1317`) con 4 variants y **38 bindings de variables Marshall 3** (colores ya no hardcoded). Deuda pendiente:

- **Fuentes**: hoy son Roboto + Playfair Display (temporal) en lugar de Confi Sans + Confi Serif. El sandbox del plugin no puede cargar Confi (§15.1). Cambiar a Confi se hace **manualmente desde la UI de Figma**, donde el font linked sí funciona.
- **Frames originales** `132:7096`, `132:7111`, `1:5489`, `1:5505` siguen en `Landings Referencia` como referencia visual — eliminables cuando se publique la landing oficial usando instances.
- **Tokens tipográficos** (18 / 22 / 24 / 28 / 13 / 14): scoped al componente, fuera de §5.1. Decidir si promover a escala oficial.
- **Mappings de color aplicados** (registrados aquí para auditoría):
  - `#9a9a9a` (precio tachado) → `Semantic/Text/Tertiary` (resuelve `#a3a3a3` Neutral/300, delta perceptual ~5)
  - `#5a5a5a` (meta) → `Semantic/Text/Secondary` (resuelve `#737373`, delta perceptual ~25 — el más cercano del sistema; aceptado)
  - `#bcbcbc` (radio dot desmarcada) → `Semantic/Border/Default` (resuelve a Steel/200 `#bfc7ce`)
  - `#1d1d1b` (title casi negro) → `Semantic/Text/Primary` (`#121212`)
- **Border thickness 1/3/4px**: excepción del sistema (§5.8 fija `0.7px` único). No promovido a token, vive como propiedad inline del componente.

**Button "Continuar"** (CTA único de §6.5 oferta multi-opción) no es ninguno de los variants documentados:
- `Button.featured` actual: bg `Steel/200` + texto `Text/Primary` → no encaja (en la landing es negro filled)
- `Button.primary` actual: outlined → tampoco

El "Continuar" de la landing `1:5296` es **bg `Text/Primary` `#121212` + texto `Neutral/0` `#FFFFFF` + full-width**. Probable nuevo variant `Button.continuar` o `Button.dark`. Pendiente crear master Figma + actualizar §4.2 Button.

### 15.12 MuroInline · deuda residual

**Component Set creado** (`447:2971`) con 4 variants. Bindings de variables Marshall 3 aplicados donde matchean. Deuda pendiente:

- **Color `#828282`** (subtitle y footer text) sin equivalente exacto en Marshall 3. Bindeado a `Semantic/Text/Secondary` (resuelve `#737373`) — delta perceptual ~14. Candidato a promoción como `Semantic/Text/Quaternary` o `Core/Neutral/350` si se repite en más componentes.
- **Tipografía Serif Bold 40** (€ del precio) no existe en escala oficial §5.1/§5.2. Mantenida inline. Candidato a `price/unit-md` (entre `price/unit-lg` 42 y un hipotético menor).
- **Tipografías Sans 18** (Regular / Medium / Bold) del muro no existen en escala oficial §5.1. Mantenidas inline. Candidatos a `body/lg` 18 / `body-bold/lg` 18 / `button/lg` 18.
- **Spacings sin match en Marshall 3**: 60 (padding lateral header), 30 (padding ColPrecio), 36 (padding bottom interno), 21 (padding bottom wrapper). Mantenidos inline. Las variables disponibles son `Spacing 4/8/12/16/20/24/32/40px` + local `Spacing 56px`.
- **Variants Mobile** no existen — la variant Tablet (389w) se usa también para mobile. Si se requiere variant Mobile específica más estrecha (<375), crear master nuevo.
- Si estos tokens se promueven en el futuro, registrar D nueva en `Landings · ESTADO.md`.

---

## Resumen — qué hacer cuando recibas un brief

1. **Lee este archivo entero** (es tu único punto de entrada).
2. **Identifica la variante** del brief: §6 si /suscribete, §7 si /regala.
3. **Lista los bloques en orden** según la variante.
4. **Mapea cada bloque** a su componente y variant Figma (§4).
5. **Aplica tokens** según §5 (tipografía, color, spacing, radius).
6. **Genera las 3 versiones responsive** según §8.
7. **Rellena copy con placeholders + TODOs** según §10 si el usuario no proporciona texto.
8. **Avisa al usuario** si el brief cruza alguna regla inviolable de §9 o un caso de borde de §11/§15.
9. **Verifica** con `get_screenshot` o el UI kit live.
10. **Entrega** según el formato que pida el usuario (HTML, JSX, instrucciones Figma, spec Markdown).

---

## Contacto

Kike López (Enrique López de Andrés) · Diseño · El Confidencial
elopez@elconfidencial.com

Si encuentras una inconsistencia entre este `CONTEXT.md` y el Figma file actual, **gana el Figma** — y el `.md` se actualiza. Reporta la inconsistencia.
