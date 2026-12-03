# Por qué separar las responsabilidades

No empecé con la idea de hacer un sistema multiagente. Empecé con un problema: tengo varias cosas que desarrollar, las sesiones son finitas y una respuesta que dice «listo» no prueba que el sistema esté listo.

Con una sola sesión es fácil mezclar planificación, código, validación y despliegue. Cuando se acaba la cuota, se pierde contexto o aparece un bloqueo, termino coordinando manualmente. Tampoco quiero gastar el modelo que mejor me ayuda a tomar decisiones en todas las correcciones rutinarias.

## Alternativas

| Opción | Cuándo la elegiría | Qué comprobaría |
|---|---|---|
| Un agente y Git | Cambios simples o trabajo individual | Pruebas, alcance y recuperación |
| Solo Orca | Cuando el centro del trabajo sean sesiones, revisión y worktrees | Que su configuración cubra cola, dependencias, ejecución y evidencia requeridas |
| Solo Hermes | Cuando la ejecución autónoma y el tablero sean suficientes | Que cubra dirección, aislamiento, revisión e integración requeridos |
| Orca + Hermes | Cuando necesito separar dirección interactiva de ejecución persistente | Que los límites, permisos y resultados sean coherentes entre ambos |

Esta tabla describe decisiones de diseño de mi flujo, no una comparación exhaustiva de las capacidades actuales de los productos. No necesito afirmar que una herramienta carece de una función para justificar que yo la use de otra manera.

## Qué aporta cada capa

- **Orca:** espacio de trabajo del director, sesiones, ramas y worktrees. No es necesario duplicar esas funciones.
- **Hermes:** ejecución de tareas, dependencias y continuidad del trabajo admitido. No debe autoautorizarse.
- **Engineering-Agents:** integración y controles específicos de mi instalación: concesiones, reservas compartidas, verificación de entregas y recuperación. Debe reutilizar las capacidades nativas antes de extenderlas.
- **Engineering-Reliability:** prácticas de ingeniería y verificación. No otro tablero.
- **Engineering-Workflow:** decisiones y reglas de trabajo independientes del runtime. No ejecuta nada por sí mismo.

Codex y Claude pueden ejercer dirección o ejecución. OpenCode puede ser un proveedor de ejecución según la configuración y el presupuesto. Los roles no son marcas.

## Complejidad que sí pago

Una reserva compartida evita que dos sistemas crean tener el último cupo. Un contrato evita que un worker cambie archivos no autorizados. Un recibo vinculado a una entrega evita confundir una sesión que terminó con una prueba que pasó. Un checkpoint evita reconstruir todo al día siguiente.

Estas capas existen por problemas concretos, no por completar un diagrama. Un límite alcanzado debe producir espera, no un fallo ficticio. Una ejecución interrumpida sin evidencia terminal debe permanecer incierta hasta conciliarla. Una prueba con cero casos ejecutados no acredita nada.

## Complejidad que no pago

No quiero un tercer tablero, otro scheduler, perfiles sin uso, agentes que se revisan mutuamente en bucle ni un servicio que replique lo que Git ya hace. Tampoco quiero que un framework de agentes se convierta en el proyecto principal.

El coste real de una combinación incluye mantenimiento, latencia, sincronización, puntos de fallo, consumo y tiempo humano. Separar un verificador no garantiza independencia perfecta: los modelos pueden compartir errores y las pruebas pueden ser insuficientes.

## Regla de salida

Si una herramienta cubre los mismos requisitos con menos componentes, migrar hacia ella. Antes de migrar, probar en un proyecto sintético: aislamiento, permisos, dependencia automática, verificación, recuperación y coste. Mantener una única fuente de verdad por estado. No usar dos colas para la misma tarea.

Eliminar componentes cuando su valor no pueda demostrarse. Medir antes y después conforme a [medición](measurement.md).
