# Cambios para alvarorios.com

Revisado el 10 de noviembre de 2026. La página está hecha en **WordPress + Elementor**. Para cada cambio: entrar a WordPress → Páginas → Inicio → **Editar con Elementor**, hacer clic en el bloque, cambiarlo y al final darle **Actualizar**.

---

## 1. Pantalla de inicio (lo primero que se ve)

**Hoy:** "ÁLVARO RIOS" en rojo sobre fondo negro, sin foto.

**Cambio:** poner una foto del show de fondo, con el texto encima.

- **Foto:** `artista/web/portada-web-alvaro-rios.jpg` (1920×1280, show con bailarinas y luces).
  Otra opción: `artista/web/portada-web-alternativa.jpg` (cantando con la banda).
- En Elementor: clic en la sección del título → pestaña **Estilo** → **Fondo** → Clásico → Imagen → subir la foto.
  - Posición: *Centro centro* · Tamaño: *Cubrir*
  - **Superposición de fondo:** negro `#0F0F0F` con opacidad 0.55 (para que el texto se lea)

**Textos:**

| Elemento | Texto |
|---|---|
| Título (H1, se queda) | ÁLVARO RÍOS |
| Subtítulo nuevo, debajo | El bachatero número 1 de Colombia |
| Línea pequeña | La mejor bachata de Colombia tiene origen y es de Pereira |
| Botón 1 (rojo) | Contratar show → `https://wa.link/y2z89o` |
| Botón 2 (borde blanco) | Escuchar "Y si no vuelves" → link de Spotify o YouTube del sencillo |

Nota: el título dice "RIOS" sin tilde y en el resto de la página aparece "Ríos". Mejor dejarlo igual en todos lados: **ÁLVARO RÍOS**.

---

## 2. Título mal escrito

**Hoy:** "Opiniones de expertos en la Videos de industria musical" (aparece 2 veces, una para computador y otra para celular).

**Cambio**, en ambas:
> **Lo que dicen de Álvaro Ríos**

---

## 3. Testimonios (Juan Pérez, María Gómez, Carlos Ramírez)

Son los nombres de ejemplo que trae la plantilla. Si una alcaldía los ve, se nota que no son reales, y eso le quita credibilidad a toda la página. **Hay que quitarlos.**

**Mientras consigues testimonios reales,** cambia esa sección por logros comprobables (Elementor: 3 cajas de "Cuadro de icono" o "Contador"):

| Título | Texto |
|---|---|
| +25 años en tarima | De la Orquesta Sabor en Madrid a las fiestas de todo el Eje Cafetero. |
| Mejor videoclip del año | "Equilibrio Sobrenatural", premiado en Colombia y reconocido en México. |
| Pionero de la bachata | Llevó la bachata al Eje Cafetero cuando las emisoras no creían en ella. Hoy le piden sus discos. |

Con esto, el título de la sección queda mejor así: **"Trayectoria que respalda cada show"**.

**Para conseguir testimonios reales:** mándale este mensaje por WhatsApp a 3 o 4 organizadores con los que ya hayas trabajado (alcaldías, discotecas, eventos):

> Hola [nombre], ¿cómo estás? Estoy actualizando mi página oficial y me encantaría poner unas palabras tuyas sobre el show que hicimos en [evento/municipio]. Con 2 o 3 líneas es suficiente, y si me autorizas pongo tu nombre y cargo. ¡Mil gracias por el apoyo! — Álvaro Ríos

Cuando lleguen las respuestas, se ponen en esta sección con el nombre real, el cargo y el evento (por ejemplo: "Coordinador de Cultura, Alcaldía de ___").

---

## 4. Botón "Descargar app oficial": hoy NO funciona

**Lo que probé:** el botón abre Play Store con la app `com.alvarorios.app` (el mismo ID que tiene la app en el código) y Play Store responde **"No se ha podido encontrar la URL solicitada"**. La app todavía no está publicada al público, así que quien hace clic llega a una página de error.

**Cambio mientras se publica la app:**
- Texto del botón: **Próximamente en Play Store**
- Link del botón: `https://wa.link/y2z89o` (así no se pierde al interesado), o quitarle el link.

**Cuando la app esté publicada:** volver a poner "Descargar app oficial" con el link
`https://play.google.com/store/apps/details?id=com.alvarorios.app`
y probarlo desde el celular.

---

## 5. Extra: descripción en Google (2 minutos)

Lo que Google muestra debajo del nombre hoy dice **"más de seis discos"**, pero son 8 álbumes.

En WordPress → Inicio → la caja de SEO (Yoast o Rank Math) → **Meta descripción**:

> Álvaro Ríos, el bachatero número 1 de Colombia. Cantautor de Pereira con más de 25 años de carrera y 8 álbumes. Contrata su show para fiestas, festivales y eventos privados.

---

## Orden recomendado
1. Botón de la app (hoy lleva a una página de error).
2. Quitar los testimonios de ejemplo y el título mal escrito.
3. Foto y textos de la pantalla de inicio.
4. Descripción para Google.
