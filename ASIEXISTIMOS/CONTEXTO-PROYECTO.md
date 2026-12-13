# Contexto del proyecto: web demo "Así Existimos"

Documento de traspaso para que otro agente de Claude pueda continuar el trabajo sin perder información. Resume la conversación en la que se creó la web demo (13 de diciembre de 2026).

---

## 1. Qué es el proyecto

- **Nombre:** ASÍ EXISTIMOS
- **Lema:** Voces que renacen
- **Qué es:** asociación de familias y supervivientes de ASI (abuso sexual infantil). Acompaña desde la infancia hasta la vida adulta.
- **Qué se pidió:** una **página web demo** para enseñar al cliente cómo quedaría el resultado final. Es una prueba visual, no la web definitiva.

## 2. Requisitos del cliente

**Objetivos de la web:**
- Que las personas puedan **contactar**.
- Que puedan **hacer donaciones**.
- Que puedan **conocer los servicios**.

**Secciones pedidas:**
- Quiénes somos
- Cómo nace el proyecto
- Servicios
- Galería
- Blog
- Formulario de contacto
- "Etc." (se añadieron: ayuda urgente, proceso del primer paso, donaciones, pie de página)

**Estilo:**
- Colores: **morados, rosas, dorados, fucsia**.
- Sensación **muy cálida y familiar**, de calidad.
- Textos: los escribe Claude **como ejemplo**.
- Fotos: **genéricas de muestra**.
- Datos de contacto: **inventados** de momento.
- Se quiere un **enlace** para enseñarla.

**Webs de referencia que dio el cliente** (por estructura y temática):
- https://fbernadet.org/
- https://angelblau.com/servicios/comunidad-sasi-tu-espacio-seguro-para-conectar-y-avanzar/

Nota: en la primera versión **no se llegaron a abrir** estas webs; la estructura se basó en la típica de fundaciones de este tipo. Pendiente revisarlas si el cliente quiere copiar algo concreto.

**Logo:** archivo `logo.webp` en la misma carpeta. Árbol rosa/fucsia con un corazón entre las ramas, raíces visibles y una familia de cinco elefantes bajo el árbol. Texto "ASI EXISTIMOS / VOCES QUE RENACEN" en serif mayúsculas color granate-fucsia. Fondo blanco (no transparente).

## 3. Archivos

Carpeta: `C:\Users\roger\OneDrive\Desktop\WEBS\asi-existimos\`

| Archivo | Qué es |
|---|---|
| `index.html` | La web completa en un solo archivo (HTML + CSS + JS dentro). |
| `logo.webp` | Logo de la asociación. |
| `CONTEXTO-PROYECTO.md` | Este documento. |

## 4. Dónde está publicada

1. **Artefacto de Claude** (privado, solo el propietario):
   https://claude.ai/artifact/DPU4woUpMqiPj6mfeY1fr8
   - Slug: `6450b547-2145-475d-ad77-5d9166261809`
   - Problema: quien no tiene cuenta de Claude no puede verlo bien, por eso se pasó a Netlify.

2. **Netlify** (subida arrastrando la carpeta `asi-existimos`):
   https://ephemeral-brioche-e9422f.netlify.app
   - Proyecto de Netlify: `ephemeral-brioche-e9422f`
   - **Problema abierto:** al abrir el enlace redirige a una página de Netlify "Team protection" y pide iniciar sesión (respuesta 401). Hay que desactivar la protección en *Project configuration → Access & security → Visitor access* (ponerla en pública), o volver a subir la carpeta desde https://app.netlify.com/drop sin pasar por la sección de agentes.
   - Ojo: el enlace que se comparte es el `.netlify.app`, **no** el de `app.netlify.com/projects/...` (ese es el panel privado).
   - Cada vez que se cambie la web hay que volver a arrastrar la carpeta a Netlify.

3. **Nuevo artefacto de Claude** (13 dic 2026, en el proyecto "Web asociacion Asi existimos"): copia exacta de la web, sin cambios.
   https://claude.ai/artifact/9tB3mgfu5oqVrQULg1tEto
   - Slug: `47ee3bd4-20a0-4385-9b4c-2822f1442b28`
   - Privado; se puede compartir desde el propio enlace.

## 5. Cómo es la web (estructura actual)

Una sola página con scroll y menú que salta a cada sección. Adaptada a móvil (menú desplegable "Menú" por debajo de 980 px).

1. **Barra "Salir rápido"** arriba del todo (morado oscuro): enlace que lleva a Google, para que una víctima pueda cerrar la página rápido. Habitual en webs de apoyo.
2. **Cabecera fija** con logo redondo pequeño, nombre, enlaces (Quiénes somos, Cómo nace, Servicios, Galería, Blog, Contacto) y botón dorado **Donar**.
3. **Portada**: titular "Nadie debería atravesarlo en soledad", texto de presentación, botones "Pide ayuda" y "Colabora con nosotros", sellos "Confidencial · Sin juicios · Atención gratuita", y el logo grande dentro de un círculo blanco con aros rosa y dorado.
4. **Franja de ayuda urgente** (granate): Emergencias 112 y Fundación ANAR para niños y adolescentes 900 20 20 10 (teléfonos públicos reales de España).
5. **Quiénes somos**: texto + 4 valores (Escucha, Confidencialidad, Calidez, Comunidad). Se usa la metáfora de los elefantes del logo como "manada".
6. **Cómo nace el proyecto** (fondo morado): línea de tiempo 2019 → 2020 → 2022 → Hoy, con cita. **Fechas e historia inventadas**, marcadas como ejemplo.
7. **Servicios** (6 tarjetas): Supervivientes adultos, Infancia y adolescencia, Apoyo a familias, Grupos de apoyo (comunidad), Orientación jurídica, Prevención y formación.
8. **Así es el primer paso** (4 pasos): Nos escribes → Primera escucha (menos de 72 h) → Tu plan → Caminamos contigo.
9. **Galería**: carrusel con flechas y 6 **ilustraciones SVG** dibujadas en código (círculo de escucha, taller de arte, jornada de sensibilización, paseo, encuentro anual, espacio infantil). Son ilustraciones y no fotos porque el artefacto de Claude no permite cargar imágenes de internet. En la web final irían fotos reales.
10. **Blog**: 3 artículos de ejemplo con fecha (noviembre-diciembre 2026).
11. **Donaciones** (fondo morado oscuro): selector Mensual / Una vez, importes 10, 25, 50, 100 € u otra cantidad, texto que explica a qué ayuda ese importe, formas de pago (Tarjeta, Bizum, Hazte socio). El botón abre un aviso de demo: **no cobra nada**.
12. **Contacto**: formulario (nombre o alias, correo, teléfono opcional, "me pongo en contacto como", mensaje, casilla de privacidad). **No envía nada**: muestra un mensaje de demo. Al lado, datos de contacto **inventados**: +34 555 123 456, hola@asiexistimos.org, Calle de la Esperanza 12, 08001 Barcelona, lunes a viernes 9:00-19:00, y botones de Instagram, Facebook y YouTube (sin enlace real).
13. **Pie de página**: logo, enlaces de Asociación, Ayuda y Legal (aviso legal, privacidad, cookies, transparencia), "Página de demostración".

## 6. Diseño

- **Colores** (variables CSS en `:root`):
  - Fucsia / rosa: `#c2185b` (en oscuro `#f06292`)
  - Granate (botón principal, color del texto del logo): `#a3124b`
  - Morado: `#4a1d5e`, morado oscuro: `#36123f`
  - Dorado: `#c9a14a`, dorado suave: `#f3dfa8`
  - Fondos suaves: rosa `#fdeef4`, lavanda `#f3e9f8`
- **Tipografías** (Google Fonts): **Marcellus** para títulos (parecida a la letra del logo) y **Nunito Sans** para el texto.
- Tiene **modo claro y modo oscuro** automático, según el navegador.
- Iconos dibujados en SVG dentro del código (no usa emojis).

## 7. Pendientes y mejoras sugeridas

- [ ] **Netlify:** quitar la protección "Team protection" para que el cliente pueda abrir el enlace sin iniciar sesión.
- [ ] **Logo en modo oscuro:** el logo tiene fondo blanco cuadrado y en modo oscuro se ven las esquinas dentro del círculo. Arreglo: recortar la imagen en redondo (por ejemplo `border-radius:50%` y `overflow:hidden` en `.logo-disc`, o ajustar el `padding`).
- [ ] Revisar las dos webs de referencia y adaptar la estructura si el cliente lo pide.
- [ ] Sustituir textos, historia, fechas, datos de contacto y redes sociales por los reales cuando el cliente los dé.
- [ ] Sustituir las ilustraciones de la galería y del blog por fotos reales (en Netlify sí se pueden usar archivos de imagen en la carpeta).
- [ ] Para la web definitiva: conectar el formulario a un servicio real (por ejemplo Netlify Forms) y el botón de donar a una pasarela de pago real.
- [ ] No inventar testimonios, cifras ni resultados de la asociación: solo usar datos que dé el cliente.

## 8. Notas para el agente

- El tema es sensible (abuso sexual infantil): tono respetuoso, cálido, sin detalles gráficos, centrado en apoyo y esperanza.
- Todo lo inventado está marcado en la página como "de ejemplo" o "demo". Mantenerlo así hasta tener los datos reales.
- La persona que lleva el proyecto se comunica en **español**.

## 9. Historial en el proyecto de Claude (13 dic 2026)

- Se subió el zip con `index.html`, `logo.webp` y este documento.
- Se publicó la web tal cual como nuevo artefacto (ver sección 4, punto 3). No se ha hecho ningún cambio en el diseño ni en los textos.
