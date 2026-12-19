# google/comprehensive-rust

_Se revisaron los cambios: 1 commits, 300 archivos._

EN UNA LÍNEA:
El curso oficial de Rust de Google agregó un nuevo módulo completo ("Everyday Unsafe") enfocado en cómo escribir, documentar y revisar código de bajo nivel (`unsafe`) sin causar fallos de memoria.

UTILIDAD:
Baja

## Qué es
`google/comprehensive-rust` es un curso abierto y gratuito de lenguaje Rust desarrollado y utilizado por el equipo de Android en Google para capacitar a sus programadores. El material funciona como un libro interactivo con ejemplos de código ejecutables.

## Qué cambió
En este cambio se añadió el curso **"Everyday Unsafe"** (creado en colaboración con Alyssa Haroldsen de explain.rs). Consta de dos días completos de lecciones teóricas y ejercicios prácticos con soluciones sobre:
- La diferencia entre código inseguro (`unsafe`) e incorrecto/inseguro de fábrica (`unsound`).
- Qué es el comportamiento indefinido (*Undefined Behavior* o UB) y por qué un test que pasa no garantiza que el código sea correcto.
- Reglas para usar punteros puros (*raw pointers*), inicializar memoria por partes con `MaybeUninit` y estructurar tipos con `Pin`.
- Cómo documentar contratos de seguridad mediante secciones `# Safety` y comentarios `SAFETY:`.
- Interoperabilidad con librerías en lenguaje C (FFI) y cómo evitar caídas ante fallos (*panics*).
- Integración en la interfaz web de la herramienta Miri para detectar errores de memoria paso a paso.

## Cosas útiles
- **No incluye modelos de IA ni APIs web listas para consumir.**
- **Patrones de código y plantillas reutilizables en Rust:**
  - Ejemplos de conversión segura de tipos entre C y Rust (`#[repr(C)]`, manejo de llamadas nulas con `Option`, lectura de campos empaquetados).
  - Patrón de inicialización de estructuras grandes sin tener que rellenar con ceros previamente usando `std::mem::MaybeUninit`.
  - Ejemplos de trampolines de funciones (*callbacks*) entre C y Rust con captura de excepciones (`catch_unwind`).
  - Casos prácticos de pruebas y ejercicios que muestran errores clásicos de desbordamiento y memoria compartida con sus respectivas soluciones corregidas.

## Avisos
- **Idioma:** Todo el contenido nuevo está completamente en inglés (requerirá traducción para quien no domine el idioma).
- **Conocimientos previos:** Exige saber programar en Rust básico/intermedio. Está pensado para quienes ya dominan Rust seguro y necesitan tocar memoria de bajo nivel.
- **Riesgo:** Escribir código `unsafe` incorrecto genera vulnerabilidades de seguridad graves, corrupción de datos o cierres inesperados de la aplicación.
- **Herramientas:** Para aprovechar la detección de errores con Miri se necesita la versión *nightly* del compilador de Rust.
- **Licencia y costo:** Es gratuito y de código abierto (documentación bajo licencia Creative Commons CC-BY-4.0).

## ¿Sirve para sus proyectos?
**No.** 
Para sus proyectos de automatización, conectores a APIs de inteligencia artificial y aplicaciones web no se requiere programar código de bajo nivel (`unsafe`). Rust seguro (*safe Rust*) o lenguajes como Python y TypeScript ya resuelven estas necesidades sin tocar la memoria del equipo. Solo tendría alguna utilidad (sin confirmar) si en el futuro necesitara crear manualmente conectores en C/C++ de muy alto rendimiento para ejecutar modelos de IA propios compilados a mano, aunque para eso ya existen librerías hechas que evitan tener que escribir este tipo de código.
