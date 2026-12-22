# NVIDIA/NemoClaw

_Se revisaron los cambios: 2 commits, 21 archivos._

EN UNA LÍNEA: Sistema de NVIDIA para ejecutar agentes de inteligencia artificial en entornos aislados y seguros usando contenedores.

UTILIDAD: Baja

## Qué es
NVIDIA NemoClaw es una herramienta para desplegar y ejecutar agentes de inteligencia artificial (como OpenClaw o Hermes) dentro de entornos cerrados y controlados (sandboxes con NVIDIA OpenShell), gestionando los permisos de red y la inferencia de modelos en plataformas locales o servidores como NVIDIA DGX.

## Qué cambió
En esta actualización se añadieron dos cambios principales:
1. **Niveles de red en la configuración inicial (*onboarding*):** Al configurar agentes OpenClaw o Hermes, ahora se puede elegir entre tres niveles de acceso a internet antes de seleccionar permisos individuales:
   - **Restricted (Restringido):** No da acceso a internet exterior (solo se comunica con el proveedor del modelo de IA).
   - **Balanced (Equilibrado, por defecto):** Da acceso a gestores de paquetes y descargas habituales (`npm`, `pypi`, `huggingface` y el buscador `brave`).
   - **Custom (Personalizado):** Permite marcar uno a uno los accesos permitidos.
   - En el modo rápido (*Express*), se aplica el nivel *Balanced* de forma automática sin preguntar.
   - La configuración final no guarda el nombre del nivel, sino las reglas de red individuales que genera.
2. **Pruebas automáticas (CI):** Se restauró un flujo de trabajo manual de GitHub Actions (`e2e.yaml`) para ejecutar pruebas de integración de extremo a extremo.

## Cosas útiles
- **Configuración predefinida de red:** El archivo muestra las reglas exactas que necesita un agente para descargar paquetes de código (`npm`, `pypi`), modelos (`huggingface`) o hacer búsquedas web (`brave`), lo cual sirve de referencia para aislar contenedores de agentes.
- **Licencia:** El código está bajo licencia de código abierto Apache-2.0 (se puede inspeccionar y reutilizar según sus términos).

## Avisos
- **Límites de tamaño en políticas de red:** Existe un límite estricto de 8.192 bytes para las anotaciones de políticas en OpenShell; por esta razón aún no se incluye un nivel totalmente abierto (*Open*), ya que superaría este límite.
- **Requisitos de infraestructura:** Está pensado para trabajar con Docker, Podman, NVIDIA OpenShell y plataformas de hardware avanzadas de NVIDIA (menciona DGX Spark y DGX Station con GPUs GB300).
- **Compatibilidad limitada de agentes:** Los perfiles de red automáticos solo aplican a agentes basados en `nvidia.fabric.openclaw` y `nvidia.fabric.hermes`. Si se cambia a otro tipo de agente, las reglas se descartan.
- **Buscador Brave:** Activar el permiso de red para Brave solo abre la conexión; no proporciona claves de API ni configura el servicio de búsqueda.

## ¿Sirve para sus proyectos?
**No.** 
NemoClaw está enfocado en el aislamiento corporativo y la seguridad estricta de agentes de IA en servidores e infraestructura específica de NVIDIA. Para crear aplicaciones web cotidianas, automatizaciones ligeras o conectar scripts personales a APIs gratuitas de IA, esta herramienta añade una complejidad técnica innecesaria y exige requisitos de entorno (OpenShell, Docker avanzado) que no aportan ventajas a proyectos personales simples.
