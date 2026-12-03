# Adaptar, no duplicar

El método funciona con Git y personas. Los agentes son una opción de ejecución. No hay un instalador universal en esta versión.

## Orca y Hermes

En mi configuración objetivo, Orca mantiene sesiones y worktrees; Hermes recibe contratos y ejecuta las tareas admitidas. El adaptador existente es responsable de concesiones, capacidad compartida, recibos y conciliación. Reutilizarlo, no crear otro dispatcher.

Antes de usar esta combinación en un proyecto, comprobar:

- Cada tarea tiene un ID estable, baseline, dependencias y autorización.
- Una entrega identifica los archivos y la revisión que se verificará.
- El verificador recibe esa revisión y devuelve evidencia de ejecución.
- La capacidad compartida impide sobreasignación; la saturación no consume intentos.
- Los reinicios no duplican efectos ni acreditan éxitos sin recibo.
- El director puede recuperar el estado sin pedir al humano que reconstruya la historia.

Estas son condiciones de integración, no garantías de una versión concreta de Orca o Hermes.

## Codex, Claude y OpenCode

Asignar el modelo de dirección según capacidad y coste. Delegar trabajo rutinario a un ejecutor autorizado. No confundir el proveedor con el rol. Los bucles de objetivos son opcionales, con presupuesto, alcance y condición de salida; deben poder terminar de forma segura si el juez no está disponible.

Usar el mecanismo de instrucciones que soporte cada cliente. Para empezar, indicar la ruta de AGENTS.md o de la skill en un clon local, sin instalación global. Verificar la compatibilidad antes de registrar perfiles o copiar configuración. No asumir que leer un archivo activa una skill.

## Prueba de incorporación

Ejecutar el [ejemplo sintético](../examples/synthetic/README.md) primero. Acreditar el flujo normal, un fallo real, espera por capacidad si aplica y una interrupción recuperable. No usar datos productivos. Si una sola herramienta cubre el caso, no añadir otra.
