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

## Resultados

Tres rondas el mismo día. La primera descubrió un fallo en el módulo 04, que se corrigió; las dos siguientes completaron los ocho módulos. La última empezó desde cero: borró todo con `99_limpieza`, clonó este repositorio como carpeta Git y ejecutó los notebooks publicados. Los números cambian un poco en cada ejecución; lo que importa es que se cumpla la comprobación.

| Módulo | Qué se comprobó | Resultado |
|---|---|---|
| 00 | Modelos, servicios MCP y tablas de uso y costo visibles | 11 modelos y 13 servicios MCP |
| 01 | Llamada por HTTP, `ai_query` en SQL y embeddings | Reclamos clasificados como ENTREGA, PRODUCTO y COBRO |
| 02 | Crear el servicio, repartir tráfico y dar `EXECUTE` | El tráfico se repartió entre los dos modelos: 6 y 4 respuestas, más dos `429` del modelo compartido |
| 03 | Límite de peticiones por minuto y reintento | Las 3 primeras pasan, las 7 siguientes reciben `429` y el reintento con espera funciona |
| 04 | Ocultar un correo, bloquear un tema y frenar una manipulación | `ana.perez@example.com` llega como `[EMAIL_ADDRESS]`; las otras dos se bloquean con su motivo |
| 05 | Consumo por equipo y conversaciones guardadas | Datos disponibles a los pocos minutos: soporte 2 llamadas y 581 tokens; ventas 1 llamada y 360 tokens. Las conversaciones llegaron en las dos primeras rondas; en la última, con la tabla recién creada, aún no habían llegado al terminar el módulo |
| 06 | Herramientas MCP, pregunta a Genie y agente propio | Norte 610 y Sur 600, por Genie y por `dbsql`; el agente responde Norte |
| 07 | Métrica oficial, certificación y agente que la usa | 1050, con `MEASURE(ingreso_neto)` |
| 99 | Borrar lo creado | Se borran servicios, políticas, vista, funciones y tablas |

Las siete **soluciones de los ejercicios** también se ejecutaron. Cinco funcionaron a la primera; las de los módulos 03 y 04 se corrigieron y se volvieron a probar.

### Lo que no se llegó a demostrar

| Qué | Por qué |
|---|---|
| El **respaldo** en acción (02) | Se configura y se verifica que quedó guardado, pero no se puede tumbar un modelo de Databricks para verlo actuar. El comportamiento se describe según la documentación |
| Encontrar la **métrica nueva** con `ontology_search` (07) | La búsqueda funciona, pero un objeto recién creado tarda en indexarse y no apareció durante la prueba |
| Permisos entre **varias personas** (02) | Free Edition se probó con un solo usuario, que además es administrador |

### Detalles que solo se ven probando

- Una política con función SQL debe conectarse a las dos fases; con solo `PRE_CALL` la API responde `400`.
- Las funciones de política admiten solo una parte de SQL. Una función puede crearse bien y ser rechazada al conectarla.
- El modelo rechaza repetir un número de tarjeta por su cuenta, así que la prueba de ocultamiento usa un correo inventado.
- Un `429` aislado puede aparecer en cualquier módulo si el modelo compartido está ocupado. Repite la celda.
- En Free Edition, `dbsql` ofreció `execute_sql` y `poll_sql_result`, sin la variante de solo lectura que menciona la documentación. El módulo 06 prefiere esa variante cuando existe.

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
