# NVIDIA/NemoClaw

_Se revisaron los cambios: 5 commits, 86 archivos._

EN UNA LÍNEA: NemoClaw v0.1.2 es una herramienta de código abierto de NVIDIA para ejecutar agentes de IA como Hermes y OpenClaw dentro de OpenShell, con instalación simplificada y mejoras en la configuración de modelos, puertos y credenciales.
UTILIDAD: alta

## Qué es
Hechos:
- NemoClaw es el repositorio NVIDIA/NemoClaw con más de 23 000 estrellas.
- La versión revisada es v0.1.2.
- Permite ejecutar agentes de IA (Hermes, OpenClaw, LangChain Deep Agents y otros) dentro de NVIDIA OpenShell con inferencia administrada.
- Se configura con archivos YAML (Agent Configs) y se despliega con una CLI.
- El código tiene licencia Apache-2.0 (se lee en encabezados de archivos).
- Soporta puertas de enlace en Docker, Kubernetes, Podman y OpenShift.
- Soporta endpoints de inferencia externos: NVIDIA Endpoints, OpenRouter, Ollama, vLLM y llama.cpp.

Suposiciones:
- Que es "más seguro" que otras opciones (sin confirmar; el material lo afirma en la descripción, pero no lo demuestra).
- Que todos los agentes funcionan igual de bien en cualquier entorno (sin confirmar).

## Qué cambió
Hechos (según el material):
- Se agregó un instalador de un comando para Linux y macOS con Apple silicon (`nemoclaw-install.sh`, a partir de v0.1.2).
- La CLI nativa para Windows no alcanza la primera respuesta en Docker local; OpenShell no publica CLI de Windows para `nemoclaw osh`. En Windows se recomienda WSL2 con Ubuntu 22.04 o posterior.
- En macOS con Intel se debe compilar desde código fuente.
- El asistente `onboard` ahora rechaza direcciones de ejemplo (`example.com`) como endpoint de inferencia.
- Avisa si el endpoint es una dirección de bucle (`localhost`, `127.0.0.1`) porque el sandbox no puede alcanzarlo.
- Pide la clave de API hasta tres veces si la respuesta está vacía.
- Se eliminó el modelo retirado `nvidia/nemotron-3-super-120b-a12b` de las sugerencias de NVIDIA Endpoints (respondía HTTP 410 desde 2026-10-03).
- Se agregó validación para que la página de instalación mencione la versión correcta (`v0.1.2`).
- Se actualizó Node.js de 26.14.0 a 26.15.1 para la documentación.
- Se actualizó Ollama de la versión 0.40.21 a 0.40.25 en el runtime.
- Se agregaron paquetes de seguridad (`login`, `passwd`) a varias imágenes de Docker (vLLM, Ollama, llama.cpp).
- Se mejoró el manejo de errores cuando el puerto del panel está ocupado y cuando el estado ya pertenece a otro despliegue.
- Se agregaron pruebas para descargar el gráfico de Helm del gateway con reintentos.

Suposiciones:
- Que el instalador de un comando funciona sin problemas en todos los sistemas Linux y macOS (sin confirmar).
- Que las vulnerabilidades ignoradas en `grype-ignore.yaml` representan un riesgo real para el usuario (sin confirmar; son excepciones con fecha de revisión).

## Cosas útiles
- CLI de NemoClaw (archivo para descargar) y SDK en Rust.
- Imágenes de agente para OpenClaw y Hermes publicadas por la versión.
- Instalador de un comando para Linux y macOS con Apple silicon.
- Ejemplos de código reutilizables: validación de endpoints, selección de puerto del gateway, manejo de credenciales, manejo de conflictos de estado.
- Compatibilidad con conectores a APIs (NVIDIA Endpoints, OpenRouter, OpenAI-compatible) y modelos propios.
- Documentación de instalación, primeros pasos y onboarding en el repositorio.

## Avisos
Requisitos:
- Shell en Linux, macOS con Apple silicon, o Ubuntu bajo WSL2 en Windows.
- `curl` y `jq`.
- Motor Docker en ejecución.
- Acceso a GitHub (descarga, pines de imágenes y agente en `ghcr.io`).
- Endpoint de inferencia y clave de API si el endpoint lo requiere.
- Para Hermes, ventana de contexto de al menos 64 000 tokens.

Licencia:
- Apache-2.0 (código abierto).

Costos:
- El software es de código abierto. El material no indica precios del software.
- Usar endpoints como NVIDIA Endpoints o OpenRouter puede generar costos externos (sin confirmar montos).

Límites:
- CLI nativa de Windows no permite la primera respuesta en Docker local; se necesita WSL2.
- macOS con Intel requiere compilar desde código fuente.
- Varios harnesses (Codex, Mini SWE Agent, Nooa, OpenCode, Pi, Claude y otros) no tienen imagen publicada; hay que compilar las imágenes de agente localmente.
- No hay pruebas en vivo que desplieguen varios de esos harnesses.

Riesgos:
- `grype-ignore.yaml` ignora varias vulnerabilidades (CVEs, GHSA, GO) con promesa de revisarlas en cada lanzamiento; no se sabe si están parcheadas al momento de usarlo (sin confirmar impacto).
- Los endpoints `example.com` se rechazan como placeholders.
- Los endpoints de bucle (`localhost`, `127.0.0.1`) se aceptan, pero con advertencia: el sandbox no puede alcanzarlos.

## ¿Sirve para sus proyectos?
Sí. Porque es de código abierto, soporta conectores a APIs y modelos propios, y puede usarse en automatizaciones y apps web. Sin embargo, el costo de "IA gratis" depende del endpoint de inferencia que elijan (algunos cobran por uso), y en Windows nativo tienen limitaciones (necesitan WSL2).

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
