# NVIDIA/auto-ontology

_Se revisaron los cambios: 2 commits, 5 archivos._

EN UNA LÍNEA: NVIDIA ajustó Auto Ontology para que sus paneles web y de base de datos sean privados por defecto en Kubernetes, con opción de abrirlos manualmente.

UTILIDAD: media

## Qué es
Hechos:
- Auto Ontology es un framework de Python creado por NVIDIA.
- Sirve para crear capas de razonamiento semántico basadas en grafos sobre datos.
- Ayuda a generar consultas de forma determinista, recuperar mejor contexto y hacer más explicable la IA en flujos de trabajo con modelos de lenguaje y agentes.
- El repositorio tiene más de 20 mil estrellas.

Suposiciones:
- Ninguna confirmada en el material.

## Qué cambió
Hechos:
- El servicio del frontend y el de pgAdmin ahora son de tipo ClusterIP por defecto (antes eran NodePort).
- ClusterIP significa que solo se puede acceder desde dentro del clúster; NodePort permite acceder desde fuera mediante un puerto del servidor.
- Se puede volver a NodePort configurando `frontend.service.type=NodePort` y `pgadmin.service.type=NodePort`.
- El puerto NodePort por defecto del frontend es 30000 y el de pgAdmin es 30050.
- Se actualizaron los archivos de instalación Helm y la guía de despliegue para explicar cómo acceder con `kubectl port-forward` o con NodePort.
- En `values.yaml` los valores por defecto de `type` son `ClusterIP` tanto para frontend como para pgAdmin.

Suposiciones:
- El cambio busca mejorar la seguridad por defecto (sin confirmar).

## Cosas útiles
- Comandos de instalación y acceso en `DEPLOYMENT.md`, como `kubectl port-forward svc/frontend 3000:3000`.
- Plantillas de Helm que se pueden copiar y adaptar para servicios de frontend y pgAdmin (`frontend.yaml`, `pgadmin.yaml`, `values.yaml`).
- Licencia Apache-2.0 (se indica en el encabezado de `NOTES.txt`).

## Avisos
Hechos:
- Requiere Kubernetes y Helm para instalarlo según los archivos mostrados.
- Con ClusterIP por defecto, la interfaz web no se expone directamente desde fuera del clúster; se necesita `kubectl port-forward` o un Ingress.
- Si se actualiza desde una versión anterior que usaba NodePort, hay que configurar manualmente `NodePort` para mantener el acceso.
- Licencia: Apache-2.0.

Suposiciones:
- Usar Kubernetes en la nube puede tener costos (sin confirmar).
- El framework es gratuito para uso personal (sin confirmar).

## ¿Sirve para sus proyectos?
No. Los cambios mostrados solo ajustan cómo se exponen las interfaces web en Kubernetes; no incluyen conectores a APIs ni modelos listos para usar. Además, requiere instalar y manejar Kubernetes y Helm, lo cual suele ser demasiado complejo para proyectos personales sencillos de IA gratis, apps web o automatizaciones.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
