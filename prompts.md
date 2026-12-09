## Documentación de prompts utilizados durante la prueba

### Prompt 1: Corrección de responsive, formularios integrados, lista lateral y testimonios a ancho completo

* **Objetivo:** Corregir los fallos de diseño responsivo y etiquetas mal cerradas en el HTML base, integrar el botón de suscripción dentro del campo de correo en los formularios, agregar la lista de 3 servicios a la derecha de la sección *Cómo funciona* (`#services`) y extender la sección de testimonios (`#testimonials`) a todo el ancho de la pantalla utilizando únicamente Tailwind CSS.
* **Prompt exacto:**
> ayudame a corregir todos los problemas de resposive que tenia la pagina,  aplica las correciones de los formularios  y ayudame a que le formulario incluya  para escribir el corregio junto con el boton de suscribirse, al frente de la seccion de como funciona agrega la siguiente lista y que este al lado derecha,  y que la seccion de comentarios se extienda a lo ancho de la pagina. recuerda que todo debe estar hecho en tailwind,  y la informacion de la lista debe contender esto : Cómo funciona (#services · etiqueta "Cómo funciona")
> Título: "Acompañamos a equipos en toda Latinoamérica"
> Texto: "Startups, agencias y áreas de TI confían en nosotros para mantener su software sano mientras crecen."
> Lista de 3 servicios:
> * Publicación — "Planea, revisa y publica cada versión con controles de calidad automáticos."
> * Analítica — "Mide el rendimiento de tu aplicación y recibe reportes fáciles de entender."
> * Acompañamiento — "Un auditor asignado resuelve tus dudas y revisa contigo cada hallazgo."
> 
> 


* **Técnica aplicada:**
* **Contexto:** Se adjuntaron los archivos del proyecto (`index.html` e `index_2.html`) junto con los textos exactos de la sección `#services`.
* **Ejemplos (referencia visual):** Se adjuntaron dos capturas de pantalla (`image_df5c3e.png` y `image_df607e.png`) mostrando el diseño esperado del input en cápsula con botón interno y la lista vertical con iconos circulares en color acento.
* **Tarea:** Corregir el responsive, unificar el input y botón de los formularios, añadir la lista de 3 servicios a la derecha de `#services` y hacer `#testimonials` de ancho completo.
* **Restricciones:** Todo el estilizado debía implementarse exclusivamente con utilidades de Tailwind CSS (`recuerda que todo debe estar hecho en tailwind`).
* **Formato de salida:** Código HTML completo funcional listo para reemplazar el archivo base. *(No se asignó un rol explícito en este turno).*


* **Resumen de lo que respondió la IA:** Entregó el código HTML completo con los tokens `rounded-pill` y `rounded-card` añadidos en `tailwind.config`, corrigió las clases rotas por saltos de línea, cerró etiquetas abiertas (`<h1>`, `<section>`, `<footer>`), integró el campo `<input type="email">` y el botón dentro de un mismo contenedor redondeado, creó la cuadrícula de dos columnas en `#services` con los 3 servicios a la derecha y eliminó el límite `max-w-6xl` en las tarjetas de `#testimonials`.
* **Qué conservé o cambié y por qué:**
* **Conservé:** La estructura de cuadrícula (`lg:grid-cols-2`) para `#services`, los iconos SVG dentro de círculos `bg-accent`, el contenedor tipo píldora con `has-[input:invalid...]` para los formularios y la expansión a ancho completo en `#testimonials`.
* **Cambié:** Descarté las etiquetas `<span>` que la IA introdujo y revertí los cambios no solicitados que hizo sobre los textos originales (como traducir enlaces del menú o cambiar el texto del `<footer>`), solicitando una segunda versión estricta en el siguiente prompt.



---

### Prompt 2: Refinamiento semántico sin etiquetas `<span>` y preservación del código original

* **Objetivo:** Obtener una versión limpia del HTML que mantuviera intactos los textos, enlaces y estructura del archivo original, aplicando HTML5 semántico sin utilizar ninguna etiqueta `<span>`.
* **Prompt exacto:**
> vuelve a pasarme el codigo, con semantica adecuada, recuerda que no puedes usar spans, evita alterar lo que tengo de codigo original, solo centrate en corregir las cosas que te solicite, y agregar la lista que te solicite.


* **Técnica aplicada:**
* **Contexto:** Se adjuntó nuevamente el archivo base (`index_3.html`) como referencia de partida.
* **Tarea:** Regenerar el código aplicando únicamente las correcciones de responsive, formularios, lista de servicios y ancho de testimonios.
* **Restricciones:** Prohibición explícita de usar `<span>` (`recuerda que no puedes usar spans`), prohibición de modificar textos o secciones originales (`evita alterar lo que tengo de codigo original`) y acotamiento estricto del alcance (`solo centrate en corregir las cosas que te solicite`).
* **Formato de salida:** Documento HTML5 semántico completo. *(Sin rol ni ejemplos adicionales).*


* **Resumen de lo que respondió la IA:** Generó el archivo HTML envolviendo el contenido principal en `<main>`, reemplazando todos los `<span>` por etiquetas semánticas o estructurales (`<p>`, `<div>`, `<cite>`), conservando literalmente los textos originales del encabezado, navegación (`home`, `about us`, `services`, `testimonials`, `Pricing`) y pie de página (`© 2026 Altura Cowork`), e integrando únicamente los cambios pedidos.
* **Qué conservé o cambié y por qué:**
* **Conservé:** Todo el bloque `<main>`, el uso de `<cite>` para los autores de testimonios, `<h3>` para los títulos de servicios y preguntas frecuentes, y la ausencia total de `<span>`.
* **Cambié:** Verifiqué manualmente que los enlaces internos (`href`) coincidieran con los `id` reales de cada sección para evitar enlaces rotos en la navegación.



---

### Prompt 3: Generación de documentación (`README.md`) y variables CSS (`:root`)

* **Objetivo:** Crear la documentación técnica del proyecto en Markdown con el resumen de secciones, funcionalidades y árbol de carpetas, junto con una hoja de estilos base con variables CSS (`:root`) sincronizadas con la paleta del proyecto.
* **Prompt exacto:**
> creame un readme con el siguiente contexto del proyecto: donde se explique que contiene la pagina, caracteristicas y funciones, y un indice de las carpetas, tambien creame un root para css donde incluya la informacion de la primera tabla.


* **Técnica aplicada:**
* **Contexto:** Se apoyó en el proyecto web desarrollado en los turnos previos y en la tabla/configuración de tokens de color, tipografía y radios definida al inicio del documento.
* **Tarea:** Producir dos entregables complementarios: la documentación de arquitectura/funciones del proyecto y la definición de custom properties en CSS.
* **Formato de salida:** Dos archivos descargables diferenciados: `README.md` (con estructura de carpetas e inventario de funciones) y `styles.css` (con el bloque `:root`). *(Sin rol, restricciones negativas ni ejemplos).*


* **Resumen de lo que respondió la IA:** Generó `README.md` detallando las 6 secciones de la landing page, sus características técnicas (validación nativa sin JS, menú móvil con `peer-checked`, acordeones `<details>` y diseño responsivo) y el árbol de directorios; además creó `styles.css` con todas las variables `--color-*`, `--font-*` y `--radius-*` dentro de `:root`.
* **Qué conservé o cambié y por qué:**
* **Conservé:** La estructura de secciones del `README.md`, el índice de carpetas y los valores hexadecimales exactos en `:root` (`#0D121C`, `#1C2333`, `#D6F98A`, `#8A93A6`, `#FF6B6B`, `#1E293B`) para garantizar consistencia visual entre Tailwind y CSS puro.
* **Cambié:** Ajusté las referencias de nombres de archivos para que coincidieran exactamente con el directorio local del proyecto (`index.html`, `styles.css`, `images/`).



---

### Prompt 4: Documentación acotada de verificación en archivo de texto

* **Objetivo:** Generar un archivo `.txt` que documentara exclusivamente las correcciones de responsive y la integración del botón dentro de los formularios como evidencia de verificación del proyecto.
* **Prompt exacto:**
> creame un archivo de texto donde expliques el prompt que te lanze para verificar el proyecto, solo centrate en en las correciones del responsive, y en hacer que el formulario tenga adentro el boton


* **Técnica aplicada:**
* **Contexto:** Historial inmediato de la verificación y corrección de `index.html`.
* **Tarea:** Redactar una explicación clara de los cambios aplicados a partir del prompt de verificación.
* **Restricciones:** Delimitación estricta de contenido (`solo centrate en las correciones del responsive, y en hacer que el formulario tenga adentro el boton`), excluyendo explicaciones sobre otras secciones.
* **Formato de salida:** Archivo de texto plano (`explicacion_prompt.txt`). *(Sin rol ni ejemplos).*


* **Resumen de lo que respondió la IA:** Generó el archivo `explicacion_prompt.txt` dividido únicamente en los dos ejes solicitados: la reparación de fallos responsivos (etiquetas sin cerrar, clases cortadas, desbordamiento horizontal y padding móvil) y la unificación del campo de correo y el botón dentro de un contenedor píldora adaptable.
* **Qué conservé o cambié y por qué:**
* **Conservé:** El enfoque directo y técnico sin relleno adicional, ya que cumplía exactamente con el formato y alcance solicitados para la entrega.
* **Cambié:** No requirió modificaciones posteriores porque respetó el límite temático indicado.



---

## Reflexión: detección y corrección de errores de la IA

Durante la prueba, la IA entregó resultados incorrectos o fuera de especificación en **dos momentos concretos**:

1. **Incumplimiento de restricciones semánticas y alteración de contenido original (Respuesta al Prompt 1):**
* **Qué ocurrió:** Aunque se pidió corregir el diseño manteniendo el proyecto base, la IA introdujo múltiples etiquetas `<span>` (prohibidas por las reglas de semántica del proyecto), tradujo por cuenta propia los enlaces del menú original (`home`, `about us`, `services`) al español, eliminó comillas del contenido original y cambió el texto del pie de página de `"© 2026 Altura Cowork"` a `"© 2026 Valhalla Software"`.
* **Cómo lo detecté:** Al revisar el código HTML generado comparándolo línea por línea contra mi `index.html` original y verificando las reglas de la prueba (cero `<span>` y respeto al contenido dado). Al notar esas modificaciones no pedidas, formulé el **Prompt 2** con restricciones explícitas para obligar a la IA a eliminar los `<span>` y conservar intactos los textos originales.


2. **Enlace de navegación apuntando a una sección inexistente (`Pricing` → `#faq`):**
* **Qué ocurrió:** En el archivo base original existía un enlace `<a href="#pricing">Pricing</a>`, aunque la sección de precios aún no formaba parte del HTML. En la segunda iteración, la IA redirigió ese enlace hacia `#faq` sin advertirlo para evitar un ancla vacía.
* **Cómo lo detecté:** Al auditar los atributos `href` del `<nav>` frente a los atributos `id` de cada `<section>` en el navegador y en el código fuente, comprobando que `Pricing` llevaba a *Preguntas frecuentes* en lugar de mantener su destino original o una sección propia.