# Casos: usuarios, permisos y correo

Casos donde la causa estaba en grupos, reglas de registro, contactos de usuario o la configuración del correo saliente.

### El auxiliar de bodega no puede validar una entrega: error de acceso a líneas de venta
**Versión:** Odoo 17
**Síntoma:** un usuario con el mismo perfil de Inventario que sus compañeros no puede validar entregas; sale un error de acceso sobre `sale.order.line`.
**Causa:** conservaba grupos de Ventas de un cargo anterior ("solo mis documentos" / "documentos de mi equipo"). Validar la entrega escribe la cantidad entregada en la línea de la orden de venta; si la orden es de otro equipo, la regla de registro de Ventas lo bloquea. Los auxiliares sin grupos de Ventas solo tienen la regla multicompañía y validan todo.
**Cómo se comprobó:** comparando sus grupos con los de auxiliares que sí validan, y leyendo las `ir.rule` de `sale.order.line` de esos grupos.
**Qué hacer / qué no funcionó:** quitar los grupos de Ventas que ya no corresponden, todos en un solo `write` (por los grupos implicados), con respaldo previo.

### No pueden cambiar el precio de una orden de venta confirmada
**Versión:** Odoo 17
**Síntoma:** usuarios con acceso total a órdenes de venta no pueden editar precios en una orden confirmada.
**Causa:** la orden queda bloqueada (`locked`) y las líneas se vuelven de solo lectura. El único botón que la desbloquea (`action_unlock`) exige el grupo `sales_team.group_sale_manager`. Los grupos personalizados de esos usuarios no lo implicaban.
**Cómo se comprobó:** en la vista estándar `sale.order.form`: `order_line` tiene `readonly="state == 'cancel' or locked"` y el botón `action_unlock` tiene `groups="sales_team.group_sale_manager"`. Luego se revisó la cadena de `implied_ids` de sus grupos.
**Qué hacer / qué no funcionó:** el acceso a registros (`ir.rule`) no basta; algunas funciones las controla un grupo estándar concreto en la vista o en el código. Revisar `ir.model.access`, `ir.rule` e `implied_ids` antes de recomendar un grupo por su nombre.

### Quitar "Administrador de facturación" para controlar las fechas de bloqueo quitó también el seguimiento de cobro
**Versión:** Odoo 17
**Síntoma:** se quitó el grupo `account.group_account_manager` a varios contadores para que solo una persona pudiera abrir y cerrar periodos. Al día siguiente, la analista de cartera ya no podía hacer seguimiento a clientes ni descargar estados de cuenta.
**Causa:** ese grupo no es solo fechas de bloqueo. Agrupa decenas de permisos: plan de cuentas, diarios, impuestos, plazos de pago, activos, configuración y uso del seguimiento de cobro, entre otros. No hay forma estándar de separar solo las fechas de bloqueo.
**Cómo se comprobó:** revisando los `ir.model.access` y reglas ligados al grupo.
**Qué hacer / qué no funcionó:** antes de quitar ese grupo, revisar quién depende de seguimiento de cobro, reportes o configuración contable. Al quitarlo, quitar también en el mismo `write` los grupos que lo implican (en esa base, Ajustes / Administración lo implicaba), o Odoo lo vuelve a poner.

### Fusionar contactos: "no puede fusionar los contactos que están vinculados a uno o más usuarios si solo uno de ellos está activo"
**Versión:** Odoo 17
**Síntoma:** el asistente de fusión rechaza un grupo de contactos duplicados con ese mensaje.
**Causa:** la traducción confunde. La regla real es que entre todos los contactos de la tanda (incluido el destino) no puede haber más de un usuario, contando usuarios archivados.
**Cómo se comprobó:** leyendo `res.users` con `active_test: False` sobre los contactos elegidos; uno de los duplicados tenía un usuario archivado.
**Qué hacer / qué no funcionó:** fusionar solo los duplicados sin usuario, o mover antes el usuario sobrante (`res.users.partner_id`) a un contacto que no entre en la fusión. El asistente además acepta máximo 3 contactos por vez (destino incluido): con más duplicados, hacerlo en tandas.

### Los correos de una persona se registran a nombre de quien tenía el cargo antes
**Versión:** Odoo 17
**Síntoma:** respuestas enviadas desde un correo de cargo (por ejemplo, el de un analista) aparecen en Odoo como hechas por el empleado anterior.
**Causa:** el correo del cargo seguía escrito en la ficha del contacto del empleado anterior, y Odoo asocia los correos entrantes por dirección. Archivar esa ficha no bastó: el usuario archivado conservaba ese correo como `login`. Además, al no quedar ningún contacto activo con esa dirección, Odoo creó un contacto nuevo con el nombre que venía en el encabezado del correo.
**Cómo se comprobó:** buscando la dirección en `res.partner` y `res.users` con archivados incluidos. El `Message-ID` de los correos (dominio `mail.gmail.com`) mostró que eran correos reales de la cuenta de correo, no generados por Odoo; el nombre que mostraban venía del perfil de esa cuenta.
**Qué hacer / qué no funcionó:** cuando un correo de cargo cambia de persona, vaciar ese correo en el contacto y en el usuario anterior, dejar la dirección en un contacto activo de la persona actual y revisar el nombre configurado en la cuenta de correo. Al cruzar contactos con empleados por correo, comparar también el nombre: una dirección reciclada da falsos positivos.

### Las notificaciones salen sin el nombre de la persona, solo con la dirección genérica
**Versión:** Odoo 17
**Síntoma:** los correos que manda Odoo llegan como `notifications` del dominio, sin el nombre del autor, aunque el mensaje en Odoo sí tiene el nombre.
**Causa:** el servidor de correo saliente personalizado tenía `from_filter` vacío. Cuando el dominio del remitente no coincide con el filtro del servidor, Odoo reemplaza el remitente por la dirección de notificaciones y se pierde el nombre. El parámetro `mail.default.from_filter` no aplica a los servidores personalizados (`ir.mail_server`); manda el campo propio del servidor.
**Cómo se comprobó:** el `email_from` del `mail.message` traía el nombre correcto; el correo entregado no. Con `from_filter` del servidor lleno con los dominios propios (lista separada por comas) el nombre apareció. En el mismo caso, el tope diario de envíos se llenaba porque decenas de miles de correos viejos en estado `exception` se reintentaban; el volumen real era bajo.
**Qué hacer / qué no funcionó:** llenar `from_filter` en el servidor con los dominios que se usan; revisar `mail.mail` en `exception` antes de culpar al proveedor de correo (el motivo real está en `failure_reason`). Con `mail.force.smtp.from` todo sale con un remitente fijo y se pierde el rastreo de rebotes.
