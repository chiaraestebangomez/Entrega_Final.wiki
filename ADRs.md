# ADR-01: Selección del Estilo Arquitectónico Base (Monolito Modular)

* **Estatus:** Aceptado (Accepted)   
* **Iteración:** 2
---

## 1. Contexto de la Decisión

Para el inicio del diseño arquitectónico (*Greenfield*) del sistema Trotamundos, se debe establecer la estructura arquitectónica de nivel superior que soporte los requerimientos funcionales primarios de gestión de cuentas y acceso (`US-01` a `US-03`).

El sistema debe ofrecer servicio tanto para navegadores Web como para aplicaciones móviles nativas (`CON-02`), soportando un crecimiento proyectado de 15 millones de cuentas de usuario y 2 millones de usuarios activos semanales (`QA-08`). Dado que se trata de un proyecto de startup en etapa inicial, existe una restricción presupuestaria y operativa estricta (`CON-03`) que exige maximizar la velocidad de desarrollo del prototipo y minimizar la complejidad de infraestructura inicial.

---

## 2. Opciones Consideradas

1. **Opción A: Monolito Modular [SELECCIONADO]**  
   Sistema empaquetado y desplegado como una única unidad ejecutable, pero organizado internamente en módulos fuertemente encapsulados y desacoplados por subdominio funcional (`AuthModule`, `ItineraryModule`, `AnalyticsModule`, etc.).

2. **Opción B: Microservicios con Arquitectura Orientada a Eventos (EDA) [RECHAZADO]**  
   Descomposición prematura en múltiples servicios autónomos desplegados independientemente con bases de datos separadas por microservicio.

3. **Opción C: Arquitectura Orientada a Servicios (SOA / Serverless) [RECHAZADO]**  
   Distribución de la lógica en funciones administradas (FaaS) o servicios orquestados por un bus centralizado.

---

## 3. Decisión Tomada

Se selecciona la **Opción A: Monolito Modular**.

### Justificación
En las etapas iniciales de una startup, la sobrecarga operativa y de red que introducen los microservicios reduce drásticamente la productividad del equipo sin ofrecer un retorno de inversión inmediato. El Monolito Modular permite:

* Desarrollar rápidamente la aplicación garantizando baja complejidad operativa (`CON-03`).
* Mantener una estricta cohesión y aislamiento entre módulos a nivel de código y datos.
* Habilitar la posibilidad de migrar módulos específicos a microservicios independientes en el futuro mediante el patrón *Strangler Fig* (Higuera Estranguladora) si la escala de tráfico o de equipo lo justifica.

---

## 4. Consecuencias

### Consecuencias Positivas
* **Alta Velocidad de Desarrollo y Despliegue:** Un único artefacto desplegable simplifica el entorno de ejecución, las pruebas de integración y el pipeline de entrega.
* **Bajo Costo Operativo:** Cumple con la restricción presupuestaria (`CON-03`) al evitar la necesidad de orquestadores complejos o trazabilidad distribuida en la primera etapa.
* **Evolucionabilidad:** Facilita la refactorización interna y establece fronteras claras para futuras extracciones de módulos.

### Consecuencias Negativas y Estrategias de Mitigación
* **Escalado Global de la Unidad:** Para escalar cualquier módulo en particular, se debe replicar la unidad ejecutable completa.
  * **Mitigación:** Se diseñará el monolito con nodos sin estado detrás de un balanceador de carga para permitir un auto-escalado horizontal simple y económico.
* **Riesgo de Acoplamiento Indebido:** Posible degradación del código si no se respetan las fronteras entre módulos.
  * **Mitigación:** Se establecerá un aislamiento de datos por esquemas independientes en la base de datos y se prohibirán los `JOIN`s cruzados entre módulos.

# ADR-02: Ingesta Asincrónica por Colas e Integración Resiliente mediante Adaptadores y Circuit Breaker

**Estatus:** Aceptado (Accepted)\
**Iteración:** 2

## 1. Contexto de la decisión

Tras establecer el Monolito Modular en la Iteración 1, la Iteración 2 define la estructura e interacción interna de los módulos del backend (`ItineraryModule`, `WorkerIngestion`, `AdaptersProvider` y `AnalyticsModule`) para soportar:

- La ingesta automática de reservas desde correos electrónicos (US-04 a US-06).
- La integración con APIs de proveedores externos (US-11/US-12).
- La consolidación del itinerario (US-16/US-17).
- La generación de reportes analíticos para agencias (US-30/US-31).

La estructura debe satisfacer los siguientes escenarios de calidad:

| Escenario | Atributo | Medida de respuesta |
| :-- | :-- | :-- |
| **QAS-01** | Frescura e ingesta | Una reserva recibida por correo se refleja en el itinerario en un máximo de 5 minutos. |
| **QAS-02** | Rendimiento web | La interfaz responde en menos de 800 ms mientras se procesan reservas en segundo plano. |
| **QAS-04** | Aislamiento analítico | Los reportes masivos degradan el motor OLTP en un máximo del 5 %. |
| **QAS-07** | Resiliencia a terceros | Ante la caída de una API externa, el sistema falla rápido (fast-fail) y responde desde caché, sin afectar la disponibilidad general. |
| **QAS-20** | Extensibilidad | Incorporar un nuevo proveedor de transporte toma menos de 10 días-persona. |

> Nomenclatura: en este ADR y en todos los diagramas se usa **QAS-xx**. Los pasos de la Iteración 2 deben alinearse a esta misma notación.

## 2. Opciones consideradas

### Opción A: Ingesta asincrónica por colas, adaptadores con Circuit Breaker y réplica analítica (CQRS) — SELECCIONADA

- **Procesamiento asincrónico por colas:** `WorkerIngestion` recibe la notificación, persiste el comprobante crudo de forma durable, confirma la recepción al origen y encola la tarea para su procesamiento diferido.
- **Patrón Adaptador (`ITransportAdapter`) + Circuit Breaker:** los contratos heterogéneos de los proveedores quedan detrás de adaptadores desacoplados, protegidos por un cortacircuitos que ejecuta fast-fail y retorna datos en caché (stale data) si la API externa falla.
- **Segregación analítica (CQRS / Read Replica):** las consultas de reportes se redirigen a una réplica de lectura dedicada (`DB_OLAP`).

### Opción B: Integración sincrónica bloqueante punto a punto y consultas directas sobre la base transaccional — RECHAZADA

Procesamiento sincrónico del correo en el mismo hilo HTTP de la petición, acoplamiento directo a los formatos de cada proveedor y reportes analíticos masivos sobre `DB_OLTP`.

- Incumple **QAS-02**: la petición HTTP queda bloqueada esperando a terceros (más de 800 ms).
- Incumple **QAS-04**: las consultas analíticas bloquean las tablas de los viajeros activos.

### Opción C: Ingesta por procesos batch nocturnos con modificación directa de código — RECHAZADA

Acumulación de correos y pasajes para procesarlos una vez al día (Cron Job / ETL), e integración de nuevos proveedores modificando directamente la lógica del módulo principal.

- Incumple **QAS-01**: las reservas tardarían horas en aparecer.
- Incumple **QAS-20**: cada nuevo proveedor exige refactorizar el núcleo.

## 3. Decisión tomada

Se selecciona la **Opción A**.

**Justificación:**

- **Latencia web (QAS-02) y frescura (QAS-01):** al desacoplar la ingesta mediante colas asincrónicas, el servidor web no bloquea sus hilos esperando servicios externos. La interfaz responde en menos de 800 ms mientras la reserva se procesa en segundo plano dentro del límite de 5 minutos.
- **Aislamiento de fallas (QAS-07) y extensibilidad (QAS-20):** el patrón Adapter aísla la lógica del dominio de los protocolos cambiantes de aerolíneas y hoteles, y permite sumar nuevos transportes en menos de 10 días-persona. Ante caídas externas, el Circuit Breaker evita el consumo de recursos en reintentos infinitos y responde desde caché.
- **Protección del motor transaccional (QAS-04):** las lecturas analíticas sobre `DB_OLAP` evitan bloqueos de tablas en `DB_OLTP`.

### Reglas de ingesta que forman parte de la decisión

1. **Persistir antes de confirmar.** `WorkerIngestion` guarda el comprobante crudo en una tabla de eventos pendientes (patrón outbox) en `DB_OLTP` antes de responder al origen. La cola en memoria solo distribuye el trabajo; la fuente de verdad del evento es la tabla.
2. **Recuperación al arranque.** Al iniciar el proceso, el worker vuelve a encolar los eventos pendientes no procesados, de modo que una caída no pierde reservas (QAS-01).
3. **Procesamiento idempotente.** `ItineraryModule` descarta eventos ya aplicados, para tolerar reintentos y reencolados.
4. **Canales de entrada.** Con **webhook**, la confirmación es un `HTTP 200 OK` devuelto tras persistir el comprobante. Con **IMAP**, no hay respuesta HTTP: el mensaje se marca como leído solo después de persistirlo.

## 4. Consecuencias

### Positivas (+)

- **Resiliencia operativa:** las fallas en APIs de terceros quedan contenidas en la capa de adaptadores y no afectan la disponibilidad general.
- **Experiencia de usuario fluida:** la interfaz responde de inmediato, sin congelarse durante la lectura o sincronización de pasajes.
- **Protección de datos:** la degradación del motor OLTP se mantiene por debajo del 5 % frente a reportes complejos.
- **Sin pérdida de reservas:** al persistir antes de confirmar, un reinicio del proceso no descarta eventos pendientes.

### Negativas (−) y mitigaciones

| Consecuencia | Mitigación |
| :-- | :-- |
| **Consistencia eventual temporal:** hasta 5 minutos entre que llega el correo y se refleja en la vista principal. | La interfaz muestra un estado intermedio ("Procesando reserva en segundo plano..."). `ItineraryModule` expone el estado de cada ingesta (pendiente, procesada, con error) y los controladores REST lo entregan a la interfaz. |
| **Costo adicional de infraestructura:** requiere mantener la réplica de lectura `DB_OLAP`. | Replicación asíncrona nativa de PostgreSQL, con bajo consumo de recursos. |
| **Pérdida de eventos si cae el proceso:** la cola en memoria no sobrevive a un reinicio. | Reglas 1 y 2 de la sección 3: tabla de eventos pendientes y recuperación al arranque. |
| **Mayor complejidad en la ingesta:** hay que gestionar estados, reintentos e idempotencia. | Eventos con estado explícito y límite de reintentos, con registro de los fallidos para revisión. |
| **Datos desactualizados ante caídas externas:** con el circuito abierto se responde con datos en caché. | La respuesta indica que el dato proviene de caché (stale data) y cuándo se obtuvo por última vez. |

## 5. Elementos afectados

| Elemento | Responsabilidad en esta decisión |
| :-- | :-- |
| `WorkerIngestion` | Recibe webhooks/IMAP, extrae el comprobante, lo persiste y lo encola. |
| Cola de eventos en memoria | Distribuye el procesamiento diferido hacia `ItineraryModule`. |
| `ItineraryModule` | Consume eventos, persiste en `itinerary_schema` y expone el estado de la ingesta. |
| `AdaptersProvider` | Traduce llamadas a proveedores mediante `ITransportAdapter`, protegidas por Circuit Breaker y Retry. |
| `AnalyticsModule` | Resuelve reportes de agencias sobre `DB_OLAP` en modo solo lectura. |
| `DB_OLTP` / `DB_OLAP` | Almacenamiento transaccional y réplica analítica con replicación asíncrona. |


# ADR-03: Alta Disponibilidad con Patroni Failover, Capa de Borde CDN y Hash Sharding en PostgreSQL

**Estatus:** Aceptado (Accepted)\
**Fecha:** 2026-10-27\
**Decisores:** Equipo de Arquitectura de Software\
**Iteración:** 3

## 1. Contexto de la decisión

Con la estructura lógica y los módulos internos definidos en las iteraciones previas, la Iteración 3 define la topología de despliegue físico/virtual y la estrategia de persistencia de datos para garantizar la continuidad del negocio y el rendimiento ante un uso masivo. Los drivers son:

| Driver | Atributo | Medida de respuesta |
| :-- | :-- | :-- |
| **CON-01** (restricción) | Escala de cuentas | El sistema debe soportar 15 millones de cuentas de usuario, con datos particionados por hash de `usuario_id`. |
| **QAS-08** | Picos de tráfico | Absorber picos de hasta 10× el tráfico normal sin saturar la infraestructura. |
| **QAS-05** | Disponibilidad | 99.9 % anual, sin punto único de falla. |
| **QAS-06** | Tolerancia a fallas | Failover automático de base de datos en ≤ 30 s con RPO = 0 (ninguna reserva confirmada se pierde). |
| **QAS-03** | Rendimiento móvil | First Contentful Paint (FCP) ≤ 1.4 s en clientes móviles. |

> Nomenclatura: en este ADR y en los diagramas se usa **QAS-xx**. Los pasos de la Iteración 3 deben alinearse a la misma notación (hoy usan `QA-xx`).

## 2. Opciones consideradas

### Opción A: Nodos stateless redundantes, capa de borde con CDN, replicación síncrona con Patroni y hash sharding por `usuario_id` — SELECCIONADA

- **Capa de borde (Edge / CDN):** distribución y caché de activos estáticos mediante CDN Cloudflare, con terminación TLS cercana al usuario, para optimizar el acceso móvil.
- **Nodos backend sin estado:** un conjunto de instancias del Monolito Modular detrás de un balanceador de carga (ALB), con al menos dos nodos activos y escalado horizontal ante picos. El estado de sesión se centraliza en un clúster Redis.
- **Redundancia y failover automático de base de datos:** cada shard de PostgreSQL cuenta con un primario y un standby con replicación síncrona (referida en la documentación como semi-síncrona), gestionados por Patroni para conmutar automáticamente en ≤ 30 s con RPO = 0. El nodo standby opera como *warm spare*.
- **Particionado (hash sharding):** distribución horizontal de las tablas principales de PostgreSQL según el hash de `usuario_id`.

### Opción B: Redundancia activa multimaestro sin CDN — RECHAZADA

Clúster de base de datos con múltiples nodos de escritura activos simultáneamente y sin capa de distribución en el borde.

- **Riesgo de corrupción e inconsistencia:** la alta complejidad de resolver colisiones en transacciones concurrentes sobre un mismo itinerario compromete la integridad de los datos transaccionales.
- Incumple **QAS-03**: sin CDN, los activos estáticos se sirven directamente desde el origen.
- Ventaja descartada: aprovecha el 100 % de la capacidad de cómputo de todos los nodos.

### Opción C: Escalado vertical (scale-up) de servidor único sin replicación — RECHAZADA

Incremento de CPU y memoria en un único servidor de aplicación y base de datos, sin nodos de respaldo ni particionado.

- Incumple **QAS-05** y **QAS-06**: cualquier falla de hardware provoca caídas prolongadas y pérdida irrecuperable de datos.
- Incumple **QAS-08** y **CON-01**: un único servidor tiene un techo de crecimiento para picos de 10× y 15 millones de cuentas.
- Ventaja descartada: simplicidad total de administración.

## 3. Decisión tomada

Se selecciona la **Opción A**.

**Justificación:**

- **RPO = 0 y uptime (QAS-05, QAS-06):** la replicación síncrona de PostgreSQL, orquestada por Patroni, permite que ante la caída del primario el standby sea promocionado en ≤ 30 s sin haber perdido una sola reserva confirmada. La redundancia en todas las capas evita puntos únicos de falla y sostiene el 99.9 % anual.
- **Escala y picos (CON-01, QAS-08):** el hash sharding por `usuario_id` distribuye de forma uniforme escrituras e índices entre los shards para 15 millones de cuentas. Los nodos de cómputo sin estado se suman o retiran tras el ALB para absorber picos de 10×.
- **Latencia móvil (QAS-03):** la CDN de Cloudflare atiende los activos estáticos desde el borde y logra un FCP ≤ 1.4 s en dispositivos móviles.

### Reglas que forman parte de la decisión

1. **Patroni sin punto único de falla.** Patroni se ejecuta como agente en cada nodo PostgreSQL y coordina la elección de primario mediante un almacén de consenso distribuido (DCS, por ejemplo etcd) con varios miembros. No existe un monitor único.
2. **Un par primario/standby por shard.** El RPO = 0 y el failover aplican a cada shard por separado.
3. **Enrutamiento por clave de shard.** La capa de acceso a datos dirige cada consulta al shard que corresponde al hash de `usuario_id`.
4. **Sesiones replicadas.** El clúster Redis se despliega con replicación, para que la caída de un nodo no invalide las sesiones.
5. **Analítica consolidada.** Las consultas que cruzan shards se resuelven en `DB_OLAP` (réplica de lectura de la Iteración 2), que debe consolidar los datos de todos los shards.

## 4. Consecuencias

### Positivas (+)

- **Resiliencia de datos:** las reservas confirmadas quedan protegidas ante fallas de hardware en los servidores transaccionales.
- **Escalabilidad elástica de cómputo:** al no guardar estado en los servidores de aplicación, se agregan o quitan nodos tras el balanceador sin interrumpir el servicio.
- **Reducción de carga al origen:** la CDN absorbe la mayor parte de las peticiones estáticas de aplicaciones móviles y navegadores.
- **Escalabilidad de escritura:** el sharding reparte la carga de escrituras entre varios primarios.

### Negativas (−) y mitigaciones

| Consecuencia | Mitigación |
| :-- | :-- |
| **Consultas cross-shard costosas:** reportes o búsquedas globales sin `usuario_id` obligarían a escanear varios shards. | Se redirigen a `DB_OLAP` (CQRS, Iteración 2), que consolida los shards. |
| **Recursos inactivos en standby:** el nodo secundario consume recursos a la espera de un failover. | Se usa para lecturas de solo lectura que no requieran consistencia estricta en tiempo real. |
| **Mayor latencia de escritura:** con replicación síncrona, cada commit espera la confirmación del standby, y si el standby no responde las escrituras pueden bloquearse. | Monitoreo y alertas sobre el estado de la réplica. Debe definirse la política ante la pérdida del standby: bloquear escrituras para mantener RPO = 0, o degradar temporalmente a replicación asíncrona. |
| **Complejidad operativa del sharding:** el cambio del número de shards exige redistribuir datos. | Dimensionar la cantidad inicial de shards con margen para el crecimiento hasta 15 millones de cuentas. |
| **Costo de infraestructura:** standbys, DCS, clúster Redis y CDN. | Escalado elástico del cómputo para pagar capacidad solo durante los picos. |

## 5. Elementos afectados

| Elemento | Responsabilidad en esta decisión |
| :-- | :-- |
| CDN Cloudflare | Caché de activos estáticos y terminación TLS cercana al usuario (HTTPS, 443). |
| Balanceador de carga (ALB) | Distribuye el tráfico entre los nodos backend activos (HTTP/2, 8080). |
| Nodos backend | Instancias stateless del Monolito Modular, escalables horizontalmente. |
| Clúster Redis | Sesiones de usuario centralizadas (RESP, 6379). |
| PostgreSQL (shards primarios) | Escrituras particionadas por hash de `usuario_id` (5432). |
| PostgreSQL (standbys) | Réplica síncrona por shard, lecturas tolerantes a rezago y promoción por Patroni. |
| Patroni + DCS | Detección de fallas y promoción automática (API de salud, 8008). |
| `DB_OLAP` | Consultas analíticas y cross-shard sobre datos consolidados. |

### Relación con ADR-02

Al particionar `DB_OLTP` por `usuario_id`, la tabla de eventos pendientes de ingesta de correos debe definirse como global o asociarse al usuario antes de persistirse, y la replicación hacia `DB_OLAP` debe cubrir todos los shards.