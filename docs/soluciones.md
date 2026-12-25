# Soluciones de los ejercicios

Intenta cada ejercicio antes de mirar. Todas suponen que ya ejecutaste las celdas anteriores del módulo.

## Módulo 01. Cambiar el mensaje de sistema

```python
SISTEMA = "Eres un agente de soporte. Antes de ayudar, pide siempre el número de pedido, con amabilidad."
print(preguntar(MODELO, "Mi licuadora no enciende.", sistema=SISTEMA))
```

**Por qué funciona:** el mensaje de sistema fija el comportamiento y el del usuario trae el caso. Sirve para dar estilo, no seguridad: para impedir algo de verdad usa una política (módulo 04).

## Módulo 02. Cambiar de modelo sin tocar la aplicación

```python
crear_servicio("asistente", {"routing": {"destinations": [destino(MODELO_ALTERNO, "unico", 100)]}})
time.sleep(20)
print(preguntar(ASISTENTE, "Hola", detalle=True)["modelo_que_respondio"])
```

**Por qué funciona:** la aplicación sigue llamando a `ASISTENTE`. Solo cambió lo que hay detrás.

## Módulo 03. Limitar por tokens

```python
crear_servicio("asistente_limitado", {
    "routing": {"destinations": [destino(MODELO, "principal", 100)]},
    "rate_limits": [{"key": "RATE_LIMIT_KEY_USER_DEFAULT",
                     "renewal_period": "RATE_LIMIT_RENEWAL_PERIOD_MINUTE",
                     "tokens": 500}],
})
time.sleep(65)   # empieza con un minuto limpio
for i in range(5):
    r = preguntar(LIMITADO, "Escribe un cuento de 300 palabras.", detalle=True, max_tokens=1500)
    print(i, r["http"], r["tokens"])
```

**Qué observar:** en la prueba pasaron las dos primeras, con 1610 tokens cada una, y las tres siguientes recibieron `429`. Parece un error, pero no lo es: el gateway anota el consumo después de responder, así que el límite frena las llamadas siguientes, no la que lo supera. Si todas te dan `429`, aún cuenta el consumo del minuto anterior: espera un minuto y repite.

## Módulo 04. Exigir una etiqueta

```python
spark.sql("""
CREATE OR REPLACE FUNCTION exigir_equipo(event VARIANT) RETURNS VARIANT LANGUAGE SQL RETURN
  CASE WHEN event:type::string = 'request' AND ISNULL(event:context.request_tags.equipo)
       THEN to_variant_object(named_struct('result', 'DENY',  'reason', 'Falta la etiqueta equipo.'))
       ELSE to_variant_object(named_struct('result', 'ALLOW', 'reason', '')) END
""")
crear_politica(PROTEGIDO, "exigir_equipo",
               {"custom": {"sql_function": {"function_name": f"functions/{BASE}.exigir_equipo"}}},
               fases=["PRE_CALL", "POST_CALL"], orden=1)
time.sleep(120)
print(preguntar(PROTEGIDO, "Hola", detalle=True)["politica"])
print(preguntar(PROTEGIDO, "Hola", detalle=True, etiquetas={"equipo": "soporte"})["texto"])
```

**Por qué `ISNULL(...)` sin convertir a texto:** el gateway no ejecuta la función como SQL normal, la traduce a un lenguaje de reglas más pequeño. La función con `::string IS NULL` se crea sin problema, pero el gateway la rechaza con un `400` al conectar la política. La lista de lo que admite está en la [referencia de funciones para políticas](https://docs.databricks.com/aws/en/data-governance/unity-catalog/service-policies/policy-function-reference).

**Para qué sirve en la vida real:** ninguna llamada queda sin equipo. Ten en cuenta que la etiqueta la escribe quien llama: ordena el gasto, no demuestra identidad.

## Módulo 05. Las cinco llamadas más lentas

```sql
SELECT event_time, service_name, latency_ms, total_tokens
FROM system.ai_gateway.usage
WHERE event_time >= current_date()
ORDER BY latency_ms DESC
LIMIT 5
```

## Módulo 06. Una pregunta de dos pasos

```python
print(agente("¿Cuál es el producto más vendido en unidades y en qué región se vende más?"))
```

La respuesta correcta es **Licuadora** (13 unidades frente a 7 cafeteras) y **Norte** (9 de esas 13). El modelo puede resolverlo con dos consultas o con una que agrupe por producto y región. Las dos son válidas.

## Módulo 07. Una medida nueva

Vuelve a crear la vista con esta medida al final de `measures`:

```yaml
  - name: pedido_promedio
    expr: AVG(monto) FILTER (WHERE estado <> 'DEVUELTO')
    display_name: Pedido promedio
    synonyms: [ticket promedio, compra media]
```

```sql
SELECT mes, MEASURE(pedido_promedio) AS pedido_promedio
FROM metricas_pedidos GROUP BY mes ORDER BY mes
```

Enero da 275, febrero 200 (el pedido de 160 fue devuelto) y marzo 300.
