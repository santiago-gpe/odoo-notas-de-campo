# Casos: ventas, compras y sitio web

Pedidos web que dejan de llegar, disponibilidad que no cuadra, páginas y precios de compra que salen de donde nadie espera.

### La tienda en línea dejó de generar pedidos, sin error visible para el equipo
**Versión:** Odoo 17
**Síntoma:** durante dos semanas no entró ningún pedido web (antes llegaban varios al día). El cliente veía un error del campo "Política de entrega" (`picking_policy`) al pagar.
**Causa:** se dejó vacío el valor por defecto (`ir.default`) de `sale.order.picking_policy` para la compañía, con la idea de obligar a los asesores a elegirlo. El campo es obligatorio en el modelo, y el carrito crea la orden sin pasar por el formulario.
**Cómo se comprobó:** conteo de órdenes web por día antes y después del cambio, y reproduciendo el carrito en una base de pruebas.
**Qué hacer / qué no funcionó:** restaurar el valor por defecto. Lo que no sirvió: quitar "obligatorio" con Studio (solo cambia la vista, no el modelo) y poner una condición en el `ir.default` (`condition` no acepta dominios; solo `campo=valor` sobre campos `change_default`, y solo aplica en el formulario). Cualquier cambio en valores por defecto de la venta se prueba también comprando en la tienda.

### El sitio muestra agotado un producto que sí hay en la empresa
**Versión:** Odoo 17
**Síntoma:** un producto aparece sin stock en la tienda aunque hay unidades en otra bodega.
**Causa:** el sitio calcula la disponibilidad solo con la bodega configurada en el sitio web (`website.warehouse_id`); no suma bodegas. Cuando ese campo estaba vacío, los pedidos web tomaban la bodega por defecto de la compañía para todo el catálogo.
**Cómo se comprobó:** `qty_available` sin contexto (suma todas las bodegas) frente a `qty_available` con la bodega del sitio en el contexto.
**Qué hacer / qué no funcionó:** definir la bodega del sitio y asegurar reabastecimiento hacia ella. Si un carrito mezcla productos que salen de bodegas distintas, la orden de venta solo admite una bodega; no se encontró solución estándar.

### Una página publicada le gana a un redirect 301 en la misma URL
**Versión:** Odoo 17
**Síntoma:** se iba a cambiar la URL de una página nueva porque ya existía un redirect 301 desde esa misma dirección.
**Causa:** no hacía falta. Si hay una página servible en la URL, Odoo la muestra; el redirect solo actúa cuando no hay página visible para ese visitante.
**Cómo se comprobó:** en una base de pruebas, con el redirect activo todo el tiempo, visitando como anónimo: página despublicada → redirect; página publicada → la página. Un usuario con permiso de edición ve la página aunque esté despublicada.
**Qué hacer / qué no funcionó:** probar como anónimo antes de renombrar URLs; renombrar habría perdido el posicionamiento acumulado por el 301.

### La orden de compra creada desde Reabastecimiento sale en otra moneda y sin convertir el precio
**Versión:** Odoo 17
**Síntoma:** una factura de proveedor quedó en euros cuando el proveedor factura en dólares. Venía de una orden de compra creada desde Inventario → Reabastecimiento.
**Causa:** las tarifas de proveedor del producto (`product.supplierinfo`) estaban en euros con precios en dólares, por una carga masiva. La orden creada desde reabastecimiento toma la moneda de la tarifa, no la moneda configurada en la ficha del proveedor, y copia el precio sin convertir.
**Cómo se comprobó:** reproducido en pruebas: orden manual → moneda de la ficha; orden desde reabastecimiento → moneda de la tarifa. Se verificó que ningún módulo propio extendía reabastecimiento, compras ni tarifas.
**Qué hacer / qué no funcionó:** corregir la moneda de las tarifas. Corregir las tarifas no cambia las órdenes ya creadas. Al explicarlo, distinguir "moneda del proveedor" (un dato en la ficha) de "tarifa de compra del producto" (un registro por producto).

### La orden de compra trae precio en productos que no tienen precio de compra
**Versión:** Odoo 17
**Síntoma:** al crear una orden de compra en moneda extranjera, aparecen precios que nadie cargó.
**Causa:** sin una tarifa de proveedor aplicable, Odoo usa el costo del producto (`standard_price`, en moneda de la compañía) convertido a la moneda de la orden con la tasa de esa fecha. Esos productos tenían tarifas en 0 a nombre de un contacto hijo del proveedor, no del proveedor al que se hizo la orden.
**Cómo se comprobó:** costo ÷ tasa de cambio de la fecha de la orden dio exacto el precio en 3 de 4 líneas (la cuarta no se verificó). Que una tarifa a nombre del contacto hijo no aplique a una orden hecha al padre no se probó aparte.
**Qué hacer / qué no funcionó:** ante un precio "raro" en una compra, dividir primero el costo por la tasa de cambio de la fecha.
