# Ready y Done

Una tarea no está lista porque tenga título. Una entrega no está terminada porque compile.

## Definition of Ready

Objetivo y aceptación observables; baseline identificada; dependencias satisfechas; alcance de escritura y datos definidos; responsable; entorno y pruebas disponibles o limitaciones explícitas; presupuesto; autorización válida. Si una prueba indispensable no es viable, preparar su prerrequisito.

## Definition of Done

| Gate | Evidencia mínima según aplique |
|---|---|
| Código | Diff versionado, sin cambios ajenos |
| Funcional | Criterios comprobados y casos límite |
| Pruebas | Comandos, cantidad real de casos, resultados y entorno |
| Integración | Candidato completo, dependencias e interfaces |
| Seguridad | Autorización, validación, aislamiento, secretos y negativos relevantes |
| Infraestructura | Configuración, instalación, permisos, versiones y recursos |
| Operación | Flujo representativo, observabilidad y recuperación |
| UI | Capturas o ejecución de la interfaz real en tamaños relevantes |
| Entrega | Instrucciones reproducibles, versión, limitaciones y rollback |

No todos los gates requieren una infraestructura nueva. Justificar N/A. Una prueba obligatoria NOT RUN o FAIL impide declarar Done; una excepción formal no se convierte en PASS.

## Estados

Implementado → verificado → integrado → validado operacionalmente → listo para aceptación → desplegado. Mantener estados explícitos; una tarjeta de implementación puede cerrar sin que la funcionalidad completa esté aceptada. Despliegue no equivale a aceptación ni prueba de salud.

PASS significa que se ejecutó y satisfizo la prueba. FAIL significa que se ejecutó y no cumplió. NOT RUN significa que no se ejecutó, incluso por dependencia o entorno ausente. N/A requiere justificación. Cero pruebas ejecutadas nunca es PASS de un gate de pruebas.

## Evidencia y revisión

Vincular cada resultado al commit o hash, entorno, comando, exit code, cantidad de casos y salida sanitizada. Una prueba sintética no acredita cobertura real. Repetir pruebas relevantes si cambia el candidato después de verificarlo. El verificador no debe corregir silenciosamente la entrega que certifica.

En full, comprobar casos negativos y regresiones de operaciones críticas; ensayar reversión en entorno aislado. No exigir una prueba destructiva en producción.

Agrupar historias en entregas útiles. Usar [plantilla de entrega](../templates/delivery.md). Publicar solo evidencia autorizada y sin datos sensibles.
