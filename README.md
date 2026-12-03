# Engineering Workflow

Una forma de trabajar con agentes de IA sin terminar trabajando para los agentes.

Empecé a ordenar este flujo porque generar código dejó de ser el problema principal. El problema es saber qué funciona, qué falta, quién lo verifica y cómo seguir cuando una sesión se queda sin cuota o se interrumpe.

No quiero otro orquestador. Quiero entregar software que pueda probar, mantener y revertir.

## La idea

Un director define el trabajo. Un ejecutor implementa. Una segunda ejecución verifica. El director integra y entrega. Yo intervengo cuando hay una decisión de negocio, un permiso nuevo o un riesgo que no corresponde delegar.

No necesito cuatro agentes para cambiar un texto. Sí necesito más control cuando una modificación afecta una base de datos, una integración o un sistema que otras personas utilizan.

```mermaid
flowchart TD
    A[Objetivo] --> B[Director: contrato y alcance]
    B --> C[Developer]
    C --> D[Verifier]
    D -->|Evidencia suficiente| E[Integración y pruebas del sistema]
    D -->|Falla| B
    E --> F[Entregable]
    B -->|Decisión fuera de alcance| G[Responsable humano]
    G --> B
    F --> H[Siguiente historia]
    H --> B
```

## ¿Por qué no hacerlo todo en Orca o todo en Hermes?

Porque en mi flujo actual resuelven necesidades distintas. Orca es mi espacio de dirección, sesiones y worktrees. Hermes es donde dejo trabajo ejecutable con dependencias y continuidad. Engineering-Agents conecta los límites y las entregas de ambos. Engineering Workflow define las reglas que deberían seguir, incluso si mañana reemplazo las herramientas.

No sostengo que Orca o Hermes sean incapaces de asumir ambos roles. Si uno resuelve el flujo completo con los mismos controles, prefiero eliminar la integración sobrante. La combinación tiene un coste de mantenimiento y debe ganarse su lugar.

La explicación completa, alternativas y criterios de salida están en [Arquitectura y decisiones](docs/architecture.md).

## Cómo empezar

1. Leer [el flujo](docs/workflow.md).
2. Elegir el nivel quick, standard o full según el riesgo.
3. Usar [el contrato](templates/task.md) y trabajar sobre una versión identificada.
4. Aplicar [Definition of Done](docs/quality.md).
5. Entregar [evidencia reproducible](templates/delivery.md), no solo una tarjeta cerrada.

Para agentes: [AGENTS.md](AGENTS.md) y [skill](skills/engineering-workflow/SKILL.md). Cargar solo las instrucciones necesarias.

## Documentación

| Documento | Para qué sirve |
|---|---|
| [Arquitectura](docs/architecture.md) | Justificar las capas y saber cuándo quitarlas |
| [Flujo de trabajo](docs/workflow.md) | Dirección, roles, dependencias y continuidad |
| [Calidad](docs/quality.md) | Ready, Done, integración y aceptación |
| [Políticas](docs/policies.md) | Seguridad, datos, permisos, cuotas e infraestructura |
| [Integraciones](docs/integrations.md) | Adaptar el método a herramientas existentes |
| [Medición](docs/measurement.md) | Comprobar si el método aporta valor |
| [Roadmap](ROADMAP.md) | Qué falta y qué no construir todavía |
| [Ejemplo](examples/synthetic/README.md) | Un caso pequeño, sin información real |

## Estado

Borrador v0.1 de la metodología. No es un runtime ni instala agentes. Las prácticas nacen de problemas observados al trabajar con agentes; no hay todavía un benchmark público que demuestre ahorro, superioridad o autonomía completa.

La inspiración de Ponytail es hacer lo necesario, no construir por construir. La metodología debe cumplir esa misma regla.

No publicar información interna, secretos ni datos reales. Licencia pendiente de decisión del propietario.
