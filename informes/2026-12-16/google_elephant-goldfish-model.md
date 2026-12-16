# google/elephant-goldfish-model

_Se revisaron los cambios: 1 commits, 10 archivos._

EN UNA LÍNEA:
Se añade compatibilidad experimental con la versión 2 de OpenCode (CLI 2.4.5) mediante un plugin de protección que controla y restringe las acciones de los agentes revisores.

UTILIDAD:
Baja

## Qué es
Es un proyecto de código abierto de Google pensado para planificar, diseñar y revisar software mediante varios agentes de inteligencia artificial (un agente orquestador principal y varios subagentes especializados en revisar diseño, estilo o código).

## Qué cambió
- **Soporte para OpenCode V2:** El instalador en Python (`install.py`) ahora permite el parámetro `--interface v2` para generar configuraciones compatibles con la versión 2.4.5 de OpenCode.
- **Nuevo plugin de control (`egm-guard`):** Se programó un plugin en TypeScript que vigila a los agentes revisores:
  - Les quita permisos peligrosos: solo les permite leer archivos (`read`) y listar carpetas (`glob`), bloqueando la consola de comandos (`shell`), la escritura de archivos y otras herramientas.
  - Bloquea la lectura de archivos confidenciales (como archivos `.env` y enlaces simbólicos que apunten a ellos).
  - Limpia instrucciones heredadas o no deseadas (como archivos `AGENTS.md`).
  - Obliga a que los revisores lean por completo los documentos asignados antes de entregar resultados.
  - Bloquea que el agente principal escriba reportes si una revisión falló o no ha terminado.
- **Documentación y pruebas:** Se incluyó una guía técnica (`opencode_v2.md`), pruebas automatizadas y un script de simulación local para verificar el flujo de trabajo sin llamar a modelos de pago.

## Cosas útiles
- **Ejemplo de control de agentes:** El archivo `adapters/opencode/plugin/index.ts` muestra cómo interceptar herramientas de agentes mediante eventos (`execute.before`, `execute.after`, `permissions`) para crear filtros de seguridad y verificar si un archivo fue leído completamente por líneas.
- **Simulador de pruebas (Mock):** El script `tests/integration/opencode_v2_native_probe.py` contiene un servidor HTTP local en Python que simula respuestas de modelos de IA, útil como referencia para hacer pruebas sin gastar saldo de API.
- *Nota sobre modelos/APIs:* Este cambio no incluye modelos de IA gratuitos para descargar ni claves de API gratuitas.

## Avisos
- **Requisitos:** Requiere Python 3.10 o superior, Node.js y la versión exacta `@opencode/cli@2.4.5`.
- **Compatibilidad de sistemas:** Requiere un sistema tipo POSIX (Linux o macOS) con soporte de enlaces simbólicos. En Windows no está verificado (*el propio documento advierte que no está garantizado*).
- **Límites de seguridad:** Las restricciones se aplican en la capa de la aplicación (OpenCode), no aíslan el sistema operativo ni la memoria; si se reinicia la sesión o si se usan comandos de consola con aprobación, estas reglas no aíslan el entorno por completo.
- **Licencia:** Apache-2.0.
- **Costos:** El código es libre y gratuito, pero usarlo con modelos de IA reales dependerá del proveedor que configures (los costos dependerán del servicio externo que elijas, *sin confirmar*).

## ¿Sirve para sus proyectos?
No. Este cambio y este repositorio están enfocados exclusivamente en servir como extensión para el entorno de terminal OpenCode orientado al diseño formal de software. No te proporciona conectores genéricos para APIs gratuitas, no incluye modelos de IA propios ni aporta componentes directamente aplicables a tus aplicaciones web o automatizaciones generales.
