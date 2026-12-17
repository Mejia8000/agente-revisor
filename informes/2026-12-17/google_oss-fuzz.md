# google/oss-fuzz

_Se revisaron los cambios: 4 commits, 22 archivos._

EN UNA LÍNEA: Google actualizó OSS-Fuzz con nuevos fuzzers y correcciones de compilación para cuatro proyectos de código abierto en C, C++, Java y Python.
UTILIDAD: baja

## Qué es
OSS-Fuzz es un proyecto de Google que prueba automáticamente software de código abierto usando "fuzzing": envía datos inesperados a un programa para encontrar fallos, errores de memoria o problemas de seguridad. El repositorio tiene más de 13,000 estrellas en GitHub.

## Qué cambió
Hechos del material:
- Se revisaron 4 commits recientes con estos cambios:
  1. jackson-datatypes-collections: se corrigió un fuzzer en Java para que capture errores cuando recibe datos inválidos (por ejemplo, texto que no es hexadecimal o nombres de dominio incorrectos) y siga probando.
  2. pam-ipmi: se ampliaron las pruebas automáticas de un módulo de seguridad PAM para servidores OpenBMC. Se agregaron tres fuzzers en C, un script de Python para generar archivos de prueba y archivos de diccionario.
  3. phosphor-host-ipmid: se corrigió la compilación y se agregaron seis fuzzers en C++ para probar paquetes seriales, JSON, privilegios de cifrado, sensores y otras partes del servidor IPMI.
  4. xpra: se agregó la librería Python "paramiko" al entorno de compilación; el mensaje del commit dice que es para habilitar fuzzing de SSH.

Suposiciones (sin confirmar):
- Que estos fuzzers ya encuentran errores reales en esos proyectos.
- Que el cambio de xpra se usa específicamente para probar conexiones SSH en un fuzzer.

## Cosas útiles
- Código fuente de fuzzers listos para reutilizar en C, C++ y Java.
- Script de Python (generate_seeds.py) para crear automáticamente archivos de prueba iniciales.
- Ejemplos de cómo simular funciones del sistema (mocks) para probar código sin hardware real.
- Archivos de diccionario (.dict) con palabras clave que ayudan al fuzzer a encontrar errores más rápido.
- Todo el material mostrado está bajo licencia Apache 2.0 y es de acceso gratuito.

## Avisos
- Requisitos: se necesita saber compilar programas en C, C++ o Java, usar Docker y herramientas de fuzzing como libFuzzer o Atheris. No es una herramienta lista para usar sin configuración.
- Licencia: los archivos mostrados usan Apache License 2.0, pero otros archivos del repositorio pueden tener licencias distintas.
- Costos: OSS-Fuzz es gratuito para proyectos de código abierto aceptados por Google, pero ejecutarlo por cuenta propia requiere servidores y tiempo de cómputo propios.
- Límites: está diseñado principalmente para proyectos grandes de código abierto, no para aplicaciones web personales pequeñas ni para modelos de IA propios.
- Riesgos: ejecutar fuzzers puede consumir mucha CPU y memoria. No se confirma que todos los cambios mostrados ya estén funcionando en producción (sin confirmar).

## ¿Sirve para sus proyectos?
No. Sus proyectos son personales con IA gratis, conectores a APIs, apps web y automatizaciones. OSS-Fuzz está enfocado en probar software de código abierto de bajo nivel (bibliotecas C/C++, módulos del sistema, servidores). El material no muestra uso para conectores de IA, apps web ni automatizaciones personales, y requiere configuración avanzada que probablemente excede lo necesario para sus proyectos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
