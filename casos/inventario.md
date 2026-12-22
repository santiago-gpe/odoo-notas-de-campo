# Casos: inventario y fabricación

Reservas que no ocurren, lotes, productos duplicados, unidades de medida y costos. Todos revisados con datos antes de tocar nada.

### Llegó el stock pero la línea de la entrega sigue sin reservar
**Versión:** Odoo 17
**Síntoma:** una entrega tiene una línea en "En espera" con cantidad 0, aunque ya hay unidades libres en la ubicación de origen. "Comprobar disponibilidad" no aparece o no hace nada.
**Causa:** dos cosas comprobadas en el mismo caso. (1) El tipo de operación tenía `reservation_method = at_confirm`: Odoo intenta reservar al confirmar y, si no había stock en ese momento, la línea queda esperando. (2) La línea tenía `picked = True` con cantidad 0; así `action_assign` devuelve `True` sin crear `stock.move.line` y sin error. Además, el botón se oculta porque el estado de disponibilidad se calcula para toda la entrega, no por línea: si las demás líneas están reservadas, la entrega se ve "disponible".
**Cómo se comprobó:** `stock.move` (`state`, `quantity`, `picked`), el quant con `available_quantity` suficiente y la configuración del tipo de operación.
**Qué hacer / qué no funcionó:** confirmar primero con bodega que el stock existe físicamente. Luego poner `picked = False`, llamar `stock.picking.action_assign` y volver a dejar `picked` como estaba; reservó al instante. `stock.move._action_assign` es privado y no se puede llamar por RPC. Para que no se repita, evaluar `reservation_method = by_date` (cambio de comportamiento general, a decidir con logística).

### "Debe proporcionar un número de lote o serie" al validar una salida
**Versión:** Odoo 17
**Síntoma:** una entrega de productos con lote no se deja validar y pide el lote, pero en la línea no hay lotes disponibles para elegir.
**Causa:** la mercancía todavía estaba en la ubicación de tránsito. El traslado interno que la pasaba a existencias seguía sin validar y tenía reservados justo esos lotes y cantidades.
**Cómo se comprobó:** buscando quants del producto por ubicación y los traslados internos pendientes con los mismos lotes.
**Qué hacer / qué no funcionó:** validar primero el traslado interno y después elegir el lote en la salida.

### Un lote con stock no se reserva: nació vencido
**Versión:** Odoo 17
**Síntoma:** hay unidades de un lote en la ubicación correcta, pero la orden no las reserva y toma (o espera) otro lote.
**Causa:** el lote tenía fecha de caducidad igual a su fecha de creación. El producto usa fechas de caducidad con 0 días configurados, así que el lote quedó vencido desde que se creó. Odoo no reserva lotes vencidos.
**Cómo se comprobó:** la documentación de fechas de caducidad no dice si excluye lotes vencidos, así que se probó en una base de pruebas: lote vencido no se reserva; con fechas válidas sí.
**Qué hacer / qué no funcionó:** corregir las fechas del lote y volver a comprobar disponibilidad. Las alertas de caducidad van al responsable del producto (pestaña Inventario); si ese usuario está archivado, nadie las ve.

### Traslado sin disponibilidad aunque "hay stock de sobra": producto duplicado con el mismo código
**Versión:** Odoo 17
**Síntoma:** un traslado no reserva y el producto aparece en negativo, aunque el usuario ve existencias del "mismo" producto.
**Causa:** existían dos fichas de producto con la misma referencia interna (`default_code`). Una, creada después, tenía otra unidad de medida y otra categoría, y las ventas y el traslado se registraron contra ella. Odoo no impide repetir la referencia interna.
**Cómo se comprobó:** `product.product` buscando por referencia y nombre: dos ids distintos; comparar `product_tmpl_id`, `uom_id` y `qty_available`.
**Qué hacer / qué no funcionó:** corregir la línea al producto correcto y archivar el duplicado vaciándole la referencia para que no se vuelva a elegir. Antes de devolver un movimiento a borrador, confirmar que no tiene reserva ni documentos ligados.

### Unidad de medida mal calibrada que ya no se puede corregir
**Versión:** Odoo 17
**Síntoma:** cantidades multiplicadas por mil en una recepción; en otra, la cantidad de un empaque no cuadra con la del producto.
**Causa:** la unidad "ml" tenía ratio 1 frente al litro, así que Odoo valía cada mililitro como un litro. No se había notado porque los empaques de esos productos también estaban en escala de mililitros y el error se compensaba. Se rompió cuando una unidad de empaque se usó en un producto medido en litros.
**Cómo se comprobó:** `uom.uom` (`factor`, `factor_inv`, `uom_type`) y prueba con movimientos reales en una base de pruebas, leyendo `product_qty`.
**Qué hacer / qué no funcionó:** Odoo bloquea cambiar el ratio de una unidad con movimientos ("No puede cambiar la proporción de esta unidad de medida…") y bloquea cambiar la unidad de un producto con movimientos (sugiere archivarlo y crear uno nuevo). Mientras tanto: no compartir una unidad de empaque entre productos de escalas distintas y crear los productos nuevos en la unidad de referencia.

### Costo de un insumo inflado por un consumo registrado en la unidad equivocada
**Versión:** Odoo 17 (valoración FIFO automática)
**Síntoma:** el costo unitario de una mezcla subió cientos de veces.
**Causa:** varias órdenes de fabricación consumieron un empaque medido en unidades con la cantidad en gramos. Los negativos resultantes se repusieron con ajustes, que crearon capas de valoración infladas.
**Cómo se comprobó:** `stock.valuation.layer` por producto y los consumos de las órdenes de fabricación.
**Qué hacer / qué no funcionó:** la revalorización directa con valor negativo la bloqueó Odoo ("El valor de una capa de valoración de existencias no puede ser negativo…"). Escribir `standard_price` a mano en un producto FIFO no crea capa, así que no corrige la valoración. Lo que sí funcionó en pruebas y luego en producción: sacar todo el residuo valorado con un conteo, fijar el costo y luego cargar el conteo físico, que entra al costo fijado. Para prevenirlo, la lista de materiales con control estricto de consumo obliga a que solo quien tenga permiso de administrador de fabricación pueda forzar consumos distintos.
