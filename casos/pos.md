# Casos: punto de venta (POS)

Errores de caja que parecen graves y no lo son, o al revés.

### Actividad "No es posible procesar la orden … del PdV", pero la orden sí existe
**Versión:** Odoo 17
**Síntoma:** en la sesión del punto de venta aparece una actividad de excepción diciendo que no se pudo procesar una orden. Al buscarla, la orden y su factura existen una sola vez.
**Causa:** la caja envió la misma orden en dos peticiones simultáneas. Ambas chocaron con otra venta concurrente (`SerializationFailure` sobre valoración, quants o configuración del POS). Cada fallo crea un adjunto `pos_order_save_<ref>_<n>.json` y una actividad. Un reintento creó la orden y borró su actividad; el último reintento de la otra petición encontró la orden "ya existente e igual", borró su adjunto pero dejó la actividad.
**Cómo se comprobó:** en los logs del servidor (en UTC) buscando la referencia de la orden: dos `create_from_ui` en paralelo y los reintentos.
**Qué hacer / qué no funcionó:** si la actividad no tiene adjunto y la orden existe una sola vez, basta marcarla como hecha. No reprocesar la orden: duplicaría la factura electrónica.
