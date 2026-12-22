# Casos: contabilidad

Cartera, periodos bloqueados, terceros duplicados y asientos que no se publican.

### El saldo "abierto" que calculo no cuadra con el reporte de cartera vencida
**Versión:** Odoo 17
**Síntoma:** al reproducir por API el reporte de cuentas por cobrar vencidas, filtrando apuntes con `reconciled = False`, el total sale muchísimo más alto que el reporte.
**Causa:** `reconciled` también queda en `True` con conciliaciones parciales que dejan saldo. El reporte considera abierto todo lo que no tiene conciliación completa.
**Cómo se comprobó:** con `full_reconcile_id = False` el total cuadró exacto con el reporte nativo.
**Qué hacer / qué no funcionó:** para "apunte abierto" usar `full_reconcile_id = False`, nunca `reconciled = False`.

### Cerrar un saldo viejo sin desbloquear el periodo
**Versión:** Odoo 17
**Síntoma:** había saldos abiertos de meses ya cerrados en la cartera; corregirlos parecía exigir desbloquear el periodo.
**Causa:** las fechas de bloqueo solo impiden crear, editar o conciliar movimientos fechados en o antes del bloqueo.
**Cómo se comprobó:** en una copia de producción con las mismas fechas de bloqueo: un asiento nuevo fechado en periodo abierto, mismo tercero y cuenta, por el monto exacto, dejó el saldo abierto del tercero en cero sin tocar las líneas viejas.
**Qué hacer / qué no funcionó:** el asiento de ajuste en periodo abierto basta para el saldo del reporte. Si se quiere la conciliación formal de las líneas viejas, ahí sí hay que desbloquear. `reconcile()` sobre líneas con una conciliación parcial previa da error de "ya conciliados", y no hace falta para que el saldo llegue a cero. Qué cuenta y diario usar lo define contabilidad.

### Un tercero no aparece en el buscador al crear un asiento
**Versión:** Odoo 17
**Síntoma:** un cliente con ventas reales no aparece en el campo "Asociado" de las líneas de asiento.
**Causa:** una vista heredada filtraba el campo con un dominio de tres condiciones y un solo `'|'`: `['|', A, B, C]`. En notación prefija eso es `(A o B) y C`, no `A o B o C`; la tercera condición quedó obligatoria y excluía al cliente.
**Cómo se comprobó:** leyendo el dominio en la vista y comprobando que el tercero cumplía A o B pero no C.
**Qué hacer / qué no funcionó:** para un "o" de n condiciones hacen falta n−1 operadores: `['|', '|', A, B, C]`. Si un registro "debería" pasar un filtro y no aparece, contar los operadores primero.

### La depreciación mensual queda en borrador
**Versión:** Odoo 17
**Síntoma:** el cron no publica los asientos de depreciación de un activo; quedan en borrador cada mes.
**Causa:** el activo tenía una cuenta analítica archivada. Al publicar sale "No puedes registrar un asiento con una cuenta analítica archivada".
**Cómo se comprobó:** en una base de pruebas: cambiar la distribución analítica en el activo actualizó todos los asientos de depreciación en borrador y luego se publicaron. Cambiarla solo en las líneas de un asiento publica ese, pero los demás siguen con la archivada.
**Qué hacer / qué no funcionó:** corregir la analítica en el activo, no asiento por asiento. Qué analítica usar lo define contabilidad.

### Proveedor duplicado con factura y anticipo en fichas distintas
**Versión:** Odoo 17
**Síntoma:** la factura de un proveedor quedó en una ficha duplicada (creada a mano, sin identificación fiscal ni país) y el anticipo en la ficha correcta; no se pueden cruzar.
**Causa:** se cambió el proveedor de la orden de compra a la ficha duplicada antes de confirmarla. Que la ficha estuviera en estado "prospecto" no bloqueó la compra.
**Cómo se comprobó:** en una base de pruebas, varios caminos:
- Pasar la factura a borrador: bloqueado por la fecha de bloqueo.
- Fusionar padre e hijo duplicados con la ficha correcta en una sola tanda: error (no se fusiona un padre con su hijo).
- Fusionar por pasos (primero el hijo, luego el padre): funcionó. Pasaron a la ficha correcta la orden, la recepción, la factura, las tarifas de proveedor y todos los apuntes, incluidos los de periodos cerrados. La fusión no crea asientos y no cambia las cuentas ya contabilizadas: la factura siguió con la cuenta por pagar nacional de la ficha duplicada.
**Qué hacer / qué no funcionó:** el orden probado fue nota crédito + factura nueva desde la orden con la ficha correcta, fusión por pasos y luego el cruce del anticipo con un asiento contra la cuenta de anticipos. La factura nueva solo funcionó en el diario de compras; el diario que Odoo proponía por defecto falló por la resolución DIAN.
