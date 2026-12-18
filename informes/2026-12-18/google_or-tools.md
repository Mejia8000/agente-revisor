# google/or-tools

_Se revisaron los cambios: 1 commits, 4 archivos._

EN UNA LÍNEA: Google actualizó las validaciones de su librería OR-Tools para .NET, enfocándose en problemas de rutas y asignaciones.
UTILIDAD: media

## Qué es
Hechos:
- OR-Tools es una colección de herramientas de Google para investigación de operaciones (optimización, rutas, programación).
- El repositorio tiene 14.683 estrellas.
- El cambio más reciente mostrado es un rework de la parte de .NET (C#) del módulo de routing.

## Qué cambió
Hechos:
- Se agregaron pruebas en C# que rechazan soluciones iniciales parciales, sin valores asignados o con índices fuera de rango en la función SolveModelWithSat.
- Se agregaron controles para lanzar InvalidOperationException si se llaman funciones como AddResourceGroup, AddDisjunction, AssignmentToRoutes o CompactAssignment antes o después de cerrar el modelo, según corresponda.
- Se agregó la función CheckAssignmentRoutesBound para verificar que una asignación de rutas pertenezca al solucionador correcto, que sus índices estén dentro del rango y que no tenga ciclos.
- Se corrigió la validación de índices en IndexManager para lanzar error cuando un índice está fuera de rango.
- Se eliminaron directivas que exponían ciertas funciones a C# (AddResourceGroup, SetMaximumNumberOfActiveVehicles, SetPickupAndDeliveryPolicyOfAllVehicles).
- Se hicieron cambios menores de formato en el código de envoltura para C#.

Suposiciones:
- Estos cambios hacen que la librería sea más segura al evitar errores comunes al usar .NET (sin confirmar).
- El rework de .NET está listo para usarse en proyectos reales (sin confirmar).

## Cosas útiles
- Ejemplos de código de prueba en C# que muestran cómo usar SolveModelWithSat y cómo capturar excepciones como ArgumentException e InvalidOperationException.
- Lógica de validación de asignaciones de rutas que se puede reutilizar para evitar ciclos o índices inválidos en proyectos propios.
- Funciones de envoltura (wrapper) para conectar C++ con C#.

## Avisos
- Se requiere conocimiento de C# y .NET para usar estos cambios.
- Es una librería de optimización operativa, no un modelo de inteligencia artificial generativa.
- Algunas funciones solo se pueden llamar antes o después de cerrar el modelo; usarlas en el momento incorrecto genera una excepción.
- Este material no muestra información sobre licencia, costos ni límites de uso.

## ¿Sirve para sus proyectos?
No. Los proyectos descritos se centran en IA gratis, conectores a APIs, modelos propios, apps web y automatizaciones generales. OR-Tools sirve para optimizar rutas y logística, no para IA ni conectores de IA. Solo sería útil si una automatización necesita específicamente planificar rutas o asignar recursos.

_(Informe hecho por nvidia/nemotron-3.5-super-vl:free, respaldo)_
