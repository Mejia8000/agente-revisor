# google/dopamine

_Se leyeron 15,000 de 41,663 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Dopamine es un framework gratuito de código abierto para experimentar con algoritmos de aprendizaje por refuerzo en juegos de Atari y entornos de control continuo.

UTILIDAD: baja

## Qué es
Hechos:
- Dopamine es un framework de investigación para crear y probar rápido algoritmos de aprendizaje por refuerzo (RL).
- Lo publica un equipo de Google, pero el README dice explícitamente que no es un producto oficial de Google.
- Está en modo de mantenimiento "con mejores esfuerzos": revisarán problemas si pueden, pero no garantizan soluciones rápidas.
- Incluye agentes ya programados: DQN, C51, Rainbow, IQN, SAC y PPO.
- Las versiones nuevas usan JAX; las antiguas usan TensorFlow (legacy).
- Funciona con entornos Atari (juegos clásicos) y Mujoco (control de robots simulados).
- Tiene versión 4.1.2 y licencia Apache 2.0 (gratis y de código abierto).
- Ofrece notebooks de Colab, resultados de referencia (baselines) y código para visualizar lo que aprende el agente.

Suposiciones:
- Ninguna en esta sección.

## Qué hay nuevo
Hechos:
- El README no menciona novedades específicas de esta versión.
- El código incluye soporte para JAX y herramientas de checkpoint con Orbax y MessagePack (archivos con fechas de 2024).
- Hay carpetas de "labs" con experimentos adicionales (por ejemplo, Atari 100k, SPR, ReDo, SAC desde píxeles).

Suposiciones:
- Que el proyecto sigue recibiendo actualizaciones ocasionales: sin confirmar.

## Cosas útiles
Hechos:
- Código listo para reutilizar: agentes DQN, C51, Rainbow, IQN, SAC y PPO.
- Redes neuronales para Atari y control clásico (Cartpole, Acrobot, Lunar Lander, Mountain Car).
- Replay buffer (memoria de experiencias) con compresión y muestreo.
- Herramientas para guardar y cargar checkpoints (checkpointers).
- Métricas y exportación a Tensorboard, consola y archivos pickle.
- Notebooks de Colab para probar sin instalar nada (según el README).
- Gráficos de resultados ya calculados para decenas de juegos de Atari y entornos Mujoco.
- Ejemplos de código para visualizar Q-values y generar videos del agente jugando.
- Licencia Apache 2.0, que permite uso gratuito y modificación.

Suposiciones:
- Que los notebooks de Colab funcionan en el plan gratuito: sin confirmar.

## Avisos
Hechos:
- Requiere instalar dependencias pesadas: TensorFlow, JAX, Flax, Gym, Gymnasium, ALE, OpenCV, etc.
- Para Mujoco se necesita instalar el motor y obtener una licencia (según el README).
- Requiere Python 3 (setup.py indica >=3.5, <4).
- Se recomienda usar entornos virtuales (virtualenv/venv).
- Está en modo mantenimiento, por lo que los problemas pueden no resolverse pronto.
- No es un producto oficial de Google.
- El código está en inglés y usa librerías avanzadas de IA; no es para principiantes sin conocimientos de Python y aprendizaje por refuerzo.
- Licencia Apache 2.0 (permite uso comercial y modificación, pero incluye aviso de "tal cual", sin garantías).

Suposiciones:
- Que se necesita una tarjeta gráfica (GPU) para entrenar rápido: sin confirmar.
- Que hay costos de nube si se usa Colab o servicios externos: sin confirmar.

## ¿Sirve para sus proyectos?
No.
Por qué: Sus proyectos se centran en IA gratuita personal, conectores a APIs, modelos propios, apps web y automatizaciones. Dopamine está diseñado para investigación de aprendizaje por refuerzo en juegos de Atari y simulaciones de control (Mujoco), no para crear conectores a APIs, apps web ni automatizaciones comunes. Además, requiere instalar muchas librerías técnicas y conocimientos avanzados de Python, JAX o TensorFlow, por lo que no es una herramienta sencilla ni práctica para esos fines.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
