# google/filament

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Google actualizó su motor de gráficos 3D Filament para evitar que se cierre en máquinas virtuales con gráficos virgl.
UTILIDAD: baja

## Qué es
Filament es un motor para dibujar gráficos 3D en tiempo real con luz realista. Funciona en Android, iOS, Windows, Linux, macOS, WebGPU y WebGL2. El repositorio google/filament tiene 20 853 estrellas.

## Qué cambió
Se modificó el archivo `filament/backend/src/opengl/OpenGLContext.cpp`.

Hechos (lo que muestra el material):
- El código ahora detecta si el sistema gráfico contiene "virgl" o "virtio".
- Cuando detecta virgl, activa la opción `dont_use_timer_query = true`.
- El comentario del código dice que las consultas de tiempo pueden devolver 0 en algunos equipos host (como Adreno) y hacer que Filament se cierre inesperadamente.
- Se movió esta detección antes del bloque de Adreno para que las soluciones de Qualcomm no se apliquen a virgl.
- Se eliminó una detección previa de virgl que estaba después del bloque de Mozilla.

Suposiciones (sin confirmar):
- Que este cambio evita cierres inesperados en máquinas virtuales con gráficos virgl.
- Que el problema ocurre específicamente con hardware host Adreno.

## Cosas útiles
- Código para detectar entornos virgl/virtio en OpenGL y desactivar consultas de tiempo para evitar fallos.
- Motor de gráficos 3D gratuito y de código abierto de Google.

## Avisos
- Requiere saber programar en C++ y usar OpenGL para integrarlo.
- Está enfocado en gráficos 3D, no en inteligencia artificial ni automatización general.
- No se menciona la licencia en el material proporcionado.
- No se mencionan costos en el material proporcionado.
- Riesgo: integrar cambios del motor sin pruebas puede afectar la estabilidad.

## ¿Sirve para sus proyectos?
No. Sus proyectos son de IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones. Filament es un motor de gráficos 3D, así que no sirve para esos fines a menos que necesiten dibujar gráficos 3D en una aplicación web.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
