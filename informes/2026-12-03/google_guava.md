# google/guava

_Se revisaron los cambios: 8 commits, 156 archivos._

EN UNA LÍNEA: Google actualizó su librería Guava para Java, cambiando cómo revisa la compatibilidad con versiones antiguas de Java y Android.
UTILIDAD: media

## Qué es
Guava es una librería de utilidades básica de Google para programas escritos en Java. Se usa para trabajar con colecciones, caché, entrada y salida de datos, y tareas que se ejecutan al mismo tiempo. El repositorio tiene 51 923 estrellas.

## Qué cambió
- Se actualizó la herramienta Animal Sniffer de la versión 1.28 a la 1.29.2.
- Se eliminó el complemento maven-enforcer-plugin.
- Se borraron muchas anotaciones llamadas @IgnoreJRERequirement. En su lugar se crearon dos nuevas: @SuppressMinJavaVersionCheck (para Java) y @SuppressMinSdkVersionCheck (para Android).
- Se actualizó la lista de sufijos de dominios públicos (Public Suffix List).
- En una prueba se cambió disabled.set(null, true) por disabled.setBoolean(null, true).
- Se eliminó una referencia a una clase llamada Striped64 que ya no existe.
- Se separó una anotación antigua en una para Java y otra para Android.
- Se usa Field.setBoolean en lugar de set en una parte del código.

Suposición: estos cambios hacen que la librería sea más fácil de usar en Android. (sin confirmar)

## Cosas útiles
- Es gratuita y de código abierto bajo la licencia Apache 2.0.
- Incluye utilidades listas para reutilizar en proyectos Java, como manejar listas, mapas, conjuntos, temporizadores y tareas simultáneas.

## Avisos
- Es solo para el lenguaje Java.
- Requiere saber programar en Java para usarla.
- La licencia Apache 2.0 permite uso gratuito, pero si se redistribuye el código se deben incluir los avisos de licencia.
- Los cambios mostrados son principalmente internos: revisan la compatibilidad del código y no agregan funciones nuevas para el usuario final.

## ¿Sirve para sus proyectos?
Sí, si sus proyectos usan Java. Es útil para apps web y automatizaciones porque ofrece herramientas generales de programación. No es una librería específica de inteligencia artificial ni de conectores a APIs, aunque puede servir como soporte general.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
