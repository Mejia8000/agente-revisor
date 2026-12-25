# google/j2objc

_Se leyeron 15,000 de 1,335,649 líneas de código. (límite de 15,000; súbalo en fuentes.json)_

EN UNA LÍNEA: Herramienta de Google por línea de comandos que traduce código fuente de Java a Objective-C para reutilizar lógica interna en aplicaciones de iOS.

UTILIDAD: Baja

## Qué es
Es un programa y entorno de ejecución de código abierto desarrollado por Google. Su función principal es tomar código Java (específicamente la lógica de negocio, estructuras de datos, manejo de hilos o pruebas JUnit) y convertirlo a Objective-C para que pueda compilarse dentro de una aplicación móvil de Apple (iPhone o iPad). 

El material especifica con claridad lo que **no** hace:
* No convierte interfaces gráficas (la pantalla y los botones deben crearse con las herramientas nativas de Apple o en Swift).
* No convierte aplicaciones terminadas de Android (archivos binarios); requiere forzosamente el código fuente en Java.

## Qué hay nuevo
En los archivos del repositorio se observan adaptaciones recientes:
* Requisito actualizado a JDK 21 (con compatibilidad de versiones de Java de la 21 a la 25 listadas en sus scripts de ejecución).
* Exigencia de macOS 15.6.1 o superior y Xcode 16.3 o superior.
* Actualización de claves de seguridad PGP para la firma de artefactos vigentes hasta agosto de 2028.
* Reestructuración del emulador interno de Java para adaptarse al sistema de módulos (`module-info.java` en `java.base`).

## Cosas útiles
* **Herramienta gratuita y abierta:** Todo el sistema se distribuye bajo licencias libres (principalmente Apache 2.0).
* **Emulación de funciones Java para iOS:** Incluye adaptadores (`jre_emul`) para simular en el entorno de Apple clases como `Thread`, colecciones (`List`, `Map`), manejo de cadenas (`NSString+JavaString`), reflexión y utilidades de texto.
* **Integración con Protocol Buffers:** Cuenta con scripts (`parse_proto.py`, `gen_proto_library_include.py`) y ejemplos en Java para serializar datos y usarlos en iOS.
* **Ejemplos de conexión con Swift:** Incluye un proyecto de ejemplo (`HelloSwift`) que muestra cómo llamar desde código Swift a clases y métodos traducidos desde Java.
* **Scripts para empaquetar librerías:** Contiene herramientas como `gen_xcframework.sh` para empaquetar el código generado en librerías nativas tipo `XCFramework`.

## Avisos
* **Requisitos de sistema muy cerrados:** Requiere obligatoriamente una computadora Mac con versiones muy recientes del sistema operativo (OS X 15.6.1+) y Xcode (16.3+). 
* **Soporte en Linux limitado:** Para compilar en Linux exige instalar la herramienta de emulación Darling, y el documento aclara que el soporte oficial es solo para macOS e iOS.
* **Estado de desarrollo:** La documentación oficial indica que el proyecto tiene calidad "Beta"; advierten que al iniciar proyectos nuevos es común encontrar errores (*bugs*).
* **Licencias combinadas:** El núcleo usa Apache 2.0, pero incluye componentes bajo licencia BSD (Protocol Buffers) y licencias de Apple (APSL en utilidades de sincronización).
* **Curva técnica:** No es un instalador simple; requiere configurar variables de entorno de Java (`JAVA_HOME`), compiladores Clang y llamadas por consola.

## ¿Sirve para sus proyectos?
**No.** 
Sus proyectos están orientados a Inteligencia Artificial gratuita (conexión a APIs, modelos propios), aplicaciones web y automatizaciones. Esta herramienta tiene un propósito muy diferente y exclusivo: pasar código Java antiguo o compartido a aplicaciones móviles nativas para dispositivos Apple (iPhone/iPad). No aporta ninguna función para modelos de IA, servidores web, APIs en la nube ni automatizaciones generales.
