# google/fonts

_Se revisaron los cambios: 250 commits, 300 archivos._

EN UNA LÍNEA: El repositorio google/fonts cambió las direcciones de origen y los metadatos de muchas fuentes gratuitas para que apunten a copias bajo la organización googlefonts en GitHub.

UTILIDAD: media

## Qué es
Es el repositorio público de Google Fonts en GitHub. Contiene archivos de fuentes tipográficas gratuitas y un rastreador público de problemas para todo lo relacionado con Google Fonts. Tiene más de 20 000 estrellas.

## Qué cambió
Hechos (lo que muestra el material):
- En 250 commits recientes, se modificaron los archivos de información (METADATA.pb y upstream_info.md) de decenas de familias tipográficas, por ejemplo Abhaya Libre, Aboreto, Adamina, Afacad, Alegreya, Albert Sans, Anek, Barlow, Bitter, Blaka, Bodoni Moda, Borel y muchas más.
- En esos archivos, la dirección del repositorio original (por ejemplo de mooniak, domija, silnrsi, cyrealtype, Dicotype) se cambió por una copia bajo la organización googlefonts en GitHub (por ejemplo googlefonts/abhaya-libre-font, googlefonts/Aboreto, googlefonts/font-akatab).
- Se registró que se hicieron copias (forks) de los repositorios originales a la organización googlefonts, manteniendo la misma versión guardada (commit) y los mismos archivos.
- Algunas entradas documentan problemas: versiones guardadas que ya no existen en el repositorio original porque su historial fue sobrescrito, archivos de configuración que faltan, o archivos de fuente que no coinciden exactamente con el origen.
- Se mencionan modelos de lenguaje (Claude Opus 5.5, Claude Opus 4.6, Claude Opus 4.7, Claude Opus 4.8) que hicieron investigaciones o correcciones en fechas de 2026.

Suposiciones (sin confirmar):
- Que las copias bajo googlefonts son oficiales de Google o están mantenidas por el equipo de Google Fonts.
- Que los cambios fueron realizados por los modelos de lenguaje mencionados.
- Que las fechas de 2026 mostradas en el material son reales.

## Cosas útiles
- Fuentes tipográficas gratuitas con licencia libre OFL para usar en sitios web y aplicaciones.
- Archivos de información que documentan el origen de cada fuente (dirección, versión guardada, archivos).
- Algunos archivos de configuración (config.yaml, builder.yaml) que sirven como ejemplo para compilar fuentes con herramientas como gftools-builder.
- No hay interfaces de programación (API), modelos de IA ni ejemplos de código para conectores en este material.

## Avisos
- Licencia: las fuentes usan generalmente la licencia libre OFL (SIL Open Font License), pero cada familia trae su propio archivo de licencia (OFL.txt).
- Requisitos: para compilar algunas fuentes desde el origen se necesitan herramientas como gftools-builder y archivos de diseño (.glyphs, .ufo, .designspace).
- Límites: este repositorio no es una API ni provee conectores para IA; solo entrega archivos de fuente y metadatos.
- Riesgos: algunas entradas indican que la versión guardada ya no existe en el repositorio original o que el archivo de fuente no coincide exactamente. Eso puede causar problemas si se intenta reconstruir una fuente desde esa versión.
- Costos: no se mencionan costos; las fuentes son gratuitas.

## ¿Sirve para sus proyectos?
Sí, con límite. Sirve para proyectos personales y apps web que necesiten fuentes tipográficas gratuitas y de código abierto, por ejemplo para incrustar fuentes en sitios web o automatizaciones de diseño. No sirve directamente para conectores a APIs de IA ni para modelos propios, porque este material no contiene modelos de IA ni endpoints de API.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
