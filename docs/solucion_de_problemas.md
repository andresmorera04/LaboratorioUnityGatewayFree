# Solución de problemas

## 1. "No veo modelos de chat en system.ai"

Tu workspace no tiene Unity Gateway en su región, no usa Unity Catalog o no tienes permiso sobre `system.ai`.

- Comprueba la [tabla de regiones](https://docs.databricks.com/aws/en/resources/feature-region-support).
- Pide a un administrador `USE CATALOG` en `system`, `USE SCHEMA` en `system.ai` y `EXECUTE` en los modelos.

## 2. "Escribe en el widget 'Catálogo' un catálogo..."

Tu catálogo por defecto no sirve para crear objetos. Escribe en la casilla **Catálogo** uno donde tengas `USE CATALOG` y `CREATE SCHEMA`.

## 3. HTTP 403 al crear un servicio de modelo

Te falta `CREATE SERVICE` en el esquema, o `EXECUTE` sobre el modelo de destino.

## 4. HTTP 404 justo después de crear un servicio

El cambio aún se está propagando. Espera medio minuto y repite la celda.

## 5. HTTP 429 fuera del módulo 03

Alcanzaste un límite compartido del modelo o la cuota de tu cuenta. Espera un minuto. Si se repite, elige otro modelo en la casilla **Modelo principal**. En Free Edition, si agotas la cuota diaria, el cómputo se detiene hasta que se renueve.

## 6. El modelo responde vacío

Si `finish_reason` es `length`, el modelo gastó los tokens pensando. Sube `max_tokens`.

## 7. Error al crear una política de servicio

Las políticas están en Beta. Un administrador del workspace debe activar la vista previa **Unity Gateway Service Policies** en la página de vistas previas. También necesitas `MANAGE` sobre el servicio, o ser su dueño.

## 8. La política no hace nada

- Espera uno o dos minutos: los cambios no son inmediatos.
- Comprueba que el modo es `ENFORCE` y no `LOG`.
- Un juez con LLM puede no considerar peligroso tu mensaje. Es una opinión de otro modelo, no una regla exacta.

## 9. Las tablas de uso están vacías

Tardan minutos, y la tabla de inferencia hasta una hora. Si aparece un error de permisos, pide `SELECT` sobre `system.ai_gateway`.

## 10. Un servicio MCP aparece como "no disponible"

`dbsql`, `web_search` y `sandbox` están en Beta y pueden requerir que un administrador de la cuenta los active. El módulo 06 funciona sin ellos.

## 11. `ai_query` rechaza mi servicio propio

Es lo esperado según la documentación: `ai_query` acepta los servicios de `system.ai`. Llama al tuyo por HTTP o SDK.
