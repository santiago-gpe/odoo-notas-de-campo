# Casos: reportes, exportaciones y Studio

PDF que omiten información, plantillas clonadas que se rompen y exportaciones que dejan celdas en blanco.

### El PDF de la cotización no muestra las secciones ni las notas
**Versión:** Odoo 17
**Síntoma:** la cotización impresa sale sin los títulos de sección (F1, F2…) que sí se ven en pantalla.
**Causa:** la plantilla del reporte (una copia hecha con Studio) filtraba las líneas con `t-if="l.product_uom_qty"`. Las secciones y notas tienen cantidad 0, así que se ocultaban.
**Cómo se comprobó:** leyendo el `arch` de la vista del reporte y comparando con la plantilla estándar.
**Qué hacer / qué no funcionó:** agregar ramas aparte para `display_type` `line_section` y `line_note`. Si hay otras copias del reporte con el mismo filtro, corregirlas también. Un título puede quedar solo al final de una página: wkhtmltopdf ignora `page-break-after`.

### Reportes clonados con Studio que dejaron de imprimir
**Versión:** Odoo 17
**Síntoma:** algunos reportes duplicados con Studio dan error 500 al imprimir; nadie lo había notado.
**Causa:** cada uno por algo distinto. Uno usaba `address_home_id` en `hr.employee`, un campo nativo que ya no existe en la versión instalada; la copia nunca se actualizó. Otro tenía un campo pegado de otra plantilla que no existe en el modelo. Tres copias de reportes de compras fallaban porque no encontraban la vista base de la que heredaban.
**Cómo se comprobó:** abriendo `/report/pdf/<reporte>/<id>` con una sesión real del navegador para cada uno de los reportes del módulo de Studio, con un control negativo (un reporte inexistente da la misma página de error con traceback). Por XML-RPC no se puede: `_render_qweb_pdf` es privado y `/report/pdf/` exige sesión web, no acepta API key.
**Qué hacer / qué no funcionó:** antes de una actualización de versión, imprimir cada reporte clonado; las copias no reciben los cambios de la plantilla original. Para buscar qué vistas usan un campo, `arch_db like` no es confiable (es un campo traducido): leer el `arch_db` de las vistas candidatas y buscar en el script.

### La exportación deja un campo del encabezado solo en la primera fila
**Versión:** Odoo 17
**Síntoma:** al exportar facturas con sus líneas, un dato del encabezado (cliente, contrato, fecha) aparece solo en la primera línea de cada factura y el resto queda en blanco.
**Causa:** es el formato de exportación reimportable de Odoo, no un error.
**Cómo se comprobó:** con `export_data` en una base de pruebas, comparando ambas rutas.
**Qué hacer / qué no funcionó:** tomar el campo pasando por la línea: `invoice_line_ids/move_id/<campo>` (en el diálogo: Líneas de factura → Asiento contable → campo). Así se repite en todas las filas. En cambio, ningún camino desde Facturas trajo el lote del producto vendido, porque la ruta pasa por un many2many (`sale_line_ids`) que el exportador recorta; una alternativa es exportar desde `stock.move.line`.
