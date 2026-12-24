# google/skills

_Se revisaron los cambios: 1 commits, 3 archivos._

EN UNA LÍNEA: Se actualizó la documentación de LiteRT para Google Tensor reemplazando una extensión obsoleta por otra para conectar teléfonos Pixel remotos en Google Cloud.

UTILIDAD: Baja

## Qué es
Es parte del repositorio `google/skills`, el cual contiene instrucciones y herramientas para que agentes de inteligencia artificial interactúen con tecnologías de Google. Este archivo específico (`litert-google-tensor`) explica cómo compilar, evaluar y probar modelos de inteligencia artificial en procesadores Google Tensor (teléfonos Pixel).

## Qué cambió
- La versión de la guía `litert-google-tensor` subió de 2.0.1 a 2.0.2.
- Se cambió el nombre de la habilidad encargada de gestionar teléfonos remotos: antes usaba `developer-device-platform-basics` (marcada como obsoleta) y ahora usa `developer-device-platform-device-streaming`.
- Se actualizaron las instrucciones y comandos que indican al agente cómo reservar y conectar dispositivos Pixel remotos mediante ADB (herramienta de depuración de Android) a través de la plataforma en la nube de Google.

## Cosas útiles
- Comando para añadir la habilidad actualizada en entornos compatibles:
  ```bash
  npx skills add google/skills --skill developer-device-platform-device-streaming
  ```
- No se añadieron modelos, APIs gratis ni código reutilizable para aplicaciones generales en este cambio.

## Avisos
- **Costos:** El uso de teléfonos remotos a través de Developer Device Platform (DDP) requiere un proyecto de Google Cloud con tarjeta de crédito o facturación activa y genera cobros por tiempo de uso.
- **Requisitos de hardware:** Las pruebas locales requieren teléfonos físicos específicos (Pixel 10 u 11, según la tabla de documentación) o conexión remota mediante Google Cloud.
- **Riesgos operativos:** La documentación advierte no ejecutar `adb kill-server` para cerrar conexiones remotas y vigilar la cancelación manual de las sesiones para evitar cobros innecesarios si la sesión queda abierta.

## ¿Sirve para sus proyectos?
No. El cambio consiste únicamente en la corrección de un enlace/nombre interno de una herramienta para alquilar teléfonos Pixel remotos de pago en Google Cloud. No ofrece modelos de IA gratuitos, conectores para servicios web ni utilidades aplicables a automatizaciones o proyectos personales sin costo.
