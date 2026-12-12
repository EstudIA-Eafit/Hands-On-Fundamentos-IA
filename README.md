# Laboratorios · Fundamentos de IA

Laboratorios web interactivos del curso. Cada alumno los recorre desde su propio dispositivo, con Gemini o ChatGPT abiertos en otra pestaña.

Es un sitio estático, sin frameworks, sin build y sin backend. No se conecta a ninguna IA. Las respuestas se guardan solo en el navegador de cada alumno (`localStorage`).

## Estructura

```
index.html                    Página de inicio con el menú de laboratorios
sesion-1/index.html           Sesión 1: Pide bien y verifica (4 pasos, 50 min)
sesion-2/index.html           Sesión 2: laboratorio individual (30 min) y reto en parejas (40 min)
sesion-3/index.html           Sesión 3: verificar afirmaciones, individual (30 min) y en parejas (40 min)
sesion-4/index.html           Sesión 4: datos, trato justo y decisiones revisables, individual (35 min) y en parejas (45 min)
sesion-5/index.html           Sesión 5: flujos de productividad con revisión humana, individual (35 min) y en parejas (45 min)
sesion-6/index.html           Sesión 6: crear imágenes, audio y video con IA, individual (35 min) y en parejas (45 min)
sesion-7/index.html           Sesión 7: crear un asistente con fuente controlada, individual (35 min) y en parejas (45 min)
sesion-8/index.html           Sesión 8: mi primera solución de IA para un negocio, individual (30 min) y en parejas (45 min y 25 min)
.github/workflows/pages.yml   Despliegue automático en GitHub Pages
```

Cada laboratorio es un solo archivo, con su HTML, CSS y JavaScript propios.

## Publicar en GitHub Pages

El despliegue lo hace GitHub Actions con el flujo `.github/workflows/pages.yml`.

1. Solo la primera vez: en GitHub, abre el repositorio, entra a **Settings > Pages** y en **Build and deployment** elige **Source: GitHub Actions**.
2. Sube los archivos a la rama `main`:
   ```
   git add index.html sesion-1 sesion-2 README.md .github
   git commit -m "Laboratorios del curso"
   git push origin main
   ```
3. Abre la pestaña **Actions** y espera a que termine "Publicar en GitHub Pages" (uno o dos minutos). La dirección queda en el resumen de la ejecución y en **Settings > Pages**, con la forma `https://usuario.github.io/repositorio/`.

El flujo publica todo el repositorio menos los archivos y carpetas ocultos (los que empiezan por punto) y este README. También se puede lanzar a mano desde **Actions > Publicar en GitHub Pages > Run workflow**.

Direcciones para compartir (un código QR en la primera diapositiva funciona bien):

- Menú: `https://usuario.github.io/repositorio/`
- Sesión 1: `https://usuario.github.io/repositorio/sesion-1/`
- Sesión 2, portada: `https://usuario.github.io/repositorio/sesion-2/`
- Sesión 2, laboratorio individual: `https://usuario.github.io/repositorio/sesion-2/#laboratorio`
- Sesión 2, reto en parejas: `https://usuario.github.io/repositorio/sesion-2/#reto`
- Sesión 3, portada: `https://usuario.github.io/repositorio/sesion-3/`
- Sesión 3, laboratorio 1 (individual): `https://usuario.github.io/repositorio/sesion-3/#laboratorio-1`
- Sesión 3, laboratorio 2 (en parejas): `https://usuario.github.io/repositorio/sesion-3/#laboratorio-2`
- Sesión 4, portada: `https://usuario.github.io/repositorio/sesion-4/`
- Sesión 4, laboratorio 1 (individual): `https://usuario.github.io/repositorio/sesion-4/#laboratorio-1`
- Sesión 4, laboratorio 2 (en parejas): `https://usuario.github.io/repositorio/sesion-4/#laboratorio-2`
- Sesión 5, portada: `https://usuario.github.io/repositorio/sesion-5/`
- Sesión 5, laboratorio 1 (individual): `https://usuario.github.io/repositorio/sesion-5/#laboratorio-1`
- Sesión 5, laboratorio 2 (en parejas): `https://usuario.github.io/repositorio/sesion-5/#laboratorio-2`
- Sesión 6, portada: `https://usuario.github.io/repositorio/sesion-6/`
- Sesión 6, laboratorio 1 (individual): `https://usuario.github.io/repositorio/sesion-6/#laboratorio-1`
- Sesión 6, laboratorio 2 (en parejas): `https://usuario.github.io/repositorio/sesion-6/#laboratorio-2`
- Sesión 7, portada: `https://usuario.github.io/repositorio/sesion-7/`
- Sesión 7, laboratorio 1 (individual): `https://usuario.github.io/repositorio/sesion-7/#laboratorio-1`
- Sesión 7, laboratorio 2 (en parejas): `https://usuario.github.io/repositorio/sesion-7/#laboratorio-2`
- Sesión 8, portada: `https://usuario.github.io/repositorio/sesion-8/`
- Sesión 8, laboratorio 1 (individual): `https://usuario.github.io/repositorio/sesion-8/#laboratorio-1`
- Sesión 8, laboratorio 2 (en parejas): `https://usuario.github.io/repositorio/sesion-8/#laboratorio-2`
- Sesión 8, laboratorio 3 (en parejas, continuación del 2): `https://usuario.github.io/repositorio/sesion-8/#laboratorio-3`

Los enlaces `#laboratorio` y `#reto` (sesión 2) y `#laboratorio-1` y `#laboratorio-2` (sesiones 3 a 8) abren cada parte en el paso donde iba el alumno (o en el primero, si no ha empezado). Para el reto, pega el enlace en el chat de Zoom antes de abrir las salas.

Cada cambio que subas a `main` se publica solo.

## Agregar un laboratorio

1. Crea una carpeta nueva, por ejemplo `sesion-2`, con su propio `index.html`. Lo más fácil es copiar `sesion-1/index.html` y cambiar el contenido.
2. En el laboratorio nuevo, cambia el valor de `CLAVE` (al comienzo del `<script>`) por uno distinto, por ejemplo `laboratorio-ia-sesion-2`. Si dos laboratorios comparten la clave, se pisan las respuestas.
3. En el `index.html` de la raíz, copia el bloque `<li class="lab">` y ajusta la sesión, el título, la descripción, el enlace y `data-clave` (la misma clave del paso 2). El archivo tiene un comentario que marca el lugar.

## Probar antes de la clase

Abre `index.html` con doble clic o entra a la dirección publicada. Enlaces directos a los pasos de la sesión 1: `sesion-1/index.html#preparar`, `#caso-guiado`, `#tu-caso`, `#resumen`. En la sesión 2: `sesion-2/index.html#laboratorio-1` a `#laboratorio-3` y `#reto-1` a `#reto-5`. En la sesión 3: `sesion-3/index.html#laboratorio-1-paso-1` a `#laboratorio-1-paso-3` y `#laboratorio-2-paso-1` a `#laboratorio-2-paso-5`. En la sesión 4: `sesion-4/index.html#laboratorio-1-paso-1` a `#laboratorio-1-paso-4` y `#laboratorio-2-paso-1` a `#laboratorio-2-paso-7`. En la sesión 5: `sesion-5/index.html#laboratorio-1-paso-1` a `#laboratorio-1-paso-5` y `#laboratorio-2-paso-1` a `#laboratorio-2-paso-7`. En la sesión 6: `sesion-6/index.html#laboratorio-1-paso-1` a `#laboratorio-1-paso-5` y `#laboratorio-2-paso-1` a `#laboratorio-2-paso-7`. En la sesión 7: `sesion-7/index.html#laboratorio-1-paso-1` a `#laboratorio-1-paso-4` y `#laboratorio-2-paso-1` a `#laboratorio-2-paso-5`. En la sesión 8: `sesion-8/index.html#laboratorio-1-paso-1` a `#laboratorio-1-paso-5`, `#laboratorio-2-paso-1` a `#laboratorio-2-paso-7` y `#laboratorio-3-paso-1` a `#laboratorio-3-paso-4`.

Para empezar de cero en un dispositivo, usa el enlace "Borrar mis respuestas" al final del laboratorio.

## Cambiar el contenido de la sesión 8

Todo está en `sesion-8/index.html`, en el objeto `DATOS` al comienzo del bloque `<script>`: la guía para crear el Proyecto en ChatGPT (`guia`), los siete campos de la plantilla (`plantilla`), el flujo, las listas de verificación (`checksCliente`, `checksPub`, `checksV2`), el pedido de la publicación, lo que ya viene escrito en el laboratorio 1 (`l1`) y los cuatro negocios (`negocios`): Sazón Casero (laboratorio 1), Respira, Páginas y Hoja Verde (laboratorio 2). Cada negocio tiene sus dos servicios, dónde inscribirse, el cambio de la v2 y quién la emitió, las cuatro pruebas con su respuesta esperada (y la de la v2 cuando cambia), la consulta de cliente, la falla preparada y la pregunta mixta. Las fuentes v1 y v2 completas, la instrucción versión 1 y las respuestas esperadas con la v2 se arman desde esos datos. Las respuestas esperadas solo se muestran después de pegar una respuesta. Lo que aparece como del asistente está rotulado como "Respuesta simulada para el ejercicio". Todos los negocios son ficticios.

El laboratorio 3 (`l3`) usa el negocio del laboratorio 2 y su información vigente: la v2 si completaron el paso 6, o la que indiquen al responder si ya actualizaron el asistente. Ahí están el pedido del guion y su lista de verificación, los límites del cronómetro, la plantilla de la instrucción para la imagen, el rótulo del afiche, los colores de fondo, la guía resumida de Google Vids, el rótulo del video y las piezas de la tabla de coherencia. La descripción corta y las sugerencias de colores de cada negocio están en `promo`. El texto del afiche se arma con la información vigente. La imagen cargada no sale del navegador ni se guarda.

## Cambiar el contenido de la sesión 7

Todo está en `sesion-7/index.html`, en el objeto `DATOS` al comienzo del bloque `<script>`: la guía para crear el Proyecto en ChatGPT (`guia`), el caso de La Espiga con su información oficial, su ficha, sugerencias y consultas (`l1`), y los tres negocios del laboratorio 2 (`l2.casos`) con su información oficial v1 y v2, las cinco pruebas con su respuesta esperada, la falla preparada, la pregunta en conflicto y la no afectada. Las respuestas esperadas solo se muestran después de pegar una respuesta. Las fallas preparadas aparecen rotuladas como "Respuesta simulada para el ejercicio". Todos los negocios y las personas son ficticios.

## Cambiar el contenido de la sesión 6

Todo está en `sesion-6/index.html`, en el objeto `DATOS` al comienzo del bloque `<script>`: la ficha del taller, las reglas de juego, las sugerencias del constructor de imagen y de las ediciones, la instrucción y la lista de revisión de la prueba del paso 3 (`prueba`), el texto del afiche, los ejemplos de texto alternativo, la instrucción y el guion base del audio, el ejemplo de escenas, la lista "Antes de empezar", la guía de Google Vids (`guiaVids`) y los problemas frecuentes (`vidsFallas`), los datos de la revisión y el dilema. La herramienta de afiche trabaja con un `canvas` en el navegador: la imagen que carga el alumno no se guarda ni se sube. Necesita computador con Chrome para Google Vids.

## Cambiar el contenido de la sesión 5

Todo está en `sesion-5/index.html`, en el objeto `DATOS` al comienzo del bloque `<script>`: las reglas del caso, los temas y tipos, las ocho tarjetas con su clasificación de referencia, las pruebas de contraste, los dos resúmenes simulados, el flujo de referencia, los elementos de la instrucción y la referencia de recuentos. Todo lo que aparece como respuesta de la IA es simulado y está rotulado como "Respuesta simulada para el ejercicio".

## Cambiar el contenido de la sesión 4

Todo está en `sesion-4/index.html`, en el objeto `DATOS` al comienzo del bloque `<script>`: el caso de La Espiga con su tabla, los 16 campos del formulario y su clave, el reto de Doña Rosa, las justificaciones de la IA con su clave, y los dos casos del laboratorio 2 (tablas, requisitos, datos necesarios, instrucción descuidada, reclamo y referencia). Las tablas, los textos que se copian y las claves se arman desde ahí. Todos los casos y las personas son ficticios.

## Cambiar el contenido de la sesión 3

Todo está en `sesion-3/index.html`, en el objeto `DATOS` al comienzo del bloque `<script>`: el expediente (documentos, apartados, fechas, vigencia y alcance), la pregunta que se copia, la respuesta preparada, la clave de las 11 afirmaciones y los temas del laboratorio 2. Las tarjetas del expediente, el texto que se copia y la clave se arman desde ahí, así que basta con editar un solo lugar.

## Cambiar el contenido de la sesión 2

Todo está en `sesion-2/index.html`. La petición vaga, las cinco partes, la instrucción del reto, los criterios y los tres caminos están al comienzo del bloque `<script>`, en `PETICION_VAGA`, `PARTES`, `INSTRUCCION_RETO`, `CRITERIOS` y `CAMINOS`. El límite de palabras del criterio 1 es `LIMITE`. El contador separa por espacios y saltos de línea, y no cuenta líneas vacías ni signos sueltos (viñetas, guiones o emojis sin letras ni números).

## Cambiar el contenido de la sesión 1

Todo está en `sesion-1/index.html`. Las frases del caso guiado, los errores, las ideas de arranque y las sugerencias de criterios están al comienzo del bloque `<script>`, en las listas `FRASES`, `IDEAS` y `SUGERENCIAS`. Los colores están al comienzo del bloque `<style>`, en `:root` (tema claro) y en `@media (prefers-color-scheme: dark)` (tema oscuro). La página de inicio usa los mismos colores; si los cambias, cámbialos en los dos archivos.
