# Casos: facturación electrónica en Colombia (DIAN)

Facturas, notas y documentos soporte enviados con la localización colombiana (`l10n_co_edi`, formato UBL 2.1) a través de un proveedor tecnológico.

### "Archivo recibido con éxito" no significa que la DIAN lo aceptó
**Versión:** Odoo 17
**Síntoma:** el chatter dice que el envío fue exitoso, pero el documento no tiene CUFE y después aparece rechazado.
**Causa:** ese mensaje es solo el acuse de recibo del proveedor tecnológico. El rechazo posterior de la DIAN a veces no deja mensaje nuevo en el chatter; solo actualiza el error del documento electrónico.
**Cómo se comprobó:** comparando un documento aceptado y uno rechazado. Aceptado: segundo mensaje "The invoice was successfully signed", `account.edi.document` con `state = sent`, sin error, con XML adjunto, y `l10n_co_edi_cufe_cude_ref` lleno. Rechazado: solo el primer mensaje, `error` con texto de rechazo, `blocking_level = error`, sin adjunto y sin CUFE.
**Qué hacer / qué no funcionó:** revisar `account.edi.document` (`state`, `error`, `blocking_level`, `attachment_id`) y el CUFE, no solo el chatter. El motivo detallado casi nunca está en Odoo; hay que verlo en la plataforma del proveedor. "Reintentar" en la interfaz borra el documento electrónico fallido y limpia el error: para reconstruir lo que pasó, leer el chatter completo.

### "La fecha de emisión no puede ser inferior a 5 días ni posterior a 10 días"
**Versión:** Odoo 17
**Síntoma:** documentos que quedaron sin transmitir se rechazan al reenviarlos días o meses después; editar la fecha de la factura no se deja.
**Causa:** la DIAN valida la fecha de emisión contra el día real del envío. Odoo bloquea editar un asiento cuyo documento electrónico ya se envió (pide nota crédito y factura nueva).
**Cómo se comprobó:** el mensaje llegó en documentos atascados por semanas. En otro caso, el mismo mensaje apareció en un documento que segundos después quedó firmado y con CUFE: no siempre es la causa del rechazo.
**Qué hacer / qué no funcionó:** botón Revertir (nota crédito con su propia secuencia) y factura nueva desde la orden con fecha dentro de la ventana. En una base de pruebas se comprobó que el reverso libera la cantidad facturada de la línea de compra y la factura nueva la vuelve a tomar; el envío real no se probó ahí. Forzar la fecha por API dejaría Odoo distinto a lo transmitido.

### `ERROR-DI2`: "Ya existe un comprobante con ese mismo tipo y número"
**Versión:** Odoo 17
**Síntoma:** el documento queda rechazado o "en proceso" con DI2 después de un doble envío (dos clics seguidos, o reintentos).
**Causa:** el primer envío sí llegó a la DIAN; los siguientes chocan con él.
**Cómo se comprobó:** cada "Reintentar" generó un nuevo envío y otro DI2.
**Qué hacer / qué no funcionó:** pedir al proveedor tecnológico el ID de transacción aceptado y el CUFE, escribir el ID en `l10n_co_edi_transaction` y ejecutar la descarga del estado (`action_download_edi_document`), no el reintento. El documento pasó a aceptado con el CUFE del proveedor, sin reenviar. Nunca usar `action_retry_edi_documents_error` con el ID ya escrito: reenvía y vuelve a dar DI2.

### Documento soporte rechazado por "Validation error from DIAN"
**Versión:** Odoo 17
**Síntoma:** un documento soporte se rechaza con un mensaje genérico de validación.
**Causa:** dos casos distintos comprobados. (1) Una línea sin ningún impuesto: al quitar la retención, la línea quedó sin impuestos. (2) Al duplicar un documento de una sola orden de compra y agregarle otra, quedó una línea sin producto ni descripción.
**Cómo se comprobó:** (1) todos los documentos soporte aceptados en los meses revisados tenían impuesto en cada línea de producto. (2) Comparando con un documento hermano aceptado hecho con la misma plantilla.
**Qué hacer / qué no funcionó:** (1) ponerle a la línea IVA exento; pasó con CUFE. (2) borrar la línea sin producto ni descripción y reenviar. Ante un rechazo, revisar primero impuestos y líneas vacías antes que la fecha.

### "Procesar ahora" revienta con `Input is not proper UTF-8`
**Versión:** Odoo 17
**Síntoma:** al consultar el estado de un documento enviado sale un error `lxml.etree.XMLSyntaxError: Input is not proper UTF-8` y el documento queda atascado.
**Causa:** el envío sí fue exitoso; el error ocurre al leer la respuesta del proveedor, que trae bytes UTF-8 rotos (un byte inicial seguido de `?`). Odoo no captura esa excepción. En un caso el origen era un código de producto con un guion tipográfico pegado desde una hoja de cálculo; en otro no se encontró nada en los datos propios.
**Cómo se comprobó:** comparando con documentos del mismo cliente y del mismo día que sí pasaron, y escaneando todos los textos del documento (líneas, producto, cliente, impuestos, forma de pago) en busca de caracteres no ASCII.
**Qué hacer / qué no funcionó:** si aparece un carácter tipográfico en los datos, cambiarlo por ASCII y reintentar. Si el escaneo no encuentra nada, el byte roto viene del texto que genera el proveedor y hay que escalarle el caso.

### Miles de documentos sin transmitir "aunque hay automatización"
**Versión:** Odoo 17
**Síntoma:** muchos documentos en `to_send`, sin mensaje de error y sin XML generado, algunos de hace años.
**Causa:** no les había tocado turno. El cron "Send invoices automatically" (`_cron_account_move_send`) es el envío asíncrono del asistente Enviar, no el de documentos electrónicos. El cron de documentos electrónicos ("EDI : Perform web services operations") estaba inactivo y nunca había corrido, con código antiguo y `job_count` bajo; el envío solo ocurría con el botón manual.
**Cómo se comprobó:** `account.edi.document` por estado, `ir.cron` (activo, `lastcall`, `nextcall`, código) y el chatter de una muestra.
**Qué hacer / qué no funcionó:** contar el atasco total antes de suponer que falta automatización. Activar el cron con un atasco grande puede mandar de golpe documentos fuera de la ventana de fechas y duplicados; se dejó como decisión de contabilidad. Otro dato: al publicar un documento se toma el consecutivo y volverlo a borrador no lo libera; eso deja huecos en la numeración. Una base de pruebas copiada de producción no transmite si las credenciales del proveedor no son válidas allí.
