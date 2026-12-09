# valhalla-landing-juan-sebastian-ortega-mesa
VALHALLA Software — Landing Page
CLAN RITCHIE

Página web informativa y de captación de leads para VALHALLA Software, un servicio especializado en auditoría de código, detección de vulnerabilidades, control de deuda técnica y acompañamiento para equipos de desarrollo en Latinoamérica.

Contenido de la página

La página está organizada de forma semántica en las siguientes secciones:

Encabezado y Navegación (header):

Barra superior fija (sticky) con el logotipo de la marca y navegación directa hacia cada sección.

Menú desplegable accesible para dispositivos móviles implementado sin JavaScript mediante un checkbox oculto (peer) y etiquetas <label>.

Hero / Inicio (#home):

Propuesta de valor principal con tipografía fluida (clamp).

Formulario de suscripción rápida en formato cápsula con validación de correo electrónico en tiempo real.

Nosotros (#about):

Descripción de la metodología de auditoría (revisiones humanas + herramientas automáticas) acompañada de una ilustración de apoyo.

Cómo funciona (#services):

Presentación del alcance en Latinoamérica a la izquierda y una lista de 3 pilares de servicio a la derecha:

Publicación: Control de calidad automático antes de cada lanzamiento.

Analítica: Medición de rendimiento y reportes comprensibles.

Acompañamiento: Asesoría personalizada por un auditor asignado.

Preguntas Frecuentes y Boletín (#faq):

Acordeón interactivo construido con etiquetas nativas <details> y <summary>.

Tarjeta lateral con formulario de suscripción al boletín informativo.

Testimonios (#testimonials):

Sección extendida a todo el ancho de la pantalla con reseñas de clientes.

Carrusel con desplazamiento táctil horizontal (snap-x) en móviles y cuadrícula de 3 columnas en escritorio.

Pie de página (footer):

Aviso de derechos de autor y enlaces rápidos de navegación, incluyendo retorno al inicio.

Características y funciones principales

Diseño 100 % Responsive (Mobile-First): Adaptación fluida desde pantallas de 320px hasta monitores de escritorio amplios mediante utilidades de Tailwind CSS y tipografía escalable con clamp().

HTML5 Semántico y Accesible: Uso estricto de etiquetas estructurales (<header>, <nav>, <main>, <section>, <article>, <aside>, <figure>, <blockquote>, <footer>), atributos ARIA (aria-label, aria-describedby, role="alert"), áreas táctiles mínimas de 44px y estados :focus-visible.

Validación Nativa de Formularios: Retroalimentación visual inmediata en bordes y mensajes de error mediante pseudoclases CSS (:invalid, :user-invalid, :placeholder-shown) sin necesidad de scripts externos.

Interactividad sin JavaScript: Tanto el menú hamburguesa móvil como los acordeones de preguntas frecuentes funcionan de forma nativa con HTML y CSS.

Sistema de Diseño Unificado: Tokens de color, tipografía (Inter) y radios de borde sincronizados entre Tailwind CSS y variables :root en CSS.

Estructura de carpetas

valhalla-software/
├── index.html          # Estructura principal, semántica y clases de utilidad Tailwind CSS
├── styles.css          # Variables globales (:root), estilos base y fondos personalizados
├── README.md           # Documentación general del proyecto
└── images/             # Recursos gráficos y multimedia
    └── manenuncomputador.png
