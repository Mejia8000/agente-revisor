# google-deepmind/mujoco

_Se revisaron los cambios: 4 commits, 12 archivos._

EN UNA LÍNEA: MuJoCo es un simulador de física para cuerpos rígidos y contactos, usado en robótica e IA, y esta actualización reorganiza código interno y corrige un detalle en mallas.
UTILIDAD: media

## Qué es
Hecho: MuJoCo (Multi-Joint dynamics with Contact) es un simulador de física de propósito general que calcula movimiento y contacto entre cuerpos con múltiples articulaciones. Tiene 18,914 estrellas en su repositorio.
Suposición: se usa mucho en robótica e inteligencia artificial (sin confirmar en este material).

## Qué cambió
Hechos:
- Se corrigió la agrupación de polígonos de una malla cuando su normal apunta cerca del borde de -180 a +180 grados (corte de atan2) en src/user/user_mesh.cc.
- Se reescribió la escritura de sensores en XML en src/xml/xml_native_writer.cc: ahora usa tablas para sensores simples y de frame, en lugar de un bloque switch muy largo.
- Se cambió el orden de parámetros de la función mju_zeroInd: ahora recibe (resultado, índices, cantidad) en lugar de (resultado, cantidad, índices). Se actualizaron las llamadas en engine_passive.c.
- Se movieron las funciones mj_isFreeBody y mj_flexBody al archivo engine_core_util (cabecera y código). Se eliminaron de engine_derivative y engine_sleep.
Suposiciones (sin confirmar):
- Que estos cambios no alteran el resultado final de las simulaciones.
- Que la nueva forma de escribir sensores XML genera archivos idénticos a la anterior.

## Cosas útiles
- Código reutilizable dentro del simulador: funciones mj_isFreeBody, mj_flexBody y mju_zeroInd.
- Ejemplo de cómo organizar sensores en tablas (kSimpleSensors, kFrameSensors) para escribir XML más limpio.
- Prueba de código que verifica que una caja con una cara deformada genere 6 polígonos.

## Avisos
- El material no menciona licencia, costos ni requisitos de instalación.
- Cambiar el orden de parámetros de mju_zeroInd puede romper código externo que llame a esa función directamente (riesgo de compatibilidad).
- Está escrito principalmente en C/C++; no es una API web lista para usar.

## ¿Sirve para sus proyectos?
No. Sus proyectos se centran en conectores a APIs, modelos propios de IA gratis, apps web y automatizaciones. MuJoCo es un motor de física en C/C++ para simular robots y objetos; no es un conector a API ni un modelo de IA listo para integrar en una web, aunque se pueda usar gratis si se compila.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
