# google/magika

_Se revisaron los cambios: 5 commits, 293 archivos._

EN UNA LÍNEA: Magika añade detección detallada de decenas de tipos de bases de datos SQLite y refuerza la seguridad técnica en sus procesos de publicación.

UTILIDAD: Media

## Qué es
Magika es una herramienta gratuita desarrollada por Google (creada principalmente en lenguaje Rust, con soporte para Python y JavaScript) que utiliza inteligencia artificial y reglas de análisis para descubrir el tipo real de un archivo, incluso si alguien le cambió el nombre o la extensión.

## Qué cambió
- **Detección profunda de bases de datos SQLite:** Ahora el sistema no se limita a decir que un archivo es "una base de datos SQLite"; analiza la estructura interna de sus tablas sin cargar todo el archivo para identificar la aplicación exacta a la que pertenece (por ejemplo: historial o cookies de Google Chrome y Mozilla Firefox, copias de seguridad de WhatsApp o Signal, estados de VS Code, proyectos de diseño, entre más de 60 variantes).
- **Protección contra archivos dañados:** El motor de lectura en Rust añadió controles estrictos (límites de memoria y de niveles de búsqueda) para inspeccionar estas bases de datos sin riesgo de bloquearse frente a archivos alterados o maliciosos.
- **División y refuerzo en la publicación de paquetes:** Se separaron los flujos de trabajo de GitHub Actions; la compilación y pruebas ahora son independientes de la subida de versiones a PyPI (el repositorio oficial de paquetes de Python), requiriendo validación manual y firmas criptográficas verificables.
- **Fijación de herramientas internas:** La instalación de las herramientas de empaquetado en sus pruebas (`uv` y `pip`) ahora comprueba obligatoriamente códigos de seguridad (hashes SHA-256) para evitar descargas manipuladas.

## Cosas útiles
- **Identificación de archivos en Python y Rust:** Puedes instalar Magika con `pip install magika` para clasificar archivos subidos por usuarios de forma rápida y gratuita en tu propia máquina o servidor.
- **Detección forense de SQLite:** Identificación automática de qué programa generó una base de datos SQLite sin necesidad de ejecutar consultas SQL complejas manualmente.

## Avisos
- **Requisitos:** Si usas la versión de Python, funciona sin dependencias pesadas en tiempo de ejecución. Para compilar desde el código fuente se necesita Rust y Python 3.10 o superior (sin confirmar: podría compilarse en entornos más antiguos con ajustes manuales).
- **Licencia:** Apache 2.0 (código abierto, permite uso comercial y personal gratuito).
- **Límites de análisis:** La lectura profunda de esquemas SQLite tiene un tope programado de lectura (máximo 64 páginas o 128 bloques de 4 KB) para no saturar memoria ni procesador con bases de datos gigantes.
- **Costos:** 100% gratuito. No requiere llaves de API externas ni cobros por uso.

## ¿Sirve para sus proyectos?
**Sí**, principalmente para tus apps web y automatizaciones si procesas archivos enviados por usuarios. Te servirá para validar que los archivos subidos sean legítimos (evitando que renombren ejecutables o scripts peligrosos para engañar a tu servidor) y para clasificar automáticamente documentos antes de enviarlos a un modelo de lenguaje. No te será prioritario si tus proyectos solo manejan texto directo mediante APIs de IA.
