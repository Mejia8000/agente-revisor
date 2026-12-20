# google-deepmind/mujoco

_Se revisaron los cambios: 1 commits, 25 archivos._

EN UNA LÍNEA:
Unificación del archivo de configuración visual (.ini) entre el visor de MuJoCo en C++ y en Python.

UTILIDAD:
Baja

## Qué es
MuJoCo es un motor y simulador de física para robótica y animación (desarrollado por Google DeepMind). Incluye herramientas visuales llamadas "Studio" para ver y controlar simulaciones tanto en C++ como en Python.

## Qué cambió
- **Archivo de configuración único:** Tanto la versión de escritorio en C++ como la versión en Python (`studio_app`) ahora leen y guardan las preferencias exactamente con el mismo sistema.
- **Cambio de nombre del archivo:** La configuración predeterminada del usuario pasa de llamarse `~/.mujoco.ini` a `~/.mujoco_studio.ini`.
- **Nuevas opciones de línea de comandos y código:** Se añadieron los parámetros `--ini_path` y `--default_ini_path` (en C++ y en Python).
- **Desactivar guardado:** Si se pasa un texto vacío en `ini_path` (`""`), el programa no lee ni escribe nada en el disco.
- **Configuración de respaldo:** Si se define `default_ini_path`, sirve como plantilla de solo lectura en caso de que no exista el archivo de usuario o si se pulsa "Reset Config".
- **Datos compartidos:** Se guardan de forma idéntica la disposición de ventanas, paneles colapsables, el tema visual (claro, oscuro, clásico), el número de hilos de procesamiento y los paneles de complementos activos.

## Cosas útiles
- Parámetro para no dejar archivos residuales en pruebas o scripts automáticos: pasar `ini_path=''` al configurar `studio_app.Config` en Python.
- Posibilidad de definir configuraciones visuales predeterminadas fijas para equipos mediante un archivo base con `default_ini_path`.

## Avisos
- **Migración requerida:** Si ya usabas MuJoCo Studio y tenías una disposición de ventanas personalizada, debes renombrar manualmente `~/.mujoco.ini` a `~/.mujoco_studio.ini` para no perderla.
- **Riesgo / Límites:** Este cambio afecta únicamente a la interfaz gráfica y visor (GUI) de MuJoCo, no altera el motor físico ni los cálculos matemáticos.
- **Licencia:** MuJoCo es de código abierto bajo licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No. El cambio es un ajuste interno de la interfaz gráfica de un simulador de física (MuJoCo). No aporta conectores de APIs de inteligencia artificial, no añade modelos locales ni ofrece componentes para aplicaciones web o flujos de automatización habituales.
