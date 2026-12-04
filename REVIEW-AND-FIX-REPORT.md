# Informe de revisión y corrección: Matemática 1° medio (ADT)

Proceso: `ADT-REVIEW-AND-FIX-PLAN.md`. Insumos: el PDF (24 páginas), el libro completo (41 pantallas), sus reglas (`CLAUDE.md`) y la base de datos de ADT Studio. No había notas de revisiones anteriores.

## 1. Resumen

- **Pantallas:** las 41 se compararon con su página del PDF, en escritorio y en celular.
- **Hallazgos:** 131 (29 bloqueantes, 52 mayores, 50 menores). 107 corregidos, 4 en parte, 20 sin corregir. Otros aparecieron durante las correcciones y están en la sección 3.
- **Estado:** el libro se puede usar completo. Las actividades con clave y los quizzes se probaron con teclado, con una respuesta incorrecta y una correcta. **Problema abierto principal:** en 6 pantallas de respuesta abierta, el lector puede marcar "para revisar" respuestas válidas (sección 4).
- **Archivos:** 47 modificados y 14 imágenes nuevas, en la rama `reviews-and-fixes` (commit `061580d`).

## 2. Para revisión humana

- **Claves de respuesta** (pg008, pg011 a pg013, pg015 a pg017, pg019 a pg024): las calculé a partir del PDF. Conviene que un docente las confirme, sobre todo pg008 ejercicio 7 (área total, con π = 3,14) y pg021 (1 GB = 1.024 MB).
- **Respuestas aproximadas:** en los decimales periódicos se aceptan redondeos desde 2 cifras. Decidir si es suficiente.
- **Preguntas que aceptan cualquier texto:** las justificaciones, pg019 ejercicio 5 y pg023 ejercicio 4. El mensaje dice "¡Todo correcto!" aunque no se compruebe el contenido.
- **Cambio de tipo de actividad:** pg012 y pg020_sec001 pasaron de respuesta abierta a respuesta con clave. Siete pantallas con preguntas tienen ahora botón Enviar: pg007, pg011_sec001, pg013, pg014, pg017_sec001, pg021 y pg022_sec003.
- **Imágenes nuevas:** los 14 archivos `images/*_imx*.png`. Retocadas: el teléfono de pg013 y las muñecas de pg021.
- **Contenido movido:** pg017 (preguntas y Ejemplo 1) y los quizzes qz002 y qz003.
- **Textos redactados por mí:** "Responde en los recuadros", la instrucción 1 de pg011_sec002, la del diagrama en pg017, los rótulos de campos y las descripciones de imágenes.
- **Reimportación a ADT Studio:** no la probé. Cambié `assets/offline-preloader.js`, la copia de páginas y textos para uso sin conexión. Las reglas del libro piden no tocar `assets/`, pero sin ese cambio el libro mostraría el contenido anterior. Si ADT Studio lo rechaza, restaura ese archivo desde git.

## 3. Cambios realizados

Fuente: revisión propia, salvo el contraste y los niveles de título, que también estaban en la evaluación de ADT Studio. Cada fila modifica los archivos de las pantallas indicadas, además de los textos, el manifiesto y la copia sin conexión.

| Pantalla | Página PDF | Problema | Corrección | Gravedad |
| --- | --- | --- | --- | --- |
| Todo el libro | - | La barra de los decimales periódicos no se veía (2,6̄ aparecía como 2,6). | Fórmulas reescritas en un formato que el navegador dibuja. | bloqueante |
| Todo el libro | - | Fracciones diminutas, títulos del mismo tamaño que el texto, campos con borde casi invisible. | Fracciones y títulos más grandes; 257 campos con borde visible. | mayor |
| Todo el libro | - | 111 textos con poco contraste; niveles de título saltados. | Colores oscurecidos en el mismo tono; niveles y nombres de actividad corregidos. | mayor |
| Todo el libro | - | Claves que exigían un formato único (1,642857142857; "20 páginas"). | Se acepta fracción o decimal, coma o punto, con o sin unidad. Las justificaciones aceptan cualquier texto. | bloqueante |
| Todo el libro | - | 362 textos de lectura en voz alta con código de fórmulas. | Reescritos en palabras. | mayor |
| 14 pantallas de continuación | - | Sin título al inicio, o con un título que no correspondía. | Se repite el título del libro (lección, tema o "Actividades"). | mayor |
| 6 pantallas con sello | - | Sello "PDF exclusivo / Edupack Santillana". | Eliminado. | menor |
| Menú de contenidos | - | Títulos y niveles incoherentes. | Títulos del libro, en niveles unidad > tema > lección. | mayor |
| qz001 a qz004 | - | Se salían de la pantalla en celular. | Ajustados al ancho; la pregunta es ahora el título. | mayor |
| qz002, qz003 | - | Dentro de la lección siguiente. | Movidos al final de la lección que evalúan. | mayor |
| pg002_sec001, pg002_sec002 | 2 | Pedía nombre y curso dos veces, la segunda como ejercicio corregible. | Queda una sola vez y sin corrección. | mayor |
| pg005_sec001, pg006_sec001 | 5, 6 | Una fórmula aparecía como código; faltaba una nota al pie; puntos sobrantes. | Corregido. | bloqueante |
| pg008_sec002 | 8 | En 1c aparecía multiplicación en vez de división. Claves malas en 1c, 3f y 7. Figuras con texto sobrante. | Operador, claves y figuras corregidos; campos rotulados. | bloqueante |
| pg009_sec002 | 9 | 1.953/10 con barra inclinada. | Fracción como en el libro. | menor |
| pg011_sec001, pg011_sec002 | 11 | Faltaban los 12 números del Ejemplo 2. "Ubica en un diagrama" no se podía hacer en pantalla. | Números agregados; ahora se escribe N, Z o Q. | mayor |
| pg012_sec001, pg020_sec001 | 12, 20 | El lector rechazaba respuestas correctas como "5,78 km". | Ahora comparan con una clave. | bloqueante |
| pg013_sec001 | 13 | Faltaban la pantalla del teléfono, necesaria para responder, y la foto del dron. Suma desalineada. | Imágenes recortadas del PDF; suma alineada. | bloqueante |
| pg014_sec001 | 14 | El rótulo "Aprende" no estaba junto a su recuadro. | Movido. | mayor |
| pg015_sec002 | 15 | Claves malas en 1d, 1e, 1f y 3b. Barra mal puesta en 1e. Figuras con texto cortado. | Corregido. | bloqueante |
| pg016_sec001 | 16 | Datos del disco ilegibles en celular; imagen 5a cortada. | Datos como texto; imagen nueva. | mayor |
| pg017_sec001, pg017_sec002 | 17 | Las preguntas iban después del ejemplo, sin los datos. Código de fórmulas a la vista. | Orden del libro restablecido. | bloqueante |
| pg018_sec001 | 18 | Los pasos eran fotos cortadas del PDF. | Texto real visible. | bloqueante |
| pg019_sec001 | 19 | Claves malas en 1d, 1e, 1f, 3c, 3d y 3f. Etiquetas dobles en las figuras. | Corregido. | bloqueante |
| pg020_sec001 | 20 | Código de fórmulas en 7a-h; rótulos dobles en el televisor. | Corregido. | bloqueante |
| pg021_sec001 | 21 | La imagen repetía el texto y la tabla de la página. | Imagen nueva, solo con las muñecas. | mayor |
| pg022_sec001, pg022_sec003 | 22 | Claves malas en 1b, 1e, 3f, 3g y 3h. El código QR estaba junto a la nota de la calculadora. | Claves corregidas; QR junto al recurso web. | bloqueante |
| pg023_sec001 | 23 | Claves malas en 2a, 2e, 2g, 2h, 2i y 4a. | Corregidas; 4a-d aceptan cualquier respuesta. Romboide nuevo. | bloqueante |
| pg024_sec001 | 24 | Clave mala en 7b (decía 15; son 40). Texto repetido. Campos sin rótulo. | Corregido. | bloqueante |

## 4. Problemas sin corregir

**Filtro de texto del lector (mayor).** En las pantallas de respuesta abierta, el lector marca como "para revisar" respuestas válidas, por ejemplo "Usé fracciones equivalentes" o "Falso". Afecta a pg009_sec003, pg010_sec002, pg016_sec002, pg020_sec002, pg022_sec002 y pg024_sec002. Está en código compilado. La alternativa es pasarlas a `activity_fill_in_the_blank` sin clave, pero las reglas del libro piden conservar el tipo si la actividad no cambia.

| Pantalla | Gravedad | Situación |
| --- | --- | --- |
| Todas | menor | El lector pide un archivo de audio que no existe. Es código compilado y no afecta al estudiante. |
| Todas | menor | El enlace a Google Fonts lo pone el exportador en todas las páginas. Sin conexión se usa otra letra. |
| Carpeta del libro | menor | La carpeta "Matemática 1° medio-project" está dentro del libro. Hay que sacarla antes de empaquetar; no la moví porque es material de trabajo. |
| pg003_sec001 | menor | Logo y sello dibujados con CSS en los créditos. Solo apariencia. |
| pg004_sec001 | menor | Las etiquetas se leen debajo de cada imagen. Solo apariencia. |
| pg005_sec001 | menor | La foto de cada unidad del índice quedó en tres partes, con una tarjeta blanca vacía. Solo apariencia. |
| pg005_sec001 | menor | Los números de página son los del libro impreso, como en el PDF. |
| pg008_sec001 | menor | La misma foto aparece en dos pantallas seguidas, porque en el libro ocupa dos páginas. |
| pg010_sec001 | menor | Las etiquetas del diagrama del universo aparecen como lista debajo. El contenido está completo. |
| pg010_sec002 | menor | El botón Enviar flota sobre el texto al desplazarse. Es código compilado. |
| pg014_sec001 | menor | Guion corto en lugar de signo menos. Solo apariencia. |
| pg015_sec001 | menor | El recuadro verde de ayuda quedó en la pantalla anterior a los ejercicios. |
| pg015_sec002 | menor | Guion corto en lugar de signo menos. Solo apariencia. |
| pg016_sec002 | menor | Actividad de grupo con un recuadro para anotar. Se entiende y se puede usar. |
| pg020_sec001 | menor | La estrategia de dibujo se hace en papel; en pantalla se escribe el resultado. |
| pg020_sec001 | menor | El botón Enviar flota sobre el texto al desplazarse. Es código compilado. |
| pg022_sec003 | mayor | El recuadro "Recurso Web" sigue en Síntesis. Ahora la dirección es texto visible, pero no un enlace: no comprobé que el sitio funcione. |
| pg022_sec003 | menor | Las páginas citadas son las del libro impreso, como en el PDF. |
| Todas | mayor (en parte) | Corregido salvo los roles de los 4 quizzes, que añade el lector. |
| pg017_sec002 | mayor (en parte) | Instrucción aclarada. "Explica tu procedimiento" sigue en un recuadro aparte. |
| pg019_sec001 | menor (en parte) | Instrucción corregida. El proyecto en grupo (infografía, hojas) se hace en papel. |
| pg022_sec001 | menor (en parte) | Sello eliminado. Queda un guion corto en "D = -1,5". |

## 5. Observaciones de ADT Studio

| Observación | Decisión |
| --- | --- |
| Evaluación de accesibilidad: contraste, niveles de título, roles y bloques laterales (58 avisos) | Corregido. Una nueva pasada solo muestra los roles de los quizzes. |
| Revisión visual: fórmulas como código | La mayoría ya estaba resuelta al exportar; corregí los restos. |
| Revisión visual: índice sin puntos guía ni números alineados (pg005, pg006) | Ya estaba resuelto. |
| Revisión visual: texto duplicado (pg008, pg011, pg023, pg024) | Solo quedaba en pg024; corregido. |
| Revisión visual: figuras con etiquetas repetidas (pg019) | Corregido. |
| Revisión visual: tamaño, franjas o disposición distintos del impreso (pg001, pg002, pg007, pg021, pg022) | Títulos agrandados. El resto es solo apariencia. |

## 6. Textos que necesitan audio nuevo

El libro no trae audio. Si se genera, se usarán estos textos.

**Textos nuevos (39):** `pg006_x001`, `pg008_x001`, `pg009_x001`, `pg009_x002`, `pg012_x001`, `pg016_x001`, `pg017_x001`, `pg020_x001`, `pg024_x001`, `pg024_lb001`, `pg024_lb002`, `pg024_lb003`, `pg024_lb004`, `pg024_lb005`, `pg024_lb006`, `pg024_lb007`, `pg024_lb008`, `pg024_lb009`, `pg024_lb010`, `pg008_lb001`, `pg008_lb002`, `pg008_lb003`, `pg008_lb004`, `pg008_lb005`, `pg008_lb006`, `pg023_lb001`, `pg023_lb002`, `pg023_lb003`, `pg023_lb004`, `pg023_lb005`, `pg023_lb006`, `pg012_x002`, `pg011_x001`, `pg010_x001`, `pg011_x002`, `pg014_x001`, `pg015_x001`, `pg018_x001`, `pg005_x001`

**Redacción cambiada (61):** `pg002_n0005`, `pg006_n0007`, `pg006_n0077`, `pg008_n0024`, `pg008_n0033`, `pg009_n0054`, `pg011_n0008`, `pg011_n0010`, `pg011_n0013`, `pg011_n0020`, `pg011_n0021`, `pg011_n0024`, `pg011_n0027`, `pg015_n0022`, `pg017_n0021`, `pg017_n0025`, `pg017_n0046`, `pg019_n0005`, `pg019_n0075`, `pg019_n0078`, `pg019_n0081`, `pg019_n0084`, `pg019_n0087`, `pg020_n0018`, `pg020_n0021`, `pg020_n0024`, `pg020_n0027`, `pg020_n0030`, `pg020_n0033`, `pg020_n0036`, `pg020_n0039`, `pg021_n0066`, `pg022_n0004`, `pg023_n0005`, `pg006_n0007_easy_read`, `pg006_n0077_easy_read`, `pg008_n0024_easy_read`, `pg008_n0033_easy_read`, `pg009_n0054_easy_read`, `pg011_n0008_easy_read`, `pg011_n0010_easy_read`, `pg011_n0020_easy_read`, `pg011_n0021_easy_read`, `pg011_n0027_easy_read`, `pg017_n0021_easy_read`, `pg017_n0025_easy_read`, `pg017_n0046_easy_read`, `pg019_n0075_easy_read`, `pg019_n0078_easy_read`, `pg020_n0018_easy_read`, `pg020_n0021_easy_read`, `pg020_n0024_easy_read`, `pg020_n0027_easy_read`, `pg020_n0030_easy_read`, `pg020_n0033_easy_read`, `pg020_n0036_easy_read`, `pg020_n0039_easy_read`, `pg021_n0066_easy_read`, `pg022_n0004_easy_read`, `pg023_n0005_easy_read`, `pg023_n0014_easy_read`

**Solo cambió el texto de lectura en voz alta (328):** `pg005_n0090`, `pg008_n0029`, `pg008_n0031`, `pg008_n0035`, `pg008_n0040`, `pg008_n0044`, `pg008_n0049`, `pg008_n0051`, `pg008_n0053`, `pg008_n0055`, `pg008_n0057`, `pg008_n0059`, `pg008_n0064`, `pg008_n0066`, `pg008_n0071`, `pg008_n0073`, `pg008_n0075`, `pg008_n0077`, `pg008_n0082`, `pg008_n0084`, `pg008_n0086`, `pg010_n0010`, `pg010_n0030`, `pg010_n0037`, `pg010_n0038`, `pg010_n0039`, `pg010_n0049`, `pg010_n0052`, `pg010_n0054`, `pg011_n0030`, `pg011_n0031`, `pg011_n0033`, `pg011_n0036`, `pg011_n0037`, `pg011_n0045`, `pg011_n0046`, `pg011_n0047`, `pg011_n0048`, `pg011_n0052`, `pg011_n0053`, `pg011_n0054`, `pg011_n0055`, `pg012_n0041`, `pg012_n0044`, `pg012_n0047`, `pg012_n0050`, `pg012_n0081`, `pg014_n0009`, `pg014_n0013`, `pg014_n0015`, `pg014_n0024`, `pg014_n0025`, `pg014_n0027`, `pg014_n0029`, `pg014_n0037`, `pg014_n0040`, `pg014_n0043`, `pg014_n0045`, `pg015_n0006`, `pg015_n0009`, `pg015_n0011`, `pg015_n0026`, `pg015_n0027`, `pg015_n0028`, `pg015_n0029`, `pg015_n0030`, `pg015_n0031`, `pg015_n0066`, `pg015_n0067`, `pg016_n0056`, `pg017_n0008`, `pg017_n0015`, `pg017_n0020`, `pg017_n0038`, `pg017_n0045`, `pg018_n0006`, `pg018_n0011`, `pg018_n0012`, `pg018_n0013`, `pg018_n0014`, `pg018_n0016`, `pg018_n0027`, `pg018_n0029`, `pg018_n0033`, `pg018_n0035`, `pg018_n0036`, `pg018_n0037`, `pg018_n0039`, `pg018_n0047`, `pg018_n0048`, `pg018_n0052`, `pg018_n0054`, `pg019_n0012`, `pg019_n0015`, `pg019_n0018`, `pg019_n0021`, `pg019_n0024`, `pg019_n0027`, `pg019_n0066`, `pg019_n0067`, `pg020_n0046`, `pg020_n0054`, `pg020_n0086`, `pg020_n0089`, `pg020_n0092`, `pg020_n0095`, `pg020_n0098`, `pg021_n0058`, `pg021_n0060`, `pg021_n0062`, `pg021_n0064`, `pg021_n0068`, `pg021_n0070`, `pg021_n0072`, `pg021_n0074`, `pg021_n0076`, `pg021_n0078`, `pg021_n0080`, `pg021_n0082`, `pg022_n0008`, `pg022_n0009`, `pg022_n0010`, `pg022_n0011`, `pg022_n0012`, `pg022_n0013`, `pg022_n0026`, `pg022_n0027`, `pg022_n0029`, `pg022_n0030`, `pg022_n0031`, `pg022_n0032`, `pg022_n0033`, `pg022_n0034`, `pg022_n0035`, `pg022_n0036`, `pg022_n0049`, `pg023_n0014`, `pg023_n0020`, `pg023_n0026`, `pg023_n0029`, `pg023_n0032`, `pg023_n0035`, `pg023_n0038`, `pg023_n0044`, `pg023_n0047`, `pg023_n0050`, `pg023_n0096`, `pg023_n0112`, `pg023_n0113`, `pg023_n0114`, `pg023_n0115`, `pg023_n0120`, `pg023_n0121`, `pg023_n0122`, `pg023_n0123`, `pg024_n0035`, `pg024_n0057`, `pg005_n0090_easy_read`, `pg008_n0029_easy_read`, `pg008_n0031_easy_read`, `pg008_n0035_easy_read`, `pg008_n0040_easy_read`, `pg008_n0044_easy_read`, `pg008_n0049_easy_read`, `pg008_n0051_easy_read`, `pg008_n0053_easy_read`, `pg008_n0055_easy_read`, `pg008_n0057_easy_read`, `pg008_n0059_easy_read`, `pg008_n0064_easy_read`, `pg008_n0066_easy_read`, `pg008_n0071_easy_read`, `pg008_n0073_easy_read`, `pg008_n0075_easy_read`, `pg008_n0077_easy_read`, `pg008_n0082_easy_read`, `pg008_n0084_easy_read`, `pg008_n0086_easy_read`, `pg010_n0010_easy_read`, `pg010_n0030_easy_read`, `pg010_n0037_easy_read`, `pg010_n0038_easy_read`, `pg010_n0039_easy_read`, `pg010_n0049_easy_read`, `pg010_n0052_easy_read`, `pg010_n0054_easy_read`, `pg011_n0030_easy_read`, `pg011_n0031_easy_read`, `pg011_n0033_easy_read`, `pg011_n0036_easy_read`, `pg011_n0037_easy_read`, `pg011_n0045_easy_read`, `pg011_n0046_easy_read`, `pg011_n0047_easy_read`, `pg011_n0048_easy_read`, `pg011_n0052_easy_read`, `pg011_n0053_easy_read`, `pg011_n0054_easy_read`, `pg011_n0055_easy_read`, `pg012_n0041_easy_read`, `pg012_n0044_easy_read`, `pg012_n0047_easy_read`, `pg012_n0050_easy_read`, `pg012_n0081_easy_read`, `pg014_n0009_easy_read`, `pg014_n0013_easy_read`, `pg014_n0015_easy_read`, `pg014_n0024_easy_read`, `pg014_n0025_easy_read`, `pg014_n0027_easy_read`, `pg014_n0029_easy_read`, `pg014_n0031_easy_read`, `pg014_n0032_easy_read`, `pg014_n0037_easy_read`, `pg014_n0040_easy_read`, `pg014_n0043_easy_read`, `pg014_n0045_easy_read`, `pg015_n0006_easy_read`, `pg015_n0009_easy_read`, `pg015_n0011_easy_read`, `pg015_n0026_easy_read`, `pg015_n0027_easy_read`, `pg015_n0028_easy_read`, `pg015_n0029_easy_read`, `pg015_n0030_easy_read`, `pg015_n0031_easy_read`, `pg015_n0045_easy_read`, `pg015_n0046_easy_read`, `pg015_n0047_easy_read`, `pg015_n0048_easy_read`, `pg015_n0066_easy_read`, `pg015_n0067_easy_read`, `pg015_n0069_easy_read`, `pg015_n0070_easy_read`, `pg015_n0071_easy_read`, `pg015_n0072_easy_read`, `pg015_n0073_easy_read`, `pg015_n0074_easy_read`, `pg015_n0075_easy_read`, `pg015_n0076_easy_read`, `pg016_n0056_easy_read`, `pg017_n0008_easy_read`, `pg017_n0015_easy_read`, `pg017_n0020_easy_read`, `pg017_n0038_easy_read`, `pg017_n0045_easy_read`, `pg018_n0006_easy_read`, `pg018_n0007_easy_read`, `pg018_n0011_easy_read`, `pg018_n0012_easy_read`, `pg018_n0013_easy_read`, `pg018_n0014_easy_read`, `pg018_n0016_easy_read`, `pg018_n0027_easy_read`, `pg018_n0029_easy_read`, `pg018_n0033_easy_read`, `pg018_n0035_easy_read`, `pg018_n0036_easy_read`, `pg018_n0037_easy_read`, `pg018_n0039_easy_read`, `pg018_n0047_easy_read`, `pg018_n0048_easy_read`, `pg018_n0052_easy_read`, `pg018_n0054_easy_read`, `pg019_n0012_easy_read`, `pg019_n0015_easy_read`, `pg019_n0018_easy_read`, `pg019_n0021_easy_read`, `pg019_n0024_easy_read`, `pg019_n0027_easy_read`, `pg019_n0066_easy_read`, `pg019_n0067_easy_read`, `pg020_n0046_easy_read`, `pg020_n0054_easy_read`, `pg020_n0086_easy_read`, `pg020_n0089_easy_read`, `pg020_n0092_easy_read`, `pg020_n0095_easy_read`, `pg020_n0098_easy_read`, `pg021_n0058_easy_read`, `pg021_n0060_easy_read`, `pg021_n0062_easy_read`, `pg021_n0064_easy_read`, `pg021_n0068_easy_read`, `pg021_n0070_easy_read`, `pg021_n0072_easy_read`, `pg021_n0074_easy_read`, `pg021_n0076_easy_read`, `pg021_n0078_easy_read`, `pg021_n0080_easy_read`, `pg021_n0082_easy_read`, `pg022_n0008_easy_read`, `pg022_n0009_easy_read`, `pg022_n0010_easy_read`, `pg022_n0011_easy_read`, `pg022_n0012_easy_read`, `pg022_n0013_easy_read`, `pg022_n0026_easy_read`, `pg022_n0027_easy_read`, `pg022_n0029_easy_read`, `pg022_n0030_easy_read`, `pg022_n0031_easy_read`, `pg022_n0032_easy_read`, `pg022_n0033_easy_read`, `pg022_n0034_easy_read`, `pg022_n0035_easy_read`, `pg022_n0036_easy_read`, `pg022_n0049_easy_read`, `pg023_n0020_easy_read`, `pg023_n0026_easy_read`, `pg023_n0029_easy_read`, `pg023_n0032_easy_read`, `pg023_n0035_easy_read`, `pg023_n0038_easy_read`, `pg023_n0044_easy_read`, `pg023_n0047_easy_read`, `pg023_n0050_easy_read`, `pg023_n0096_easy_read`, `pg023_n0112_easy_read`, `pg023_n0113_easy_read`, `pg023_n0114_easy_read`, `pg023_n0115_easy_read`, `pg023_n0120_easy_read`, `pg023_n0121_easy_read`, `pg023_n0122_easy_read`, `pg023_n0123_easy_read`, `pg024_n0035_easy_read`, `pg024_n0057_easy_read`

## 7. No comprobado

- Reimportación en ADT Studio y funcionamiento dentro de una plataforma de cursos (SCORM).
- Lectores de pantalla reales y uso por estudiantes.
- El sitio web del recurso de pg022.
- Los textos de lectura fácil, uno por uno.
- Si nombre y curso (pg002_sec002) quedan guardados al cambiar de pantalla.
- Los textos de lectura en voz alta: los convertí con un programa y revisé una muestra.
