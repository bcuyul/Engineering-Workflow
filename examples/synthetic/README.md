# Ejemplo: inventario ficticio

Escenario didáctico, no ejecución acreditada.

Una pequeña aplicación registra existencias de piezas ficticias. Queremos impedir que una salida deje stock negativo. No se usan nombres de clientes ni información real.

Contrato: modificar únicamente el servicio de stock y sus pruebas, desde una revisión identificada. Aceptación: salida válida reduce stock, salida excesiva se rechaza sin cambios, dos solicitudes simultáneas no dejan stock negativo si el motor admite concurrencia. No cambiar el esquema sin autorización.

Developer implementa. Verifier ejecuta pruebas sobre la revisión exacta. El director integra y verifica la aplicación. Si no existe base de prueba, el bloqueo es preparar un entorno desechable, no declarar PASS. Si la modificación es trivial y no concurrente, quick puede ser suficiente; justificar el nivel.

Prueba de continuidad opcional: interrumpir una ejecución sintética autorizada, comprobar estado y retomar sin duplicar efectos. Si hay varios workers, probar que el siguiente espera capacidad.

Resultado de este ejemplo en v0.1: NOT RUN. No incluye aplicación ejecutable ni cifras de rendimiento.
