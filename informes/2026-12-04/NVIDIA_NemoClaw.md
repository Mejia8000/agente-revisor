# NVIDIA/NemoClaw

_Se revisaron los cambios: 3 commits, 24 archivos._

EN UNA LÍNEA: Actualización interna de seguridad que renueva librerías de OpenSSL y ajusta las revisiones automáticas de dependencias en NemoClaw.

UTILIDAD: Baja

## Qué es
NemoClaw es un sistema desarrollado por NVIDIA para ejecutar agentes de inteligencia artificial (como Hermes, OpenClaw o agentes de LangChain) de forma segura dentro de contenedores aislados ("NVIDIA OpenShell") utilizando inferencia gestionada.

## Qué cambió
- **Actualización de OpenSSL:** Se actualizaron las librerías de seguridad de Debian (`libssl-dev` y `libssl3t64`) a una versión más reciente (`3.5.10`) dentro de las imágenes base de Docker de varios agentes (Hermes, Pi, LangChain).
- **Control de dependencias npm:** Se agregó un archivo y lógica para gestionar excepciones de seguridad en Node.js relacionadas con la librería `tar` versión 8 (`ci/npm-audit-exceptions-tar8.json`).
- **Pruebas y firmas internas:** Se actualizaron identificadores criptográficos (hashes SHA-256) y pruebas automatizadas del sistema de integración continua.

## Cosas útiles
- En este cambio puntual no hay modelos nuevos, APIs gratuitas ni código reutilizable para proyectos externos; son ajustes de mantenimiento interno.

## Avisos
- **Requisitos:** Requiere entornos basados en Docker y Debian, además del ecosistema de NVIDIA.
- **Costos y límites:** Está pensado para operar con inferencia gestionada de NVIDIA, lo cual podría implicar costos o hardware especializado de la marca (*sin confirmar* precios exactos).
- **Licencia:** El código nuevo incluye encabezados con licencia Apache 2.0.

## ¿Sirve para sus proyectos?
No. Tu enfoque son proyectos personales con IA gratis, conectores a APIs, apps web y automatizaciones. NemoClaw es una herramienta orientada a la infraestructura empresarial de NVIDIA para aislar agentes en contenedores, y esta actualización contiene únicamente cambios de mantenimiento interno (parches de seguridad y scripts de prueba) que no te aportan funciones prácticas directas.
