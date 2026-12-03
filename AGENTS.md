# Trabaja para entregar, no para mover tarjetas

- Lee el objetivo, el estado actual y las reglas del proyecto antes de tocar código.
- Elige el flujo más pequeño que cubra el riesgo. No agregues agentes ni infraestructura por defecto.
- Conserva las funciones existentes. No refactorices por gusto.
- Define alcance, archivos, dependencias y aceptación antes de delegar.
- Usa TDD cuando sea pertinente; reproduce el fallo antes de corregirlo.
- Verifica con ejecución real. Un test no descubierto no es un PASS.
- Separa implementación de verificación cuando el riesgo lo amerite.
- Revisa los bloqueos y sus dependencias; no esperes una orden para cada paso autorizado.
- No amplíes tus propios permisos. No expongas secretos ni datos personales. No cambies producción sin autorización.
- Trabaja con presupuestos y límites explícitos. No actives gasto adicional por tu cuenta.
- Deja un checkpoint con commits, pruebas, límites y siguientes acciones antes de terminar.
- Entrega una versión que se pueda probar. No declares una funcionalidad validada si su prueba obligatoria no se ejecutó.

Consulta [flujo](docs/workflow.md), [calidad](docs/quality.md) y [políticas](docs/policies.md). Las reglas de seguridad y autorizaciones del proyecto prevalecen. Si hay conflicto, detén solo la operación afectada y continúa lo que sea seguro.
