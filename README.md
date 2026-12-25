# Laboratorio Práctico Unity Gateway

Aprende cómo funciona, cómo se opera y cómo se configura **Unity Gateway** en Databricks, paso a paso y practicando. Está escrito para personas técnicas que todavía no han tenido oportunidad de usarlo.

Se probó en **Databricks Free Edition** ([qué se ejecutó y qué no](docs/compatibilidad.md)) y está pensado para llevarlo a cualquier workspace con Unity Catalog: detecta solo tu catálogo y los modelos que tienes disponibles.

> **Unity Gateway en una frase:** es la puerta única por la que pasa todo el tráfico de IA (modelos, agentes y herramientas), y ahí mismo decides quién entra, cuánto consume, qué se bloquea y qué queda registrado.

```mermaid
flowchart LR
    A[Notebook, aplicación o agente] --> G
    subgraph G[Unity Gateway]
        direction TB
        P[Permisos] --> L[Límites de uso] --> S[Políticas] --> R[Reparto y respaldo]
    end
    R --> M1[Modelo principal]
    R --> M2[Modelo alterno]
    G --> H[Herramientas MCP]
    H --> O[Unity Ontology y tus datos]
    G -.registra.-> T[(Uso, costo y conversaciones)]
```

En documentación anterior lo verás como *Databricks AI Gateway* o *Unity AI Gateway*. Es el mismo producto.

## Qué vas a aprender

| Módulo | Pregunta que responde | Python | SQL | Tiempo |
|---|---|:-:|:-:|---|
| [00. Configuración](notebooks/00_configuracion.ipynb) | ¿Qué puedo usar en mi workspace? | Sí | Sí | 5 min |
| [01. Primera llamada](notebooks/01_primera_llamada.ipynb) | ¿Cómo llamo a un modelo por el gateway? | Sí | Sí | 10 min |
| [02. Servicios de modelo](notebooks/02_servicios_de_modelo.ipynb) | ¿Cómo cambio de modelo sin tocar la aplicación? | Sí | | 15 min |
| [03. Límites de uso](notebooks/03_limites_de_uso.ipynb) | ¿Cómo evito que alguien consuma de más? | Sí | | 10 min |
| [04. Políticas de servicio](notebooks/04_politicas_de_servicio.ipynb) | ¿Cómo oculto datos sensibles y bloqueo temas? | Sí | Sí | 15 min |
| [05. Observabilidad](notebooks/05_observabilidad.ipynb) | ¿Quién usó qué, cuánto costó y qué se dijo? | Sí | Sí | 10 min |
| [06. Herramientas MCP](notebooks/06_herramientas_mcp.ipynb) | ¿Cómo da un agente uso a mis datos con control? | Sí | Sí | 15 min |
| [07. Unity Ontology](notebooks/07_unity_ontology.ipynb) | ¿Cómo entiende la IA mi negocio? | Sí | Sí | 15 min |
| [98. Comprobar todo](notebooks/98_comprobar_todo.ipynb) (opcional) | ¿Funciona el laboratorio en este workspace? | Sí | Sí | 10 min |
| [99. Limpieza](notebooks/99_limpieza.ipynb) | ¿Cómo borro todo lo que creé? | Sí | | 2 min |

Cada módulo sigue el mismo orden: **el problema, la idea, los pasos, una comprobación, un ejercicio y lo que te llevas**. Son independientes, así que puedes repetir uno sin rehacer los demás.

## Requisitos

- Un workspace de Databricks con Unity Catalog. Sirve la [Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition), que no tiene costo.
- Cómputo **serverless** para notebooks.
- Un catálogo donde puedas crear un esquema. En Free Edition ya tienes `workspace`.
- Una región donde esté disponible Unity Gateway. Revisa la [tabla de regiones](https://docs.databricks.com/aws/en/resources/feature-region-support).

No necesitas crear tokens, instalar paquetes ni tener datos propios. Todos los datos son inventados.

## Cómo empezar

1. En Databricks, abre **Workspace**, entra en tu carpeta y elige **Create**, luego **Git folder**.
2. Pega la dirección de este repositorio y confirma.
3. Abre `notebooks/00_configuracion`, elige **Serverless** y ejecuta las celdas una por una.
4. Sigue los módulos en orden, del 01 al 07.
5. Al terminar, ejecuta `99_limpieza`.

**En un workspace de empresa**, escribe tu catálogo en la casilla *Catálogo* que aparece arriba de cada notebook. El resto se detecta solo.

## Qué crea en tu workspace

Todo queda dentro de un único esquema, `lab_unity_gateway`: cuatro servicios de modelo, tres políticas, una función, una vista y unas pocas tablas pequeñas. No modifica nada fuera de él. Hace llamadas cortas a modelos, que consumen tu cuota gratuita en Free Edition o tokens facturables en otros workspaces.

## Documentos de apoyo

- [Compatibilidad](docs/compatibilidad.md): qué se probó de verdad y qué se apoya en la documentación.
- [Solución de problemas](docs/solucion_de_problemas.md): los errores más comunes y cómo resolverlos.
- [Soluciones de los ejercicios](docs/soluciones.md)
- [Glosario](docs/glosario.md)

## Fuentes oficiales

Consultadas el 25 de diciembre de 2026.

- [Unity Gateway](https://docs.databricks.com/aws/en/ai-gateway/) y su [inicio rápido](https://docs.databricks.com/aws/en/unity-gateway/quickstart)
- [Consultar servicios de modelo](https://docs.databricks.com/aws/en/ai-gateway/query-model-services) y [crearlos](https://docs.databricks.com/aws/en/ai-gateway/create-model-services)
- [Reparto de tráfico y respaldo](https://docs.databricks.com/aws/en/ai-gateway/configure-traffic-splitting)
- [Límites de uso](https://docs.databricks.com/aws/en/ai-gateway/rate-limits)
- [Políticas de servicio](https://docs.databricks.com/aws/en/data-governance/unity-catalog/service-policies/)
- [Tabla de uso](https://docs.databricks.com/aws/en/ai-gateway/usage-tracking), [tabla de costo](https://docs.databricks.com/aws/en/ai-gateway/cost-table) y [tablas de inferencia](https://docs.databricks.com/aws/en/ai-gateway/inference-tables)
- [Servicios MCP incluidos](https://docs.databricks.com/aws/en/agents/mcp-tools/built-in-mcp-services)
- [Unity Ontology](https://docs.databricks.com/aws/en/unity-ontology/) y [vistas de métricas](https://docs.databricks.com/aws/en/uc-semantics/metric-views/yaml-reference)
- [Limitaciones de Free Edition](https://docs.databricks.com/aws/en/getting-started/free-edition-limitations)

## Licencia

[MIT](LICENSE). Este laboratorio es material educativo independiente y no es un producto oficial de Databricks.
