# Compatibilidad: qué se probó y qué no

Un laboratorio honesto distingue lo que se ejecutó de lo que solo se leyó. Aquí está la diferencia.

## Dónde se ejecutó

| Dato | Valor |
|---|---|
| Workspace | Databricks Free Edition, en AWS |
| Fecha | 25 de diciembre de 2026 |
| Cómputo | Serverless, entorno versión 6 (Spark 4.2.0) |
| Modelos elegidos por detección automática | `gpt-oss-20b` y `gpt-oss-120b` |
| Forma de ejecución | Un trabajo que corre cada módulo completo con `98_comprobar_todo` |

La tabla de resultados se publica al terminar la segunda ejecución completa.

## En otro workspace

No se ha ejecutado en otros workspaces. Esto es lo que, según la documentación oficial, puede cambiar:

| Aspecto | Free Edition | Otros workspaces |
|---|---|---|
| Catálogo | `workspace` ya existe | Escribe el tuyo en la casilla **Catálogo** |
| Modelos | Una selección | Más modelos, según región. El laboratorio los detecta |
| Proveedores externos | Salida a internet restringida | Puedes registrar los tuyos como destino |
| Consola de cuenta | No existe | La necesitas para algunas vistas previas y para presupuestos |
| Rendimiento reservado | No disponible | Disponible como tipo de destino |
| Costo | Cuota diaria gratuita, sin uso comercial | Tokens y cómputo facturables |
| Permisos | Eres administrador | Quizá debas pedirlos: ver abajo |

### Permisos que conviene pedir en una empresa

| Para | Necesitas |
|---|---|
| Todo el laboratorio | `USE CATALOG` y `CREATE SCHEMA` en un catálogo de pruebas |
| Crear servicios de modelo (02 a 05) | `CREATE SERVICE` en el esquema y `EXECUTE` en los modelos de `system.ai` |
| Políticas (04) | La vista previa *Unity Gateway Service Policies*, que activa un administrador del workspace |
| Observabilidad (05) | `SELECT` sobre `system.ai_gateway` |
| Herramientas MCP (06 y 07) | `EXECUTE` en los servicios MCP de `system.ai` |
| Certificar (07) | Permiso para asignar la etiqueta `system.certification_status` |

## Estado de cada función

El producto cambia rápido. Este era su estado según la documentación en la fecha de la prueba:

| Función | Estado |
|---|---|
| Unity Gateway, servicios de modelo, límites | Disponibilidad general |
| Políticas de servicio | Beta |
| Tabla de costo | Beta |
| `genie_one_mcp` | Disponibilidad general |
| `dbsql`, `web_search`, `sandbox` por MCP | Beta |

Antes de usarlo en producción, revisa las [notas de versión](https://docs.databricks.com/aws/en/release-notes/unity-gateway/).
