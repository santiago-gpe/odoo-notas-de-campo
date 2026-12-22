# Casos resueltos

Casos reales de soporte con Odoo 17 (localización colombiana), contados como síntoma → causa → cómo se comprobó → qué hacer. Si algo no se pudo confirmar, el caso lo dice.

## [API (XML-RPC / JSON-RPC)](api.md)
- `search_read` falla siempre con `IndexError`, aunque el dominio esté vacío
- `read_group` no agrupa por campos que dependen de la compañía
- Un dominio con miles de ids devuelve 502 Bad Gateway
- El método "falla" por XML-RPC pero el cambio sí quedó hecho

## [Usuarios, permisos y correo](permisos.md)
- El auxiliar de bodega no puede validar una entrega: error de acceso a líneas de venta
- No pueden cambiar el precio de una orden de venta confirmada
- Quitar "Administrador de facturación" para controlar las fechas de bloqueo quitó también el seguimiento de cobro
- Fusionar contactos: "no puede fusionar los contactos que están vinculados a uno o más usuarios…"
- Los correos de una persona se registran a nombre de quien tenía el cargo antes
- Las notificaciones salen sin el nombre de la persona, solo con la dirección genérica

## [Inventario y fabricación](inventario.md)
- Llegó el stock pero la línea de la entrega sigue sin reservar
- "Debe proporcionar un número de lote o serie" al validar una salida
- Un lote con stock no se reserva: nació vencido
- Traslado sin disponibilidad aunque "hay stock de sobra": producto duplicado con el mismo código
- Unidad de medida mal calibrada que ya no se puede corregir
- Costo de un insumo inflado por un consumo registrado en la unidad equivocada

## [Punto de venta](pos.md)
- Actividad "No es posible procesar la orden … del PdV", pero la orden sí existe

## [Ventas, compras y sitio web](ventas-web.md)
- La tienda en línea dejó de generar pedidos, sin error visible para el equipo
- El sitio muestra agotado un producto que sí hay en la empresa
- Una página publicada le gana a un redirect 301 en la misma URL
- La orden de compra creada desde Reabastecimiento sale en otra moneda y sin convertir el precio
- La orden de compra trae precio en productos que no tienen precio de compra

## [Helpdesk, SLA y automatizaciones](helpdesk-sla.md)
- La SLA de "primera atención" siempre se cumple en cero segundos
- Tickets con SLA "incumplida" que sí se atendieron a tiempo
- Automatizaciones por tiempo que nunca se ejecutan
- Corregí la plantilla de correo de la etapa y el cliente sigue recibiendo la vieja

## [Contabilidad](contabilidad.md)
- El saldo "abierto" que calculo no cuadra con el reporte de cartera vencida
- Cerrar un saldo viejo sin desbloquear el periodo
- Un tercero no aparece en el buscador al crear un asiento
- La depreciación mensual queda en borrador
- Proveedor duplicado con factura y anticipo en fichas distintas

## [Facturación electrónica en Colombia (DIAN)](facturacion-electronica-colombia.md)
- "Archivo recibido con éxito" no significa que la DIAN lo aceptó
- "La fecha de emisión no puede ser inferior a 5 días ni posterior a 10 días"
- `ERROR-DI2`: "Ya existe un comprobante con ese mismo tipo y número"
- Documento soporte rechazado por "Validation error from DIAN"
- "Procesar ahora" revienta con `Input is not proper UTF-8`
- Miles de documentos sin transmitir "aunque hay automatización"

## [Reportes, exportaciones y Studio](reportes.md)
- El PDF de la cotización no muestra las secciones ni las notas
- Reportes clonados con Studio que dejaron de imprimir
- La exportación deja un campo del encabezado solo en la primera fila
