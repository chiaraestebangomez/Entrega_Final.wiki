## 1. Rendimiento

### QA-01 · Frescura de las actualizaciones

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Proveedor externo |
| **Estímulo** | Genera un cambio o cancelación de una reserva, o llega un correo de reserva nuevo |
| **Entorno** | Operación normal y día pico [Supuesto] |
| **Artefacto** | Sistema |
| **Respuesta** | Detecta el cambio, actualiza la reserva y la muestra en el itinerario indicando qué cambió |
| **Medida de respuesta** | Visible en $\le 5\text{ min}$ desde que lo genera la fuente |
| **User Stories asociadas** | US: 05, 06, 12, 13 |

---

### QA-02 · Tiempo de respuesta en web

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero desde un navegador |
| **Estímulo** | Consulta su panel de viajes o el detalle de un viaje |
| **Entorno** | Operación normal y día pico [Supuesto] |
| **Artefacto** | [Supuesto] Backend de consulta de itinerarios |
| **Respuesta** | Devuelve la información solicitada |
| **Medida de respuesta** | $\le 800\text{ ms}$ |
| **User Stories asociadas** | US: 19, 20 |

---

### QA-03 · Primer despliegue de contenido en móvil

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero desde la app móvil |
| **Estímulo** | Abre la app o el panel de viajes |
| **Entorno** | [Supuesto] Carga normal y día pico |
| **Artefacto** | [Supuesto] App móvil y APIs que la abastecen |
| **Respuesta** | Muestra el primer contenido útil |
| **Medida de respuesta** | First Contentful Paint $< 1{,}4\text{ s}$ |
| **User Stories asociadas** | US: 19, 21 |

---

### QA-04 · Aislamiento de la carga analítica

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Equipo de datos |
| **Estímulo** | Ejecuta una consulta analítica pesada sobre los datos de viajes |
| **Entorno** | Operación normal y día pico [Supuesto] |
| **Artefacto** | [Supuesto] Repositorio analítico separado |
| **Respuesta** | Corre la consulta sobre el repositorio analítico, sin competir con la base operativa |
| **Medida de respuesta** | [Supuesto] Degradación de QAS-01 y QAS-02 $\le 5\%$ |
| **User Stories asociadas** | US: 30, 31 |

---

### QA-24 · Tiempo de respuesta de recomendaciones

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero desde la web o la app móvil |
| **Estímulo** | Abre la sección de recomendaciones |
| **Entorno** | Operación normal y día pico [Supuesto] |
| **Artefacto** | [Supuesto] Módulo de recomendación |
| **Respuesta** | Devuelve recomendaciones personalizadas, separadas de sus viajes y con la agencia que las propone. Si falla la caché del recomendador, el `Service` responde sin recomendaciones; en el prototipo Redis es obligatorio para arrancar y la denylist responde `503` si falla, por lo que el resto del panel **no** queda disponible |
| **Medida de respuesta** | [Supuesto] $\le 800$ ms; 0 degradación de QAS-02 |
| **User Stories asociadas** | US: 27 |

---

## 2. Disponibilidad

### QA-05 · Disponibilidad global

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero en cualquier región del mundo |
| **Estímulo** | Intenta acceder al sistema |
| **Entorno** | Operación normal |
| **Artefacto** | Sistema completo |
| **Respuesta** | Atiende la solicitud sin interrupción |
| **Medida de respuesta** | ≤ 5 minutos/mes de inactividad no planificada (≈ 99,988% de disponibilidad) |
| **User Stories asociadas** | US: 02, 19 |

---

### QA-06 · Falla de un componente o región

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Falla de infraestructura |
| **Estímulo** | Se cae un nodo, una zona de disponibilidad o una región |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Backend, base de datos y balanceo de carga |
| **Respuesta** | Redirige el tráfico a réplicas sanas y sigue atendiendo sin intervención manual |
| **Medida de respuesta** | [Supuesto] Conmutación en $\le 30\text{ s}$ y 0 reservas confirmadas perdidas (requiere la topología objetivo con Patroni y réplica; el prototipo no la despliega, pero el outbox PostgreSQL protege los eventos ante reinicios del worker) |
| **User Stories asociadas** | US: transversal |

---

### QA-07 · Caída de un proveedor externo

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Proveedor externo o proveedor de correo |
| **Estímulo** | Deja de responder o responde con errores |
| **Entorno** | Operación normal o día pico [Supuesto] |
| **Artefacto** | [Supuesto] Conectores de integración |
| **Respuesta** | Aísla la falla, muestra los últimos datos conocidos con su hora de actualización, reintenta con espera creciente y retoma al recuperarse |
| **Medida de respuesta** | Sincronización retomada en $\le 5\text{ min}$ tras su recuperación |
| **User Stories asociadas** | US: 05, 11, 12 |

---

## 3. Escalabilidad

### QA-08 · Soporte de la carga nominal (15 M de cuentas y 2 M de usuarios activos por semana)

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | 2 M de usuarios activos por semana, sobre una base de 15 M de cuentas |
| **Estímulo** | Consultan y gestionan sus viajes, mientras el sistema sondea el correo y procesa las actualizaciones de las cuentas vinculadas [Supuesto] |
| **Entorno** | Operación normal, incluyendo los picos de domingo-lunes y jueves-viernes |
| **Artefacto** | Sistema completo ([Supuesto] con foco en el sondeo de correo, el procesamiento de actualizaciones y la base de datos) |
| **Respuesta** | Atiende todas las solicitudes y procesa todas las actualizaciones sin degradar el servicio |
| **Medida de respuesta** | [Supuesto] $\le 0{,}1\%$ de solicitudes fallidas por falta de capacidad; [Supuesto] uso de recursos $\le 70\%$ en picos, para dejar margen |
| **User Stories asociadas** | US: 04, 05, 12, 19 |

---

### QA-09 · Picos de uso semanales (domingo-lunes y jueves-viernes)

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Usuarios activos de domingo a lunes y de jueves a viernes |
| **Estímulo** | La cantidad de solicitudes simultáneas sube a [Supuesto] $\approx 3 \times$ el promedio durante la ventana |
| **Entorno** | Operación normal, en hora pico |
| **Artefacto** | [Supuesto] Sistema completo (con foco en la capa de consulta de itinerarios y la base de datos) |
| **Respuesta** | Aumenta la capacidad [Supuesto] de forma anticipada, según el patrón semanal, y la reduce al terminar la ventana |
| **Medida de respuesta** | [Supuesto] $\le 0{,}1\%$ de solicitudes fallidas por falta de capacidad; [Supuesto] capacidad lista antes del inicio de la ventana |
| **User Stories asociadas** | US: 12, 19, 20, 21 |

---

### QA-10 · Pico por disrupción masiva

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Miles de viajeros afectados a la vez |
| **Estímulo** | El tráfico y el volumen de actualizaciones suben hasta [Supuesto] $\approx 10 \times$ el promedio |
| **Entorno** | Disrupción masiva |
| **Artefacto** | Sistema completo |
| **Respuesta** | Escala automáticamente y prioriza la lectura de itinerarios y las actualizaciones por sobre tareas diferibles [Supuesto] |
| **Medida de respuesta** | [Supuesto] Escalado en $\le 5\text{ min}$, manteniendo QAS-01 ($5\text{ min}$) y QAS-02 ($800\text{ ms}$) durante el pico |
| **User Stories asociadas** | US: 12, 13, 19, 29 |

---

## 4. Interoperabilidad

### QA-11 · Integración con proveedores de viaje

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero |
| **Estímulo** | Trotamundos consulta detalles o recibe una actualización o cancelación |
| **Entorno** | Operación normal |
| **Artefacto** | Sistema completo |
| **Respuesta** | Interpreta el mensaje por API estándar y lo convierte al modelo interno de reserva |
| **Medida de respuesta** | [Supuesto] $100\%$ de los mensajes válidos interpretados; los inválidos se rechazan y registran sin afectar al resto |
| **User Stories asociadas** | US: 11, 12, 13 |

---

### QA-12 · Integración con proveedores de correo

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero |
| **Estímulo** | Trotamundos solicita los correos nuevos de un usuario autorizado |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Conector de correo |
| **Respuesta** | Lee solo los correos nuevos mediante el protocolo estándar del proveedor |
| **Medida de respuesta** | [Supuesto] Un proveedor de correo nuevo se agrega sin modificar el procesamiento de reservas |
| **User Stories asociadas** | US: 04, 05 |

---

### QA-13 · Compartir en redes sociales

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero |
| **Estímulo** | Elige compartir su itinerario en una red social |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Módulo de compartición y conector de la red social |
| **Respuesta** | Publica un resumen del itinerario por la API de la red, sin datos sensibles |
| **Medida de respuesta** | [Supuesto] $100\%$ de las publicaciones sin localizadores ni datos personales; agregar una red nueva sin cambiar el núcleo |
| **User Stories asociadas** | US: 35 |

---

## 5. Seguridad y privacidad

### QA-14 · Acceso seguro y autorizado al correo

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero que vincula su correo, o actor malicioso |
| **Estímulo** | Se otorga, se usa o se intenta usar el acceso al correo |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Conector de correo y almacén de credenciales |
| **Respuesta** | Exige consentimiento explícito, pide el mínimo permiso, no guarda contraseñas, cifra los tokens y deja de leer al revocarse |
| **Medida de respuesta** | [Supuesto] 0 accesos sin autorización; revocación efectiva en $\le 1\text{ min}$; 0 contenidos completos de correo almacenados |
| **User Stories asociadas** | US: 04, 06 |

---

### QA-15 · Aislamiento de los datos del usuario

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Usuario autenticado (o atacante) |
| **Estímulo** | Intenta consultar o modificar reservas y viajes de otro usuario |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Capa de acceso a datos y APIs |
| **Respuesta** | Rechaza el pedido por falta de autorización y lo registra |
| **Medida de respuesta** | [Supuesto] objetivo ≤ 50 ms para firma y revocación; no medido en el prototipo (pruebas funcionales, sin benchmarks con Redis real). |
| **User Stories asociadas** | US: 02, 03 |

---

### QA-16 · Itinerarios compartidos

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Persona no designada por el dueño |
| **Estímulo** | Intenta abrir un itinerario compartido |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Módulo de compartición |
| **Respuesta** | Rechaza la operación |
| **Medida de respuesta** | [Supuesto] $100\%$ de los accesos no designados denegados; revocación efectiva en $\le 1\text{ min}$ |
| **User Stories asociadas** | US: 32, 33, 34 |

---

### QA-17 · Integridad de los datos: reserva repetida por distintas vías

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Correo del viajero, proveedor externo o carga manual |
| **Estímulo** | Llega una reserva que ya existe, por una vía distinta a la que la creó |
| **Entorno** | Operación normal y día pico [Supuesto] |
| **Artefacto** | [Supuesto] Servicio de reservas y su modelo de datos |
| **Respuesta** | La identifica por proveedor, localizador y fechas y la unifica en un solo registro, conservando el origen de cada dato |
| **Medida de respuesta** | [Supuesto] $\ge 99{,}9\%$ de repetidas unificadas; 0 duplicados visibles |
| **User Stories asociadas** | US: 06, 16 |

---

### QA-18 · Integridad de los datos: datos contradictorios o cancelación del proveedor

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Proveedor externo |
| **Estímulo** | Informa datos distintos a los cargados, o la cancelación de una reserva |
| **Entorno** | Operación normal y día pico [Supuesto] |
| **Artefacto** | [Supuesto] Servicio de reservas y su modelo de datos |
| **Respuesta** | Hace prevalecer el dato del proveedor, avisa qué cambió y, si fue cancelación, marca la reserva como cancelada sin eliminarla |
| **Medida de respuesta** | $100\%$ de los conflictos resueltos a favor del proveedor y visibles en $\le 5\text{ min}$ (QAS-01); [Supuesto] $100\%$ de las cancelaciones conservadas |
| **User Stories asociadas** | US: 14, 15, 17 |

---

### QA-19 · Privacidad en la analítica

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Equipo de datos que consume los datos |
| **Estímulo** | Accede a los datos de viajes para analizarlos |
| **Entorno** | Operación normal |
| **Artefacto** | Bases de datos |
| **Respuesta** | Entrega datos de viaje sin identificadores directos en `analytics.reservation_facts`, respetando las normas de cada región [Supuesto]. Las señales del recomendador usan un bucket hash estable del `user_id` (seudonimización, sin salt). |
| **Medida de respuesta** | [Supuesto] 0 identificadores directos en `analytics.reservation_facts`; señales del recomendador seudonimizadas |
| **User Stories asociadas** | US: 30, 31 |

---

## 6. Modificabilidad

### QA-20 · Nuevo medio de transporte

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Equipo de desarrollo / negocio |
| **Estímulo** | Solicita soportar un nuevo medio de transporte |
| **Entorno** | Durante el desarrollo |
| **Artefacto** | [Supuesto] Modelo de reservas y conectores |
| **Respuesta** | Agrega un nuevo tipo de reserva con su conector mediante contrato e interfaz estándar |
| **Medida de respuesta** | [Supuesto] 0 modificaciones en los componentes centrales; esfuerzo $\le 10\text{ días-persona}$ |
| **User Stories asociadas** | US: 16, 19|

---

### QA-21 · Trazabilidad y evaluación futura

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Evaluador o nuevo integrante del equipo |
| **Estímulo** | Revisa o modifica una decisión de diseño |
| **Entorno** | Durante el desarrollo o la evaluación |
| **Artefacto** | ADRs, contratos (spec-driven), vistas y código |
| **Respuesta** | Rastrea cada decisión desde su ADR hasta el componente y el contrato que la implementan |
| **Medida de respuesta** | [Supuesto] $100\%$ de las decisiones arquitectónicas con ADR vinculado a su componente y contrato |
| **User Stories asociadas** | US: transversal |

---

### QA-22 · Operación internacional y multiregión

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Equipo de operaciones |
| **Estímulo** | Habilita el servicio en una nueva región o idioma |
| **Entorno** | Durante el despliegue |
| **Artefacto** | [Supuesto] Despliegue, datos y textos de la interfaz |
| **Respuesta** | Despliega la región con sus datos e incorpora el idioma sin cambios en la lógica de negocio |
| **Medida de respuesta** | [Supuesto] 0 cambios en el dominio; región operativa en $\le 1\text{ sprint}$; datos del usuario en su región asignada |
| **User Stories asociadas** | US: Transversal |

---

## 7. Usabilidad

### QA-23 · Interfaz rica con GPS

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero en la app móvil |
| **Estímulo** | Abre un viaje en curso |
| **Entorno** | Dispositivo con GPS y permiso otorgado |
| **Artefacto** | [Supuesto] App móvil |
| **Respuesta** | Usa la ubicación para ofrecer información contextual (distancia, cómo llegar); sin permiso, sigue funcionando sin esas funciones |
| **Medida de respuesta** | [Supuesto] Información contextual en $\le 2\text{ s}$ tras obtener la ubicación; $100\%$ de las demás funciones disponibles sin permiso |
| **User Stories asociadas** | US: 36 |

--- 

### QA-25 · Incorporación del feedback del viajero

| Elemento | Descripción |
| :--- | :--- |
| **Fuente del estímulo** | Viajero |
| **Estímulo** | Marca una recomendación como de interés, la descarta o ajusta parámetros |
| **Entorno** | Operación normal |
| **Artefacto** | [Supuesto] Módulo de recomendación |
| **Respuesta** | Registra la señal, actualiza la lista de inmediato y aporta la señal anonimizada al siguiente entrenamiento |
| **Medida de respuesta** | [Supuesto] Lista refinada en $\le 1$ s; 100 % de las descartadas sin volver a mostrarse; señal incorporada al modelo en $\le 24$ h |
| **User Stories asociadas** | US: 28, 37 |


