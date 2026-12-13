# google-deepmind/mujoco

_Se revisaron los cambios: 7 commits, 52 archivos._

EN UNA LÍNEA: MuJoCo renovó su sistema de cálculo de colisiones complejas (SDF), mejoró el manejo de enlaces web en su visor remoto y añadió guías de usabilidad para interfaces.

UTILIDAD: Baja

## Qué es
Es un motor de simulación de física avanzada de código abierto (desarrollado por Google DeepMind). Se utiliza principalmente en robótica, biomecánica y para entrenar modelos de inteligencia artificial mediante aprendizaje por refuerzo en entornos físicos simulados.

## Qué cambió
* **Nuevo algoritmo de colisiones SDF:** Se unificó la detección de colisiones para geometrías complejas (campos de distancia con signo o SDF) en C y en MuJoCo Warp. Ahora usa un sistema de sembrado de superficie y pulido local.
* **Opciones obsoletas y ajustes:** El parámetro `sdf_initpoints` queda obsoleto y el simulador lo ignora (ahora usa el límite estándar del motor). El parámetro `sdf_iterations` ahora regula el pulido local (limitado internamente a 3, y con 0 se desactiva).
* **Limpieza de código:** Se eliminó el componente visualizador antiguo de trayectorias SDF (`SdfVisualizer`) en varios complementos de prueba (engranajes, tuercas, tornillos).
* **Mejoras en el visor remoto (Studio Web):** Los enlaces web (`TextLinkOpenURL`) en la interfaz gráfica remota ahora se abren correctamente en el navegador del usuario.
* **Estabilidad en la interfaz gráfica:** Si ocurre un error de ejecución en la simulación, ya no rompe indebidamente el contexto visual de la interfaz (Dear ImGui).
* **Guías de diseño:** Se añadió una sección de pautas de usabilidad e interacción (basadas en Nielsen Norman Group) para desarrolladores que construyan interfaces dentro del simulador.

## Cosas útiles
* **Guía de diseño de interfaces:** El archivo `doc/skills/gui/SKILL.md` contiene una lista clara de reglas prácticas de experiencia de usuario (heurísticas, tiempos de respuesta, ergonomía para pantallas táctiles) que se puede consultar libremente como referencia de diseño para aplicaciones web o de escritorio.
* **Herramienta gratuita y abierta:** Todo el simulador y sus enlaces para Python/C++ están disponibles sin costo.

## Avisos
* **Cambio que requiere atención (migración):** Si tienes modelos XML con la etiqueta `sdf_initpoints`, debes retirarla, ya que será eliminada en versiones futuras.
* **Límites técnicos:** Las geometrías SDF aproximadas deben mantener su gradiente cerca de 1 (y máximo 1.5) para evitar que el algoritmo descarte partes del objeto por error.
* **Requisitos y complejidad:** Está pensado para programadores de C, C++ o Python avanzado que trabajen con librerías numéricas o aceleración en GPU (Warp/JAX).
* **Licencia y costo:** Licencia libre Apache 2.0, uso gratuito.

## ¿Sirve para sus proyectos?
No. Tu enfoque está en conectar APIs de IA gratuitas, crear aplicaciones web y automatizaciones de flujos de trabajo. MuJoCo es un simulador físico de cinemática y robótica de alto rendimiento; no ofrece utilidades para interactuar con modelos de lenguaje (LLMs), ni conectores para APIs web, ni automatización de tareas digitales.
