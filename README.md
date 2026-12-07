<div align="center">
  <img src="public/images/cookpilot/cookpilot_logo.png" alt="CookPilot logo" width="132" />
  <h1>CookPilot Web</h1>
  <p><strong>Cocina lo que quieras. A tu manera.</strong></p>
  <p>Plataforma web comercial y de descubrimiento culinario.<br/>Ingeniería frontend avanzada, diseño editorial y experiencias cinematográficas interactivas.</p>
  <p>
    <a href="https://cookpilot.pro/"><img src="https://img.shields.io/badge/Live-cookpilot.pro-E9AA16?style=flat-square&amp;logo=vercel&amp;logoColor=white" alt="Live website"></a>
    <img src="https://img.shields.io/badge/Next.js-16.2.4-111111?style=flat-square&amp;logo=nextdotjs&amp;logoColor=white" alt="Next.js 16">
    <img src="https://img.shields.io/badge/React-19.2.4-087EA4?style=flat-square&amp;logo=react&amp;logoColor=white" alt="React 19">
    <img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&amp;logo=typescript&amp;logoColor=white" alt="TypeScript 5">
  </p>
  <p>
    <img src="https://img.shields.io/badge/Motion-GSAP%20%2B%20ScrollTrigger-759B32?style=flat-square&amp;logo=gsap&amp;logoColor=white" alt="GSAP and ScrollTrigger">
    <img src="https://img.shields.io/badge/Data-Supabase%20%2B%20PostgreSQL-3ECF8E?style=flat-square&amp;logo=supabase&amp;logoColor=white" alt="Supabase and PostgreSQL">
    <img src="https://img.shields.io/badge/Cloud-Vercel-111111?style=flat-square&amp;logo=vercel&amp;logoColor=white" alt="Vercel">
    <img src="https://img.shields.io/badge/i18n-ES%20%2F%20EN-E9AA16?style=flat-square" alt="Spanish and English">
  </p>
  <p><a href="https://cookpilot.pro/"><strong>Explorar CookPilot ↗</strong></a> · <a href="https://cookpilot.pro/es/gallery">CookShare</a> · <a href="docs/cookpilot_artistic_direction.md">Dirección artística</a> · <a href="docs/cookshare/02_COOKSHARE_WEB_DISCOVERY_IMPLEMENTATION.md">Arquitectura web</a> · <a href="https://www.christopherpaz.dev/?experience=cookpilot-web#experience">Case study</a></p>
  <a href="https://cookpilot.pro/"><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/landing_hero.png" alt="CookPilot Web — hero cinematográfico y tipografía editorial" width="100%" /></a>
</div>

---

## ✨ Qué es CookPilot Web

CookPilot Web es la superficie comercial y pública del ecosistema CookPilot. Su propósito es comunicar las capacidades de la aplicación móvil, permitir el descubrimiento de contenido culinario y conectar esa experiencia con la instalación o apertura de la app.

**No es únicamente una landing:** combina una narrativa visual controlada por scroll con una aplicación web funcional, conectada a datos reales del backend y diseñada para que el contenido público pueda ser descubierto por usuarios y buscadores.

<table>
<tr>
<td width="50%" valign="top"><h3>🎬 Experiencia cinematográfica</h3>Una secuencia visual reversible, construida con GSAP y ScrollTrigger, que transforma la intención de cocinar en planificación, preparación y resultado.</td>
<td width="50%" valign="top"><h3>🎨 Diseño UI/UX</h3>Dirección artística propia, tipografía editorial, composiciones responsivas, fotografía gastronómica, temas claro y oscuro y un sistema de diseño centralizado.</td>
</tr>
<tr>
<td valign="top"><h3>🧩 Demostraciones interactivas</h3>Listas de compras, cocina guiada, carruseles de recetas y comparación Free/Pro que explican el producto mediante interacción.</td>
<td valign="top"><h3>🔎 CookShare</h3>Galería pública conectada a PostgreSQL, búsqueda facetada, filtros multidimensionales, paginación por cursor y páginas dinámicas.</td>
</tr>
<tr>
<td valign="top"><h3>🌐 SEO técnico e i18n</h3>Rutas ES/EN, contenido renderizado en servidor, metadata dinámica, URLs canónicas, JSON-LD y sitemaps.</td>
<td valign="top"><h3>📱 Web-to-App</h3>URLs compartibles, códigos QR, enlaces contextuales, Android App Links e integración con los canales de distribución móvil.</td>
</tr>
</table>

## 🎨 Dirección artística & Creative Frontend

La experiencia visual se construye alrededor de cuatro principios: producto editorial premium, gastronomía deseable y real, producto digital funcional y dirección cinematográfica controlada.

El diseño utiliza CSS personalizado, CSS Modules, tokens compartidos, tipografía Outfit y Permanent Marker, fotografía, profundidad y composición espacial. El movimiento comunica relaciones entre objetos y estados del producto, en lugar de funcionar como decoración independiente.

### Del antojo a la mesa

~~~mermaid
flowchart LR
    A["Hero · deseo"] --> B["Intención e ingredientes"]
    B --> C["Transformación"]
    C --> D["Lista de compras"]
    D --> E["Cocina guiada"]
    E --> F["Planificación"]
    F --> G["Resultado en mesa"]
    G --> H["Producto móvil"]
~~~

La secuencia inicial se orquesta en [FilmScreen.tsx](src/features/landing/screens/FilmScreen.tsx) con un único timeline GSAP reversible. ScrollTrigger vincula el progreso de la escena al desplazamiento, mientras React coordina el ciclo de vida del sistema.

| Decisión de ingeniería | Implementación |
|---|---|
| Motion semántico | Timelines, labels, easing y continuidad de objetos entre escenas. |
| Composición espacial | Transformaciones 2D/3D, perspectiva y coordenadas calculadas a partir del viewport. |
| Responsive motion | GSAP MatchMedia, composiciones diferenciadas para móvil y desktop y recalibración ante resize. |
| Accesibilidad | Navegación por teclado, atributos ARIA y adaptación a preferencias de movimiento reducido. |
| Design system | Design tokens, tipografía compartida, superficies, temas y componentes reutilizables. |
| Efectos visuales | Motion, IntersectionObserver y un efecto Liquid Glass con filtros SVG y ResizeObserver. |

### Evidencias visuales

<table>
<tr>
<td width="50%"><a href="https://cookpilot.pro/"><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/recipe_import_dark.png" alt="Narrativa de producto y composición cinematográfica"/></a><br/><strong>Narrativa visual</strong> · Presentación del producto</td>
<td width="50%"><a href="https://cookpilot.pro/"><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/menu_composition.png" alt="Composición editorial de recetas y menús"/></a><br/><strong>Editorial layout</strong> · Composición gastronómica</td>
</tr>
<tr>
<td><a href="https://cookpilot.pro/"><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/guided_cooking.png" alt="Demostración interactiva de cocina guiada"/></a><br/><strong>Product experience</strong> · Cocina guiada</td>
<td><a href="https://cookpilot.pro/"><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/saved_recipes.png" alt="Diseño editorial asimétrico de recetas guardadas"/></a><br/><strong>UI/UX</strong> · Jerarquía y composición</td>
</tr>
<tr>
<td><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/pro_comparison_dark.png" alt="Comparación Free y Pro en modo oscuro"/><br/><strong>Dark theme</strong> · Experiencia comercial</td>
<td><img src="https://raw.githubusercontent.com/Paz1CP/portfolio/65ac08d2fa461b997e726194861cf1fbface27c8/public/images/experience/CookPilot%20Web/pro_comparison_light.png" alt="Comparación Free y Pro en modo claro"/><br/><strong>Light theme</strong> · Sistema de diseño</td>
</tr>
</table>

[Dirección artística canónica →](docs/cookpilot_artistic_direction.md) · [Design tokens →](src/design/cookpilot-design-tokens.css) · [Motion primitives →](src/shared/motion/motion.tsx)

## 🏗️ Arquitectura React & Next.js

La plataforma utiliza **React 19, Next.js 16 App Router y TypeScript** con una arquitectura modular por funcionalidades. Las responsabilidades de renderizado, interacción y acceso a datos se distribuyen entre Server Components, Client Components y servicios de servidor.

~~~mermaid
flowchart TD
    U["Usuario · navegador"] --> V["Vercel · Next.js App Router"]
    V --> C["Client Components · React"]
    V --> S["Server Components · páginas públicas"]
    C --> F["Landing · GSAP / Motion"]
    C --> G["Gallery · búsqueda y filtros"]
    G --> API["Route Handlers · /api/gallery"]
    API --> Q["Query layer · contratos TypeScript"]
    S --> Q
    S --> R["Public object resolver"]
    Q --> DB[("Supabase · PostgreSQL")]
    R --> DB
    S --> SEO["Metadata · JSON-LD · sitemap"]
    C --> M["Imágenes y CDN"]
    S --> M
    C --> A["Web-to-App · Android"]
~~~

| Capa | Responsabilidad |
|---|---|
| React | Composición de componentes, Hooks, Context, estado derivado y ciclo de vida de las interacciones. |
| Next.js | App Router, rutas dinámicas, SSR, Server/Client Components, Route Handlers y generación de metadata. |
| TypeScript | Contratos de datos, filtros, cursores, proyecciones públicas y componentes tipados. |
| Presentación | CSS Modules, tokens, layouts responsivos, Motion y GSAP. |
| Acceso a datos | Clientes públicos Supabase, consultas de facetas y RPCs de PostgreSQL. |
| Plataforma | Vercel, configuración regional, optimización de imágenes y control HTTP de caché. |

## 🔎 CookShare — Public Content Discovery

CookShare convierte la web en una superficie funcional de distribución y descubrimiento. Reutiliza el dominio culinario del backend compartido en lugar de duplicar sus reglas de negocio.

### Flujo E2E de búsqueda

~~~mermaid
flowchart LR
    A["Búsqueda y filtros"] --> B["React + estado URL"]
    B --> C["Next.js Route Handler"]
    C --> D["Normalización y contrato tipado"]
    D --> E["PostgreSQL RPC"]
    E --> F["Proyección de tarjetas públicas"]
    F --> G["Galería y cursor siguiente"]
    G -. Carga incremental .-> C
~~~

La primera página de resultados se obtiene en servidor. Las interacciones posteriores actualizan los parámetros de URL y solicitan resultados a la API. El adaptador de consultas traduce el estado normalizado al contrato de la RPC; PostgreSQL se encarga de matching, filtrado y ranking.

| Capacidad | Implementación |
|---|---|
| Faceted search | Categorías, tipos de plato, momentos de comida, perfiles culinarios y nutricionales. |
| Filtros multidimensionales | Inclusión/exclusión de ingredientes, tiempo, porciones, energía, macronutrientes y fibra. |
| Gestión de estado | Parámetros de URL, selección de filtros, estados de carga y errores. |
| Paginación | Cursores serializados, carga incremental y deduplicación de resultados. |
| REST API | `GET /api/gallery` y `GET /api/gallery/facets`. |
| Integración SQL | `home.rpc_cookshare_gallery_candidates` y capa de consultas de facetas. |
| Resolución de contenido | `home.rpc_resolve_cookshare_public_content`, validación de slugs y handles y normalización de identidad. |

[Explorar la galería ↗](https://cookpilot.pro/es/gallery) · [GalleryClient](src/features/gallery/GalleryClient.tsx) · [Query layer](src/lib/cookshare/gallery.ts) · [Contratos de consulta](src/lib/cookshare/gallery-query.ts)

### Páginas públicas

| Recurso | Ruta en español | Ruta en inglés |
|---|---|---|
| Galería | `/es/gallery` | `/en/gallery` |
| Recetas | `/es/recetas/[slug]` | `/en/recipes/[slug]` |
| Menús | `/es/menus/[slug]` | `/en/menus/[slug]` |
| Días | `/es/dias/[slug]` | `/en/days/[slug]` |
| Semanas | `/es/semanas/[slug]` | `/en/weeks/[slug]` |
| Listas | `/es/listas/[slug]` | `/en/lists/[slug]` |
| Ingredientes | `/es/ingredientes/…` | `/en/ingredients/…` |
| Categorías | `/es/categorias/…` | `/en/categories/…` |

Los recursos que lo requieren admiten rutas asociadas a un handle. Las recetas contextuales preservan su relación con el menú, día, semana o lista desde la que se navega.

La web comercial no replica el estado autenticado ni el sistema de billing de la aplicación móvil. El acceso público depende de los contratos y políticas del backend.

[Consultar la implementación de CookShare →](docs/cookshare/02_COOKSHARE_WEB_DISCOVERY_IMPLEMENTATION.md)

## 🌐 Technical SEO & Web Performance

El SEO forma parte de la arquitectura de contenido, no de una capa de marketing añadida posteriormente.

~~~mermaid
flowchart LR
    A["URL localizada"] --> B["Next.js · resolución en servidor"]
    B --> C["Proyección pública"]
    C --> D["HTML renderizado"]
    C --> E["Metadata + JSON-LD"]
    F["Candidatos públicos"] --> G["Sitemap dinámico"]
    D --> H["Descubrimiento en buscadores"]
    E --> H
    G --> H
~~~

| Área | Implementación |
|---|---|
| Indexación | HTML renderizado en servidor, URLs canónicas, redirecciones permanentes, robots.txt y sitemap dinámico. |
| SEO multilingüe | Metadata ES/EN y enlaces alternativos de idioma mediante hreflang. |
| Datos estructurados | Schema.org JSON-LD: Recipe, HowToStep, BreadcrumbList, Organization y WebSite. |
| Control de indexación | Noindex para determinadas variantes de consulta y páginas contextuales. |
| Social sharing | Open Graph y metadata de tarjetas sociales. |
| Imágenes | Next/Image, lazy loading, decoding y prioridades de carga según contexto. |
| Caching | Caché HTTP y stale-while-revalidate en galería; React Cache para deduplicar resolución de contenido y metadata dentro de una petición. |
| Publicación y revocación | Resolución de objetos públicos con no-store para consultar su estado actual en solicitudes posteriores. |
| Ejecución regional | Funciones de galería en `gru1` (São Paulo), próximas al backend. |
| Seguridad web | X-Content-Type-Options, Referrer-Policy, X-Frame-Options y Permissions-Policy. |

[Metadata](src/shared/config/metadata.ts) · [Structured data](src/lib/cookshare/structured-data.ts) · [Sitemap](src/app/sitemap.ts) · [Robots](src/app/robots.ts) · [Vercel config](vercel.json)

## 🧰 Stack tecnológico

| Capa | Tecnologías |
|---|---|
| Frontend | ![Next.js](https://img.shields.io/badge/Next.js-111827?style=flat-square&logo=nextdotjs) ![React](https://img.shields.io/badge/React-087EA4?style=flat-square&logo=react&logoColor=white) ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) |
| Creative development | ![GSAP](https://img.shields.io/badge/GSAP-648C32?style=flat-square&logo=gsap&logoColor=white) · ScrollTrigger · Motion · SVG · CSS3 · CSS Modules |
| Diseño | UI/UX · Art Direction · Design Tokens · Responsive Design · Light/Dark Themes |
| Datos | ![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=flat-square&logo=supabase&logoColor=white) ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) · RPCs · REST |
| Infraestructura | ![Vercel](https://img.shields.io/badge/Vercel-111111?style=flat-square&logo=vercel&logoColor=white) · Next.js runtime · CDN · HTTP caching |
| Distribución | Schema.org · JSON-LD · i18n · QR · Android App Links · Google Analytics |

## 📦 Organización del repositorio

~~~text
CookPilot-Web/
├── src/
│   ├── app/                 # App Router, ES/EN, API y SEO
│   ├── features/
│   │   ├── landing/         # Secuencia cinematográfica y demos
│   │   ├── gallery/         # Descubrimiento, búsqueda y filtros
│   │   └── public-object/   # Renderizado de contenido público
│   ├── shared/              # UI, layout, motion, config y descargas
│   ├── design/              # Tokens y tipografía
│   ├── contexts/            # Contexto de idioma
│   ├── lib/
│   │   ├── cookshare/       # Contratos, query layer y resolución
│   │   └── supabase/        # Clientes y configuración
│   └── proxy.ts             # Locale, dominio canónico y headers
├── public/                  # Assets visuales de producto y marca
├── supabase/
│   ├── migrations/          # Cambios SQL relacionados con la web
│   └── functions/           # Funciones auxiliares
├── docs/                    # Producto, dirección artística y CookShare
├── next.config.ts
├── vercel.json
└── package.json
~~~

## 💻 Desarrollo local

**Requisitos:** Git, Node.js compatible con Next.js 16 (20.9 o superior), npm y acceso a un backend Supabase compatible para ejecutar CookShare con datos.

~~~bash
git clone https://github.com/Paz1CP/CookPilot-Web.git
cd CookPilot-Web
npm ci
~~~

Configurar `.env.local` a partir de [`.env.example`](.env.example). El ejemplo no enumera todas las variables requeridas por los módulos de configuración; completar los valores que correspondan al entorno:

| Variable | Uso |
|---|---|
| `NEXT_PUBLIC_SUPABASE_URL` | URL del proyecto Supabase. |
| `NEXT_PUBLIC_SUPABASE_PUBLISHABLE_KEY` | Clave pública del proyecto compatible. |
| `NEXT_PUBLIC_SITE_URL` | URL base del sitio. |
| `NEXT_PUBLIC_MEDIA_BASE_URL` | URL base de medios. |
| `NEXT_PUBLIC_GA_MEASUREMENT_ID` | Google Analytics; opcional, dejar sin definir en desarrollo. |

No utilizar claves de servicio ni credenciales privadas como variables `NEXT_PUBLIC_*`. El repositorio contiene la integración web y migraciones complementarias, no un entorno autónomo con la totalidad del catálogo y backend comercial.

~~~bash
npm run dev
# http://localhost:3001
~~~

Comprobaciones y build:

~~~bash
npm run lint
npx tsc --noEmit
npm run build
npm run start
~~~

## 📚 Documentación

| Tema | Referencia |
|---|---|
| Identidad visual | [Dirección artística canónica](docs/cookpilot_artistic_direction.md) |
| Producto | [Documentación canónica de CookPilot](docs/product/cookpilot_product_canonical.md) |
| Fundamentos de CookShare | [Implementation foundation](docs/cookshare/01_COOKSHARE_IMPLEMENTATION_FOUNDATION.md) |
| Arquitectura web y descubrimiento | [Web discovery implementation](docs/cookshare/02_COOKSHARE_WEB_DISCOVERY_IMPLEMENTATION.md) |
| Integración móvil | [App Links and integration](docs/cookshare/03_COOKSHARE_APP_LINKS_AND_INTEGRATION_IMPLEMENTATION.md) |
| Verificación de enlaces Android | [Manual App Links test](docs/cookshare/03_ANDROID_APP_LINKS_MANUAL_TEST.md) |

## 👨‍💻 Autoría y alcance

**Christopher Paz León — Frontend Software Engineer & UI/UX Designer.** Desarrollo y dirección visual de extremo a extremo, de abril a septiembre de 2026: arquitectura React/Next.js, diseño de interfaces, ingeniería de movimiento, integración con backend, SEO técnico y despliegue en producción.

CookPilot Web forma parte de un producto comercial propio. El repositorio permite examinar la implementación y las decisiones técnicas; su disponibilidad pública no implica por sí sola una licencia de reutilización del código, la marca o los recursos visuales.

Las capturas muestran la web comercial y proceden de las evidencias del portfolio profesional. No representan métricas de tráfico, conversión ni rendimiento.

---

<div align="center">
  <img src="public/images/cookpilot/cookpilot_logo.png" alt="" width="40" />
  <p><strong>CookPilot Web</strong> · Frontend engineering meets cinematic design.</p>
  <p><a href="https://cookpilot.pro/">cookpilot.pro</a> · Desarrollado por <a href="https://github.com/Paz1CP">Christopher Paz León</a> · <a href="https://www.christopherpaz.dev/">Portfolio</a></p>
</div>
