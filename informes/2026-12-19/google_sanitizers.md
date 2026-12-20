# google/sanitizers

_Se leyeron 2,445 de 2,445 líneas de código._

EN UNA LÍNEA: Este repositorio archivado de Google contiene herramientas antiguas para detectar errores de memoria en programas C/C++ y Android, pero su código principal ya se movió a LLVM.
UTILIDAD: baja
## Qué es
Hechos:
- Es un repositorio de Google llamado "sanitizers" que está archivado y no se mantiene activamente.
- Incluye herramientas como AddressSanitizer, ThreadSanitizer, MemorySanitizer, LeakSanitizer y más.
- El código principal de estas herramientas ahora vive en el repositorio LLVM.
- Aquí solo se guarda documentación antigua, correcciones históricas y código de ayuda.
- También tiene scripts para servidores de compilación (buildbots), un panel de estado en Go, scripts para probar en QEMU y una app de ejemplo para Android que provoca errores de memoria a propósito.

Suposiciones:
- Puede servir como referencia histórica de cómo funcionan estas herramientas. (sin confirmar)

## Qué hay nuevo
Hechos:
- No hay nada nuevo: el repositorio está archivado y Google pide no reportar errores nuevos aquí.
- Los errores deben reportarse en LLVM, GCC, Linux kernel o Android NDK, según el caso.

Suposiciones:
- Ninguna.

## Cosas útiles
(modelos, APIs o herramientas gratis, ejemplos de código que se puedan reutilizar)
Hechos:
- Herramientas gratis mencionadas: AddressSanitizer, LeakSanitizer, ThreadSanitizer (para C++ y Go), MemorySanitizer, HWASan y UBSan.
- Código de ejemplo para Android en C++ y Kotlin que causa errores como uso de memoria liberada, desbordamiento de búfer, doble liberación y puntero nulo.
- Scripts de shell para instalar dependencias de compilación y crear imágenes de disco para QEMU.
- Programa en Go que genera un panel web con el estado de compilaciones de sanitizers.

Suposiciones:
- El código de Android se puede compilar con Android Studio y Gradle. (sin confirmar)
- Los scripts de QEMU requieren kernels y QEMU compilados con soporte especial (LAM). (sin confirmar)

## Avisos
(requisitos, licencia, costos, límites, riesgos)
Hechos:
- El repositorio está archivado y no recibe mantenimiento activo.
- No se debe usar para reportar errores nuevos.
- Los scripts de instalación (install_deps.sh, start_script.sh) requieren privilegios de administrador y modifican el sistema operativo (instalan paquetes, montan discos, cambian configuración del kernel).
- La app de Android necesita Android NDK, Gradle y un dispositivo o emulador Android.
- Los scripts de QEMU necesitan imágenes de disco, kernels y QEMU con funciones específicas.
- No se menciona el costo, pero al ser código abierto el uso del repositorio es gratuito; la infraestructura propia (servidores, QEMU, dispositivos Android) puede tener costo.
- No se menciona la licencia en los archivos revisados.

Suposiciones:
- La licencia es probablemente de código abierto y permisiva, pero no está confirmada en el texto. (sin confirmar)
- Usar estos scripts en una computadora personal puede ser riesgoso porque cambian configuración del sistema. (sin confirmar)

## ¿Sirve para sus proyectos?
(sus proyectos: proyectos personales con IA gratis (conectores a APIs, modelos propios), apps web y automatizaciones). Di sí o no y por qué.

No. Este repositorio no tiene modelos de IA, conectores a APIs de IA ni herramientas para apps web o automatizaciones. Sirve para depurar errores de memoria en programas escritos en C, C++ o código nativo de Android, lo cual no encaja en proyectos personales de IA gratis, apps web ni automatizaciones típicas.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
