# Casos: Helpdesk, SLA y automatizaciones

Lo que aprendí configurando SLA de un equipo de soporte y avisos automáticos.

### La SLA de "primera atención" siempre se cumple en cero segundos
**Versión:** Odoo 17
**Síntoma:** todas las SLA de primera atención salían cumplidas al instante, sin medir nada.
**Causa:** el equipo tenía asignación automática, así que cada ticket nuevo quedaba asignado al crearse. Si la etapa objetivo de la SLA es "Asignado", se cumple de inmediato. Además, toda SLA en Odoo cuenta desde la creación del ticket, no desde una etapa.
**Cómo se comprobó:** tickets de prueba recorriendo las etapas; el cálculo de vencimiento respetó el calendario laboral del equipo (almuerzo, noches y fines de semana) al minuto.
**Qué hacer / qué no funcionó:** apuntar la SLA a una etapa que signifique trabajo real, o apagar la asignación automática. Para que una SLA de resolución mida "desde Asignado", excluir la etapa inicial con `exclude_stage_ids`. Ojo: un ticket que salte la etapa objetivo incumple esa SLA.

### Tickets con SLA "incumplida" que sí se atendieron a tiempo
**Versión:** Odoo 17
**Síntoma:** algunos tickets muestran dos estados de SLA para la misma política, uno de ellos incumplido.
**Causa:** la prioridad de la SLA es exacta. Al cambiar la prioridad de un ticket que ya había cumplido una SLA, Odoo conserva el estado cumplido y crea el de la nueva prioridad, marcado como alcanzado en el momento del cambio; suele salir incumplido.
**Cómo se comprobó:** cruzando los tickets con estados duplicados con su historial de prioridad: casi todos tenían cambio de prioridad después de asignarse.
**Qué hacer / qué no funcionó:** fijar la prioridad antes o al asignar y no cambiarla después. `helpdesk.sla.status` es de solo lectura para todos los grupos, incluido el administrador: no se pueden borrar ni corregir. Por lo mismo, tampoco sirve para simular vencimientos en pruebas (y `create_date` ignora el `write` sin dar error).

### Automatizaciones por tiempo que nunca se ejecutan
**Versión:** Odoo 17
**Síntoma:** avisos automáticos "X horas antes de vencer" (`base.automation` con disparador por tiempo) nunca crearon una actividad; su última ejecución seguía vacía.
**Causa:** dos casos distintos. (1) En una instancia, cada pasada del cron "Check Action Rules" fallaba con `NameError: name 'fields' is not defined` dentro de la evaluación de la automatización; no se determinó si pasa en otras instalaciones. (2) En otra, una automatización por tiempo sin campo de fecha (`trg_date_id` vacío) hacía fallar el cron cada minuto con `TypeError: strptime() argument 1 must be str`. No se verificó si ese fallo arrastra a las demás automatizaciones por tiempo de la misma corrida.
**Cómo se comprobó:** el error no llega al usuario ni a XML-RPC. Se vio llamando `ir.cron.method_direct_trigger` sobre el cron (método público, sí se puede llamar por RPC y devuelve el traceback real), y en los logs del servidor.
**Qué hacer / qué no funcionó:** en el caso (1) se reemplazaron las automatizaciones por un `ir.cron` propio con código que usa `datetime.datetime.now()`; funcionó y se comprobó con un aviso que disparó a la hora calculada. En código de automatizaciones, asignar un atributo directo (`record.campo = valor`) da `forbidden opcode STORE_ATTR`: usar `.write()`. Si la actividad se asigna al responsable del ticket y no hay responsable, cae en OdooBot y nadie la ve.

### Corregí la plantilla de correo de la etapa y el cliente sigue recibiendo la vieja
**Versión:** Odoo 17
**Síntoma:** después de corregir asunto y cuerpo de las plantillas por etapa, los correos al cliente seguían saliendo con el texto anterior.
**Causa:** `mail.template.subject` y `body_html` son traducibles. La base tenía dos idiomas activos; las correcciones se hicieron sobre la versión base (inglés) y el correo usa el idioma del cliente.
**Cómo se comprobó:** leyendo la plantilla con y sin `context={'lang': 'es_CO'}`. También aparecieron etapas sin equipo asignado (visibles en todos los tableros) con el mismo nombre que las reales, apuntando a plantillas viejas.
**Qué hacer / qué no funcionó:** escribir las plantillas en el idioma de los clientes (y en la base, para mantenerlas iguales). Antes de editar plantillas en producción, crear plantillas nuevas y apuntar las etapas a ellas: `mail.template` no guarda historial. Un agente con rol "Usuario" de Helpdesk no ve los menús Informes ni Configuración: ambos exigen el rol Administrador.
