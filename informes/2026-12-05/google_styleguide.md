# google/styleguide

_Se revisaron los cambios: 1 commits, 1 archivos._

EN UNA LÍNEA: Actualización de la guía de estilo de TypeScript de Google con nuevas reglas para escribir tipos explícitos en código que se comparte o exporta.

UTILIDAD: Baja

## Qué es
Es un repositorio de documentación pública donde Google comparte sus manuales de estilo y buenas prácticas para escribir código en distintos lenguajes de programación. En este caso específico, contiene la guía para TypeScript (el lenguaje que añade tipos a JavaScript).

## Qué cambió
Se actualizó el archivo de la guía de TypeScript (`tsguide.md`) con reglas más estrictas para el código que se exporta (funciones, variables o clases que se usan fuera de su archivo):
- **Tipos explícitos obligatorios al exportar:** Exige indicar claramente los tipos de datos y los retornos de las funciones exportadas (incluso si la función no devuelve nada, usando `: void`), alineándose con la función `isolatedDeclarations` de TypeScript.
- **Prohibición de exportar desestructuraciones:** Ya no se permite exportar variables desglosadas directamente (como `export const [a, b] = ...`).
- **Exportación de tipos dependientes:** Si una función pública usa un tipo personalizado, ese tipo también debe exportarse para que otros puedan usarlo.
- **Ajustes en clases:** Los campos públicos de clases exportadas ahora deben especificar su tipo claramente en lugar de dejar que el compilador lo adivine.

## Cosas útiles
- **No hay modelos, APIs ni herramientas para instalar.**
- **Ejemplos de código:** Muestra cómo declarar correctamente tipos en TypeScript si quieres tener un código muy estricto y ordenado (por ejemplo, escribir `export function accion(): void { ... }` en lugar de omitir `: void`).

## Avisos
- **Solo es lectura:** No es software ejecutable, librerías ni paquetes de código; solo es un documento de texto con normas de estilo.
- **No es obligatorio para proyectos personales:** Estas reglas son estándares internos que Google aplica a sus proyectos; no estás obligado a seguirlas en tus desarrollos personales.
- **Costo/Licencia:** Es documentación abierta y gratuita.

## ¿Sirve para sus proyectos?
**No.** 
No ofrece conectores para inteligencia artificial, modelos propios ni funciones automáticas para tus aplicaciones web. Solo te serviría como lectura de consulta teórica si ya programas tus aplicaciones web en TypeScript y quieres copiar el formato exacto en el que los ingenieros de Google escriben sus tipos de datos.
