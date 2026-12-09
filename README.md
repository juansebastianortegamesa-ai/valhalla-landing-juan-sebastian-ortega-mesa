# VALHALLA Software — Landing Page

Página web informativa y de captación de leads para **VALHALLA Software**, un servicio especializado en auditoría de código, detección de vulnerabilidades, control de deuda técnica y acompañamiento para equipos de desarrollo en Latinoamérica.

---

## Tecnologías utilizadas

* **Tailwind CSS v3:** Implementado mediante CDN con configuración personalizada (`tailwind.config`) para tokens de color (`bg`, `surface`, `surface-alt`, `accent`, `accent-hover`, `on-accent`, `text`, `muted`, `error`, `footer`), familias tipográficas y radios de borde (`rounded-pill`, `rounded-card`).
* **HTML5 Semántico:** Maquetación estructurada con etiquetas nativas (`<header>`, `<nav>`, `<main>`, `<section>`, `<article>`, `<aside>`, `<figure>`, `<details>`, `<summary>`, `<blockquote>`, `<cite>`, `<footer>`) y atributos de accesibilidad (`aria-label`, `aria-describedby`, `role="alert"`).
* **CSS3 (`:root`):** Hoja de estilos complementaria (`styles.css`) con variables personalizadas sincronizadas con la paleta de diseño, efectos de fondo y estilos base.
* **Google Fonts (`Inter`):** Tipografía principal del sistema de diseño cargada con pesos variables (`100` a `900`) y optimizada con `preconnect`.
* **SVG Inline:** Iconografía vectorial integrada directamente en el HTML para máximo rendimiento sin dependencias externas.

---

## Contenido de la página

La página está organizada de forma semántica en las siguientes secciones:

1. **Encabezado y Navegación (`<header>`):**
   * Barra superior fija (`sticky top-0`) con el logotipo de la marca y navegación directa hacia cada sección.
   * Menú desplegable accesible para dispositivos móviles implementado sin JavaScript mediante un `checkbox` oculto (`peer`) y etiquetas `<label>`.
2. **Hero / Inicio (`#home`):**
   * Propuesta de valor principal con tipografía fluida (`clamp`).
   * Formulario de suscripción rápida en formato cápsula con el campo de correo y el botón integrados, incluyendo validación en tiempo real.
3. **Nosotros (`#about`):**
   * Descripción en dos columnas de la metodología de auditoría (revisiones humanas + herramientas automáticas) acompañada de una ilustración responsiva de apoyo.
4. **Cómo funciona (`#services`):**
   * Presentación del alcance en Latinoamérica a la izquierda y una lista de **3 pilares de servicio** con iconos circulares en color acento a la derecha:
     * **Publicación:** Planea, revisa y publica cada versión con controles de calidad automáticos.
     * **Analítica:** Mide el rendimiento de tu aplicación y recibe reportes fáciles de entender.
     * **Acompañamiento:** Un auditor asignado resuelve tus dudas y revisa contigo cada hallazgo.
5. **Preguntas Frecuentes y Boletín (`#faq`):**
   * Acordeón interactivo construido con etiquetas nativas `<details>` y `<summary>`.
   * Tarjeta lateral (`<aside>`) con formulario de suscripción al boletín informativo en formato cápsula.
6. **Testimonios (`#testimonials`):**
   * Sección extendida a todo el ancho de la pantalla (`w-full`) con reseñas de clientes.
   * Carrusel con desplazamiento táctil horizontal (`snap-x`) en móviles y cuadrícula de 3 columnas en escritorio.
7. **Pie de página (`<footer>`):**
   * Aviso de derechos de autor y enlaces rápidos de navegación, incluyendo retorno al inicio.

---

## Características y funciones principales

* **Diseño 100 % Responsive (Mobile-First):** Adaptación fluida desde pantallas de `320px` hasta monitores de escritorio amplios mediante utilidades de **Tailwind CSS v3**, tipografía escalable con `clamp()` y prevención de desbordamiento horizontal (`overflow-x-clip`).
* **Formularios integrados en cápsula:** Tanto el formulario del Hero como el del boletín agrupan el campo `<input type="email">` y el botón `<button type="submit">` dentro de un mismo contenedor redondeado (`rounded-pill`) con indicadores visuales de foco y error.
* **Accesibilidad y Semántica:** Áreas táctiles mínimas de `44px` (`min-h-[44px]`), contraste optimizado, jerarquía de encabezados (`<h1>` a `<h3>`) y estados `:focus-visible` para navegación por teclado.
* **Validación Nativa de Formularios:** Retroalimentación visual inmediata en bordes y mensajes de error mediante pseudoclases CSS (`:invalid`, `:user-invalid`, `:placeholder-shown`) combinadas con `group-has-[...]` en Tailwind CSS v3.
* **Interactividad sin JavaScript:** Tanto el menú hamburguesa móvil como los acordeones de preguntas frecuentes funcionan de forma nativa con HTML5 y CSS.
* **Sistema de Diseño Unificado:** Paleta oscura de alto contraste (`#0D121C` y `#1C2333`) con acentos verde lima (`#D6F98A`), tipografía (`Inter`) y radios de borde sincronizados entre Tailwind CSS v3 y variables `:root` en CSS.

---

## Estructura de carpetas

```text
valhalla-software/
├── index.html              # Estructura principal, semántica y clases de utilidad Tailwind CSS v3
├── styles.css              # Variables globales (:root), estilos base y fondos personalizados
├── README.md               # Documentación general, tecnologías y estructura del proyecto
├── explicacion_prompt.txt  # Detalle técnico de las correcciones de responsive y formularios
└── images/                 # Recursos gráficos y multimedia
    └── manenuncomputador.png
```
