# google/oss-fuzz

_Se revisaron los cambios: 4 commits, 78 archivos._

EN UNA LÍNEA: Actualización de pruebas de seguridad automatizadas (fuzzing) para bibliotecas de OpenBMC, nsmd y Assimp dentro de la plataforma OSS-Fuzz de Google.

UTILIDAD: baja

## Qué es
OSS-Fuzz es una plataforma gratuita de Google para proyectos de código abierto que busca fallos de seguridad y errores de memoria mediante el envío masivo de datos aleatorios o deformados (*fuzzing*).

## Qué cambió
* **Assimp:** Se añadió soporte para probar archivos de modelos 3D en formato X3D (`assimp_fuzzer_x3d`).
* **nsmd:** Se corrigieron funciones de lectura de mensajes de telemetría de red y se añadieron pruebas para consultar inventarios de módulos.
* **phosphor-certificate-manager (gestor de certificados de OpenBMC):** Se rediseñó el sistema de compilación para usar simuladores internos ("shims" o sustitutos ligeros de librerías del sistema como D-Bus), evitando dependencias pesadas. Se crearon pruebas nuevas para la creación de solicitudes de firma (CSR) y el ciclo de vida de certificados.
* **phosphor-networkd (gestor de redes de OpenBMC):** Se aplicó el mismo esquema de simuladores para D-Bus y llamadas al núcleo Linux, y se añadieron pruebas para la gestión de interfaces, direcciones IP, VLANs y protocolo NC-SI.

## Cosas útiles
* **Generación de certificados con Python:** El archivo `projects/phosphor-certificate-manager/generate_seeds.py` contiene ejemplos prácticos en Python para generar certificados raíz, hojas, claves y archivos CSR usando el comando `openssl` del sistema (sin confirmar si se adapta fácilmente a un entorno fuera de pruebas).
* No incluye modelos de IA, conectores de APIs en la nube ni librerías para aplicaciones web.

## Avisos
* **Requisitos:** Requiere herramientas de compilación para C++23, Clang con motores de pruebas (*libFuzzer*), OpenSSL y Python 3.
* **Licencia:** El repositorio y sus archivos asociados utilizan la licencia Apache 2.0.
* **Límites:** El código añadido (como los archivos en `pnd_shims` y `pcm_shims`) son esqueletos vacíos o simulaciones que solo sirven para que las pruebas compilen; no son implementaciones funcionales para un producto real.

## ¿Sirve para sus proyectos?
No. El contenido de estos cambios corresponde a pruebas de estrés y configuraciones internas para software de servidores de hardware (OpenBMC) y gráficos 3D (Assimp). No contiene herramientas ni código reutilizable para aplicaciones web, automatizaciones generales ni proyectos relacionados con inteligencia artificial.
