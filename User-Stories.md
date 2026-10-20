# Historias de Usuario (User Stories)

## Acceso y cuenta

### US-01 · Registro
**Como** viajero,  
**quiero** registrarme en Trotamundos,  
**para** tener mi propia cuenta y panel de viajes.

* **Criterios de aceptación:**
  * Me registro con mis datos básicos.
  * Una vez registrado, puedo usar todas las funciones del sistema.

---

### US-02 · Inicio y cierre de sesión
**Como** viajero,  
**quiero** iniciar y cerrar sesión,  
**para** acceder a mi panel de forma segura.

* **Criterios de aceptación:**
  * Sin sesión iniciada no puedo ver ni modificar nada.
  * Puedo cerrar sesión desde la web y desde el móvil.

---

### US-03 · Aislamiento de la información
**Como** viajero,  
**quiero** ver únicamente mi propia información,  
**para** que mis reservas y viajes no sean accesibles a otros usuarios.

---

## RF1 – Procesamiento de correo

### US-04 · Vincular correo
**Como** viajero,  
**quiero** autorizar a Trotamundos a leer mi correo electrónico,  
**para** que encuentre mis reservas de viaje sin que yo las cargue.

* **Criterios de aceptación:**
  * Puedo vincular una o más cuentas de correo.
  * Puedo revocar la autorización cuando quiera.

---

### US-05 · Escaneo periódico
**Como** viajero,  
**quiero** que el sistema escanee mi correo periódicamente en busca de mensajes de viaje,  
**para** que mi itinerario se mantenga al día de forma automática.

* **Criterios de aceptación:**
  * Se detectan correos de vuelos, hoteles y autos.
  * Solo se procesan correos nuevos desde el último escaneo.

---

### US-06 · Alta automática de reservas
**Como** viajero,  
**quiero** que las reservas encontradas en mis correos se agreguen solas a mi itinerario,  
**para** tener todo en un solo lugar.

* **Criterios de aceptación:**
  * Cada reserva creada indica que su origen es un correo.
  * Si una misma reserva se detecta más de una vez, no se duplica.

---

## RF2 – Filtros y whitelists

### US-07 · Whitelist de remitentes
**Como** viajero,  
**quiero** crear una lista de remitentes seguros (whitelist),  
**para** que solo se procesen los correos de proveedores en los que confío.

* **Criterios de aceptación:**
  * Puedo agregar y quitar remitentes o dominios.
  * Con la whitelist activa, los correos de otros remitentes se ignoran.

---

### US-08 · Filtros de correo
**Como** viajero,  
**quiero** definir filtros sobre los correos a escanear,  
**para** acotar qué mensajes se consideran de viaje.

* **Criterios de aceptación:**
  * Puedo filtrar por remitente y/o palabras clave.
  * Los filtros se pueden editar o desactivar.

---

### US-09 · Funcionamiento sin configuración
**Como** viajero,  
**quiero** que, si no configuré whitelist ni filtros, se evalúen todos mis correos,  
**para** que el sistema funcione desde el primer momento sin configuración previa.

---

### US-10 · Whitelist y filtros combinados
**Como** viajero,  
**quiero** usar whitelist y filtros a la vez,  
**para** ajustar con precisión qué correos se procesan.

* **Criterios de aceptación:**
  * Un correo se procesa solo si cumple la whitelist y los filtros.

---

## RF3 – Integración con terceros

### US-11 · Detalles oficiales del proveedor
**Como** viajero,  
**quiero** que el sistema consulte a los proveedores (aerolíneas, hoteles, rentadoras, agencias) a través de sus APIs,  
**para** ver los detalles completos y oficiales de mis reservas.

* **Criterios de aceptación:**
  * Los detalles obtenidos se asocian a la reserva correspondiente.

---

### US-12 · Actualizaciones del proveedor
**Como** viajero,  
**quiero** que mi itinerario se actualice cuando el proveedor modifica una reserva,  
**para** ver siempre la información vigente.

* **Criterios de aceptación:**
  * Los cambios del proveedor se reflejan en la reserva.
  * Se me indica qué cambió.

---

### US-13 · Cancelaciones del proveedor
**Como** viajero,  
**quiero** que una cancelación hecha en el proveedor se refleje en mi itinerario,  
**para** no creer que tengo una reserva que ya no existe.

* **Criterios de aceptación:**
  * La reserva queda marcada como cancelada.

---

### US-14 · Prevalencia del dato oficial
**Como** viajero,  
**quiero** que, si el dato del proveedor difiere del que tenía cargado, se me avise y prevalezca el del proveedor,  
**para** confiar en la información oficial.

---

### US-15 · Historial de reservas canceladas
**Como** viajero,  
**quiero** seguir viendo las reservas canceladas dentro de su viaje, marcadas como tales,  
**para** tener registro de lo que ocurrió.

* **Criterios de aceptación:**
  * Una cancelación no elimina la reserva.

---

## RF4 – Gestión manual

### US-16 · Agregar reserva
**Como** viajero,  
**quiero** agregar una reserva manualmente,  
**para** cargar las que no llegaron por correo ni por integración.

* **Criterios de aceptación:**
  * Puedo cargar vuelo, hotel o auto con sus datos principales.
  * La reserva queda asociada a un viaje.

---

### US-17 · Modificar reserva
**Como** viajero,  
**quiero** modificar una reserva existente,  
**para** corregir o completar sus datos.

* **Criterios de aceptación:**
  * Puedo editar tanto reservas manuales como las detectadas automáticamente.

---

### US-18 · Eliminar reserva
**Como** viajero,  
**quiero** eliminar una reserva,  
**para** quitar lo que ya no me corresponde.

* **Criterios de aceptación:**
  * Se solicita confirmación antes de eliminar.

---

## RF5 – Ciclo de vida del viaje

### US-19 · Vista por viaje
**Como** viajero,  
**quiero** ver mis reservas agrupadas por viaje,  
**para** tener una vista centrada en el viaje y no en cada reserva suelta.

* **Criterios de aceptación:**
  * Cada viaje muestra sus reservas ordenadas por fecha.
  * Las reservas nuevas se asignan al viaje que corresponde.

---

### US-20 · Agrupación automática
**Como** viajero,  
**quiero** que el sistema agrupe automáticamente mis reservas en viajes según fechas y destino,  
**para** no tener que armarlos a mano.

* **Criterios de aceptación:**
  * Cada reserva pertenece a un único viaje.

---

### US-21 · Archivado automático
**Como** viajero,  
**quiero** que los viajes ya completados se archiven automáticamente,  
**para** que mi panel principal solo muestre lo que está vigente o por venir.

* **Criterios de aceptación:**
  * El viaje archivado deja de aparecer en la vista principal.

---

### US-22 · Consultar y eliminar viajes archivados
**Como** viajero,  
**quiero** consultar y poder eliminar mis viajes archivados,  
**para** decidir qué conservar.

* **Criterios de aceptación:**
  * Eliminar un viaje archivado es definitivo y pide confirmación.

---

## RF6 – Agencia favorita y resolución de problemas

### Gestión de la agencia favorita

#### US-23 · Elegir agencia favorita
**Como** viajero,  
**quiero** elegir una agencia de viajes como favorita entre las disponibles en Trotamundos,  
**para** que sea mi punto de contacto y mi fuente de recomendaciones de viajes.

* **Criterios de aceptación:**
  * Veo el listado de agencias integradas con Trotamundos.
  * Solo puedo tener una agencia favorita a la vez.

---

#### US-24 · Ver agencia favorita
**Como** viajero,  
**quiero** ver cuál es mi agencia favorita actual y sus datos de contacto,  
**para** saber con quién cuento.

---

#### US-25 · Modificar agencia favorita
**Como** viajero,  
**quiero** cambiar mi agencia favorita por otra,  
**para** adaptarme si encontré una que me conviene más.

* **Criterios de aceptación:**
  * La nueva agencia reemplaza a la anterior.
  * Las recomendaciones pasan a provenir de la nueva agencia.
  * Las solicitudes ya abiertas con la agencia anterior siguen con ella hasta cerrarse.

---

#### US-26 · Eliminar agencia favorita
**Como** viajero,  
**quiero** quitar mi agencia favorita,  
**para** dejar de asociar mi cuenta con ella.

* **Criterios de aceptación:**
  * Se solicita confirmación antes de eliminarla.
  * Sin agencia favorita, el contacto con la agencia y las recomendaciones dejan de estar disponibles.
  * Las solicitudes ya abiertas se mantienen hasta cerrarse.

---

### Recomendaciones de la agencia favorita

#### US-27 · Recibir recomendaciones de viajes
**Como** viajero,  
**quiero** recibir en mi panel recomendaciones de viajes de mi agencia favorita,  
**para** descubrir opciones de viaje sin tener que buscarlas.

* **Criterios de aceptación:**
  * Las recomendaciones se muestran separadas de mis viajes reales.
  * Cada recomendación indica claramente qué agencia la propone.
  * Ninguna recomendación se agrega a mi itinerario sin que yo lo decida.

---

#### US-28 · Responder a una recomendación
**Como** viajero,  
**quiero** descartar una recomendación o pedir más información a la agencia sobre ella,  
**para** quedarme solo con las que me interesan.

* **Criterios de aceptación:**
  * Una recomendación descartada no vuelve a mostrarse.
  * Al pedir información, la consulta llega a la agencia con los datos de la recomendación.

---

### Resolución de problemas

#### US-29 · Contactar a la agencia ante un problema
**Como** viajero,  
**quiero** contactar a mi agencia favorita desde una reserva con problemas (cancelación, demora, cambio),  
**para** resolverlo rápidamente.

* **Criterios de aceptación:**
  * La solicitud llega a la agencia con los datos de la reserva ya incluidos.
  * Puedo ver el estado de la solicitud.
  * Solo está disponible si tengo una agencia favorita elegida.

---

## RF7 – Analítica de datos

### US-30 · Recopilación de datos de viajes
**Como** equipo de datos,  
**quiero** que el sistema recopile datos de los viajes (destinos, cancelaciones, tendencias),  
**para** poder analizarlos y monetizarlos.

---

### US-31 · Consultas analíticas pesadas
**Como** equipo de datos,  
**quiero** ejecutar consultas analíticas pesadas sobre esos datos,  
**para** obtener tendencias y estadísticas.

* **Criterios de aceptación:**
  * Estas consultas se realizan sin afectar el uso normal de la aplicación por parte de los viajeros.

---

## Compartir e interacción

### US-32 · Compartir un viaje con personas designadas
**Como** viajero,  
**quiero** compartir un viaje con personas específicas,  
**para** que conozcan mi itinerario sin tener que reenviárselo.

* **Criterios de aceptación:**
  * Invito a cada persona por su email o su cuenta.
  * Solo las personas designadas pueden verlo, con acceso de solo lectura.
  * Puedo ver con quién compartí cada viaje.

---

### US-33 · Ver un itinerario compartido
**Como** invitado,  
**quiero** ver el itinerario que me compartieron,  
**para** saber cuándo y dónde viaja esa persona.

* **Criterios de aceptación:**
  * Debo identificarme para acceder.
  * Veo solo los viajes que me compartieron y no puedo modificarlos.

---

### US-34 · Dejar de compartir un viaje
**Como** viajero,  
**quiero** dejar de compartir un viaje con alguien,  
**para** controlar quién lo ve.

* **Criterios de aceptación:**
  * La persona deja de poder ver el viaje.
  * El resto de los invitados no se ve afectado.

---

### US-35 · Compartir en redes sociales
**Como** viajero,  
**quiero** compartir un resumen de mi viaje en una red social,  
**para** contárselo a mis contactos.

* **Criterios de aceptación:**
  * Elijo la red social donde publicar.
  * Veo una vista previa antes de publicar.
  * El resumen no incluye localizadores ni datos personales.

---

### US-36 · Información contextual según mi ubicación
**Como** viajero desde el móvil,  
**quiero** ver información según mi ubicación (distancia y cómo llegar al aeropuerto, al hotel o al punto de retiro del auto),  
**para** moverme con más facilidad durante el viaje.

* **Criterios de aceptación:**
  * Mi ubicación se usa solo si otorgué el permiso.
  * Sin permiso, el resto de las funciones sigue disponible.