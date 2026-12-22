# Odoo: notas de campo

Cosas que aprendí trabajando con Odoo 16, 17 y 20 en operación real (soporte funcional, migraciones y localización colombiana) y que no siempre están claras en la documentación. Cada nota salió de un caso real y se verificó con datos.

> Todo aplica a Odoo estándar (Community/Enterprise). Si algo cambió en tu versión, se agradece un issue.

**Casos resueltos, con síntoma, causa y cómo se comprobó:** [casos/](casos/README.md) (40 casos: API, permisos, inventario, POS, ventas y web, helpdesk, contabilidad, facturación electrónica Colombia, reportes).

## API (XML-RPC / JSON-RPC)

- **Las opciones van en kwargs.** Pasar `{'fields': [...]}` como argumento posicional da `Invalid field 'fields'`, un error que no menciona la causa.
- **El dominio es una lista de tuplas.** Envolverlo dos veces en `search_count` produce `IndexError: tuple index out of range`.
- **`create` devuelve una lista** en Odoo 17: usar `res[0]`.
- **`write` recibe ids y valores como dos argumentos** (`[ids, vals]`); juntarlos en una sola lista falla con "missing 1 required positional argument".
- **Los métodos con guion bajo no se llaman por RPC.** Para facturar o pagar desde afuera se usa el asistente público (`sale.advance.payment.inv`, `account.payment.register`) con `active_model` y `active_ids` en el contexto.
- **`uid=False` sin error** con varias claves recién creadas: casi siempre está apagado el acceso a base de datos externa en Ajustes. No es la clave.
- **`None` rompe XML-RPC.** JSON-RPC (`/jsonrpc`) no tiene ese problema.
- **`message_post` por RPC escapa el HTML**: la nota se ve con `<p>` literales. Crear el `mail.message` con el HTML o publicar texto plano, y volver a leer el `body`.
- **Archivados.** `search_read` filtra `active=True` por defecto: usar `('active','in',[True,False])` o `active_test: False`.
- **Campos traducibles** (nombres de producto, plantillas, etapas): sin `context={'lang': 'es_CO'}` se lee o escribe la versión base en inglés, no la que ve el usuario.
- **Horas en UTC.** La API devuelve fechas sin zona horaria, en UTC.
- **`read_group` en Odoo 20** exige `aggregates`; para conteos simples es más fácil `search_read` y contar.
- **`write_uid` dice quién guardó por última vez**, no quién hizo el cambio de fondo. Para atribuir, revisar el chatter y `mail.tracking.value`.
- **Lo que se cambia por importación no deja rastro** en el chatter.

## Usuarios y permisos

- **Grupos implicados.** Si un usuario tiene un grupo que implica a otro, quitar solo el implicado no funciona: Odoo lo vuelve a poner. Hay que quitar ambos en el mismo `write`.
- **Campos restringidos desde el código** (`groups=` en Python) no aparecen en `ir.model.fields.groups`. Se descubren leyendo como ese usuario o con un usuario de prueba.
- **No existen permisos tan finos** como "solo crear productos". Mejor decirlo que inventar un grupo.

## Inventario

- **Los kits no tienen stock propio**: se ajustan sus componentes.
- **Un producto con lista de materiales normal** que se vende sin fabricar queda en negativo.
- **Reglas de reabastecimiento**: hay índice único producto + ubicación + compañía que cuenta también las archivadas. Y una automatización puede volver a archivarlas.
- **`picked=True`** en un movimiento bloquea la reserva (Odoo 17).
- **Devolver una orden de venta a borrador no cancela sus entregas**; al reconfirmarla se crean nuevas.
- **Recibir con propietario (owner)** no genera valoración.

## Ventas, compras y sitio web

- **Valores por defecto (`ir.default`) por compañía** mandan sobre los globales. Un valor vacío en un campo obligatorio de la venta puede dejar el carrito de la tienda sin crear pedidos, sin error visible.
- **Studio solo quita "obligatorio" en la vista**, no en el modelo.
- **`allow_out_of_stock_order` del producto** manda sobre el ajuste del sitio web.
- **«Campos no válidos» sin decir cuál** al usar un botón inteligente: el botón guarda la ficha antes, y una advertencia de compra activa en el contacto lo bloquea.
- **Fusionar leads los borra; fusionar tickets los archiva.** Para deshacer, un ticket se puede desarchivar; un lead hay que recrearlo.
- **Un contacto padre no se fusiona con un hijo** en Odoo estándar.

## Helpdesk y SLA

- **Toda SLA cuenta desde la creación del ticket**, no desde una etapa. Para medir "desde Asignado", excluir la etapa inicial con `exclude_stage_ids`.
- **Cambiar la prioridad** después de cumplir una SLA crea otra fila de estado, que suele salir incumplida y no se puede borrar. Fijar la prioridad al asignar.
- **Plantillas de correo por etapa**: el asunto y el cuerpo son traducibles; corregir solo la versión base deja al cliente recibiendo la vieja en su idioma.
- **Automatizaciones con disparador por tiempo** las ejecuta el cron «Check Action Rules». Si el cron falla, fallan todas, sin aviso al usuario; se ve llamando el cron a mano y leyendo el error.

## Contabilidad y localización colombiana

- **Una factura con documento electrónico enviado no vuelve a borrador**: la vía es nota crédito y factura nueva.
- **Para cambiar una tarifa de impuesto, crear un impuesto nuevo** en vez de editar el porcentaje, y archivar el viejo al cerrar el periodo.
- **Un documento soporte con una línea sin impuesto lo rechaza la DIAN**; mínimo IVA exento.
- **Un asiento que el cron no publica** puede tener una cuenta analítica archivada.
- **Un documento electrónico duplicado en la DIAN no se reintenta**: cada reintento crea otro rechazo. Se recupera con el ID de transacción del proveedor tecnológico.

## Reportes

- **Filtrar líneas con `t-if` sobre la cantidad oculta secciones y notas**: tratar aparte `display_type` `line_section` y `line_note`.
- **wkhtmltopdf ignora `page-break-after`.**
- **Para probar un reporte**: `/report/pdf/<reporte>/<id>` en el navegador.

## Forma de trabajo que me ha servido

1. Producción en solo lectura; los cambios se prueban primero en staging.
2. Respaldo en JSON de los valores originales antes de cualquier cambio, y volver a leer después.
3. Nada de deducciones: si no se puede comprobar con datos, se dice.
4. Solo estándar; Studio y desarrollo a la medida como última opción.
