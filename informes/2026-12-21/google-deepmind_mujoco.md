# google-deepmind/mujoco

_Se revisaron los cambios: 2 commits, 5 archivos._

EN UNA LÍNEA: MuJoCo añadió la opción de liberar memoria de imágenes en su visor web pasando datos vacíos y ajustó una prueba interna de texturas.

UTILIDAD: Baja

## Qué es
MuJoCo es un motor y simulador de física para robótica, biomecánica y desarrollo de inteligencia artificial aplicada al movimiento, desarrollado por Google DeepMind.

## Qué cambió
- **Liberación de texturas en la interfaz gráfica:** En la función `upload_image` de la interfaz web (modo sin pantalla o *headless*), ahora se puede borrar de la memoria una imagen previamente cargada si se le envía un paquete de datos vacío (como `b''` en Python). Al hacerlo, devuelve `0`.
- **Limpieza en el código interno (C++):** Se implementó una función (`DetachUserTexture`) que desvincula la textura del sistema de interfaz (Dear ImGui) y borra los punteros pendientes para evitar fallos de memoria.
- **Documentación:** Se agregaron explicaciones en la documentación y comentarios de Python sobre cómo destruir estas texturas pasando datos vacíos.
- **Pruebas internas:** En una prueba que lee archivos XML con texturas grandes, se cambió el tipo de textura integrada de degradado (`gradient`) a plana (`flat`).

## Cosas útiles
- La forma de usar la nueva función en Python para liberar memoria:
  ```python
  # Pasar datos vacíos (b'') elimina la textura y regresa 0
  tex_id = self.viewer.upload_image(tex_id=mi_id, img=b'', width=0, height=0, bpp=0)
  ```
- No incluye modelos de IA listos para usar ni APIs gratuitas en estos cambios.

## Avisos
- **Uso técnico:** Está orientado a entornos de simulación física y desarrollo de extensiones visuales con ImGui en C++ y Python.
- **Límites:** El cambio solo afecta al visor web y a la gestión de texturas gráficas dentro del simulador.
- **Costos y licencias:** El material no muestra cambios de licencia ni costos (el repositorio es de código abierto, *sin confirmar en este diff específico*).

## ¿Sirve para sus proyectos?
No. Sus proyectos están enfocados en aplicaciones web, automatizaciones y conectores a APIs de IA. MuJoCo es una herramienta especializada en física matemática y robótica, por lo que no aporta funciones prácticas para automatizar procesos ni para conectar modelos de lenguaje o APIs web.
