# Engineering Workflow

Una forma de trabajar con agentes de IA sin terminar trabajando para los agentes.

Empecé a ordenar este flujo porque generar código dejó de ser el problema principal. El problema es saber qué funciona, qué falta, quién lo está verificando y cómo seguir cuando una sesión se queda sin cuota o se interrumpe.

No quiero otro orquestador. Quiero entregar software que pueda probar, mantener y revertir.

La idea es sencilla: un director define el trabajo, un ejecutor implementa, otra ejecución verifica y el director integra. El responsable humano decide el negocio, los permisos nuevos y las operaciones sensibles. Si una sola herramienta basta, se usa una sola.

Este repositorio documenta el método. No instala agentes ni promete autonomía por sí mismo.

Estado: borrador inicial. Las herramientas concretas son intercambiables; los resultados se tienen que demostrar.

Inspiración: [Ponytail](https://github.com/DietrichGebert/ponytail), por su enfoque de resolver el problema con lo mínimo necesario, sin sacrificar corrección.
