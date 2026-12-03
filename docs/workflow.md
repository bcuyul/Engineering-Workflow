# El flujo

La unidad de trabajo es una entrega verificable, no una conversación ni un número de tarjetas.

## Niveles

- **quick:** cambio pequeño, reversible, de bajo riesgo. Contrato breve, prueba focalizada y diff. Un agente puede bastar.
- **standard:** funcionalidad o corrección con dependencias. Contrato, aislamiento, verificación independiente e integración.
- **full:** operaciones críticas, datos sensibles, migraciones o infraestructura. Añadir pruebas negativas, entorno representativo, aprobación de operaciones sensibles, evidencia y reversión ensayada.

Escalar por riesgo, no por cantidad de líneas. Los controles de seguridad nunca se desactivan por elegir quick.

## Responsabilidades

El responsable humano define el problema y autoriza límites. El director descompone, prepara contratos, revisa dependencias, gestiona concesiones dentro de su autoridad e integra. Developer implementa sin ampliar su alcance. Verifier comprueba una revisión identificada en una ejecución separada cuando corresponda. Arquitecto o Sentinel son roles opcionales para riesgos específicos, no pasos obligatorios. El director puede programar cuando la tarea lo justifique, pero debe conservar una comprobación independiente en cambios críticos.

## Ciclo

1. Comprender el sistema, preservar el baseline y definir aceptación.
2. Dividir en unidades útiles. Identificar dependencias y trabajos independientes.
3. Admitir únicamente trabajo Ready, con alcance y autorización.
4. Ejecutar en un espacio aislado cuando haya cambios concurrentes.
5. Entregar el diff y el identificador exacto de la revisión.
6. Verificar esa entrega sin modificarla; si falla, devolverla con evidencia.
7. Integrar y probar el candidato completo.
8. Empaquetar cuando exista una unidad funcional; solicitar aceptación humana solo cuando sea necesaria.
9. Revisar el tablero y continuar.

## Bloqueos

Revisar al iniciar, al recibir una entrega y al producirse un cambio relevante. No hacer polling agresivo. Identificar causa, evidencia, responsable, acción siguiente y criterio de salida. Resolver dentro del alcance; si falta evidencia, crear una tarea de diagnóstico o reutilizar una existente. No inventar tareas para ocupar cupos.

Clasificar: dependencia, evidencia, permiso, revisión, defecto, capacidad, cuota, infraestructura o decisión humana. La capacidad es espera y no consume reintentos. Los fallos reales sí respetan el presupuesto. Las ejecuciones inciertas no liberan recursos automáticamente sin una conciliación acreditada. No borrar historial.

Una revisión del director es trabajo del director, no del usuario. Un bloqueo no paraliza actividades independientes. Si no existe ninguna actividad autorizada, guardar checkpoint y explicar la decisión necesaria.

## Continuidad

Persistir estado en el sistema existente: IDs, revisión base, entregas, dependencias, intentos, autorización, evidencias y próxima acción. Preparar cola suficiente antes de agotar cuota, sin sobreplanificar. Recuperar desde ese estado, no desde recuerdos vagos.

Tras interrupción, comprobar estado de procesos, reservas y entregas antes de reintentar. Nunca inferir éxito por ausencia de proceso. No repetir una operación con efectos si no se conoce su resultado; aplicar reconciliación y claves idempotentes cuando corresponda.

La autonomía tiene límites: una cola preautorizada puede continuar sin director si el runtime lo soporta; no implica que se puedan aprobar permisos nuevos, revisar cambios críticos o desplegar sin autoridad.
