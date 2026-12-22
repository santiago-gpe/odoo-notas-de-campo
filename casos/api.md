# Casos: API (XML-RPC / JSON-RPC)

Problemas reales al consultar Odoo desde scripts externos, con lo que se comprobó y el camino que funcionó.

### `search_read` falla siempre con `IndexError`, aunque el dominio esté vacío
**Versión:** Odoo 17
**Síntoma:** en una base de pruebas, `search_read` devolvía `IndexError: tuple index out of range` (dentro de `osv/expression.py`) con cualquier dominio, incluso `[]` o `[('id','>',0)]`.
**Causa:** no se determinó. No era el dominio: con los mismos dominios, `search`, `read`, `search_count` y `read_group` funcionaban bien.
**Cómo se comprobó:** se repitió la misma consulta con los cinco métodos sobre el mismo modelo.
**Qué hacer / qué no funcionó:** `search` para traer los ids y luego `read` por lotes de 1.000 a 2.000 ids. No vale la pena depurar el dominio.

### `read_group` no agrupa por campos que dependen de la compañía
**Versión:** Odoo 17
**Síntoma:** agrupar contactos por plazo de pago (`property_payment_term_id`, `property_supplier_payment_term_id`) da `ValueError: Cannot convert field ... to SQL`.
**Causa:** son campos `company_dependent` guardados en `ir.property`, no columnas reales de la tabla. `read` los devuelve normal; el agrupado no.
**Cómo se comprobó:** el mismo `read_group` por un campo normal funcionaba; por el campo `property_*` fallaba siempre.
**Qué hacer / qué no funcionó:** `search` con `[(campo,'!=',False)]`, `read` por lotes y contar en el script. Dato útil: `ir.property` guarda `create_date`, así que dice cuándo se configuró el valor (el campo en sí no lo dice). Su `res_id` viene como texto `'res.partner,<id>'`.

### Un dominio con miles de ids devuelve 502 Bad Gateway
**Versión:** Odoo 17
**Síntoma:** un `read_group` filtrado con `('partner_id','in', <varios miles de ids>)` tumbó la petición con 502.
**Causa:** el tamaño de la petición; no es un error de Odoo sobre los datos.
**Cómo se comprobó:** la misma consulta sin la lista de ids respondió normal.
**Qué hacer / qué no funcionó:** quitar el filtro de ids, traer el `read_group` completo y filtrar en el script. El agrupado casi siempre devuelve pocas filas.

### El método "falla" por XML-RPC pero el cambio sí quedó hecho
**Versión:** Odoo 17
**Síntoma:** llamar `action_apply_inventory` (aplicar un ajuste de inventario) por XML-RPC devuelve un `Fault` de serialización, pero el ajuste aparece aplicado. Pasa igual con asistentes que no devuelven nada.
**Causa:** el método devuelve `None` y XML-RPC no sabe serializarlo. La operación ya se ejecutó en el servidor antes de responder.
**Cómo se comprobó:** se volvió a leer el registro después del error y el cambio estaba.
**Qué hacer / qué no funcionó:** usar JSON-RPC (`/jsonrpc`), que acepta `None`, o volver a leer siempre después de un error de este tipo. JSON-RPC también sirve para ver el traceback completo (`error.data.debug`); XML-RPC solo entrega el mensaje.
