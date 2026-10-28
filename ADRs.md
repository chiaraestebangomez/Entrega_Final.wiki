# 📝 ADR-01: Selección del Estilo Arquitectónico Base (Monolito Modular)

* **Estatus**: **Aceptado (Accepted)**
* **Fecha**: 2026-10-28
* **Decisores**: Equipo de Arquitectura de Software
* **Origen de Decisión**: Iteración 1 — Paso 4 (Tabla 1.4.1: Evaluación de Estilos Arquitectónicos Base)

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
Para el diseño inicial (*Greenfield*) de la plataforma **Trotamundos**, se requiere definir la estructura arquitectónica de nivel superior que organice los subdominios funcionales del sistema (Cuentas `US-01..03`, Ingesta `US-04..06`, Integración con Proveedores `US-11/12`, Itinerarios `US-16/17` y Analítica `US-30/31`). 

El sistema debe ofrecer servicio tanto para navegadores **Web** como para **aplicaciones móviles nativas** (`CON-02`), bajo una restricción presupuestaria y de tiempo propia de una startup que exige minimizar la complejidad técnica y operativa inicial para acelerar la entrega del prototipo (`CON-03`), manteniendo la capacidad de evolucionar hacia los escenarios de rendimiento, resiliencia y alta disponibilidad (`QAS-01`, `QAS-02`, `QAS-04`, `QAS-05`).

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Restricción Presupuestaria y de Tiempo (`CON-03`)**: Favorecer baja complejidad operativa y desarrollo rápido del prototipo.
* **Acceso Multiplataforma (`CON-02`)**: Interfaz unificada para clientes Web y Móviles.
* **Mantenibilidad y Modificabilidad**: Organizar el código en límites de subdominio claros y desacoplados.
* **Evolucionabilidad Futura**: Permitir la migración progresiva a arquitecturas distribuidas si la escala lo exige sin reescribir el sistema.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Monolito Modular (SELECCIONADO)**
Sistema empaquetado y desplegado como un **único ejecutable o contenedor**, pero organizado internamente en capas estipuladas y módulos fuertemente encapsulados y desacoplados por subdominio (`AuthModule`, `ItineraryModule`, `WorkerIngestion`, `AdaptersProvider`, `AnalyticsModule`).
* **Ventajas (Pros)**:
  * ✓ **Máxima velocidad de desarrollo y despliegue inicial**: Minimiza la complejidad técnica y evita la sobrecarga de infraestructura distribuida (`CON-03`).
  * ✓ **Mantenibilidad y modularidad**: Aislamiento claro de código entre subdominios.
  * ✓ **Base de código unificada**: Facilidad para realizar pruebas globales e integración continua.
  * ✓ **Evolucionabilidad**: Permite extraer módulos específicos a microservicios independientes en el futuro mediante el patrón Higuera Estranguladora (*Strangler Fig*).
* **Desventajas (Contras)**:
  * ❌ **Escalamiento Global**: Para escalar un componente individual se debe replicar toda la unidad ejecutable.
  * ❌ Requiere estricta disciplina en el código para no violar los límites entre módulos.

#### **Opción B: Microservicios con Arquitectura Orientada a Eventos / EDA (RECHAZADO)**
Descomposición prematura en múltiples servicios autónomos con bases de datos independientes por servicio, comunicados de forma asincrónica mediante un bus de eventos (ej. Kafka).
* **Ventajas (Pros)**:
  * • Escalabilidad elástica e independiente por servicio ante picos de carga.
  * • Aislamiento total de fallas entre servicios en tiempo de ejecución (`QAS-04`, `QAS-05`).
* **Desventajas (Contras)**:
  * ❌ **Alta complejidad técnica y operativa**: Requiere orquestadores, trazabilidad distribuida y gestión de consistencia eventual (`CON-03`).
  * ❌ En etapas iniciales de un proyecto, reduce drásticamente la productividad del equipo sin ofrecer retorno de inversión inmediato.

#### **Opción C: Arquitectura Orientada a Servicios / SOA Tradicional con ESB (RECHAZADO)**
Servicios corporativos desacoplados cuyas interacciones y transformaciones de datos son orquestadas centralmente por un Bus de Servicios Empresariales (ESB).
* **Ventajas (Pros)**:
  * • Simplifica la transformación y ruteo de formatos heterogéneos de correos y proveedores externos.
  * • Gobierno centralizado de integraciones.
* **Desventajas (Contras)**:
  * ❌ El ESB representa un **punto único de falla** y un cuello de botella que perjudica la disponibilidad (`QAS-05`).
  * ❌ Alto acoplamiento en el bus de integración y elevada complejidad de mantenimiento.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Monolito Modular**.

En las etapas iniciales de un sistema (*Greenfield*), la sobrecarga de infraestructura de los microservicios reduce la productividad del equipo sin ofrecer un retorno de inversión inmediato. El Monolito Modular permite acotar el alcance, desarrollar rápidamente el prototipo y cumplir con los escenarios de calidad aplicando tácticas internas de desacoplamiento (ingesta asincrónica para `QAS-01`, aislamiento de datos analíticos para `QAS-04` y patrón *Circuit Breaker* en adaptadores para `QAS-07`), manteniendo además la puerta abierta a una transición suave mediante el patrón *Strangler Fig* si el volumen de tráfico futuro lo justifica.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Mantiene costos operativos mínimos y alta velocidad de iteración en la fase inicial del proyecto (`CON-03`).
* **Consecuencia Positiva**: Las llamadas entre módulos se ejecutan en memoria local, evitando la latencia de red de las arquitecturas distribuidas (`QAS-02`).
* **Consecuencia Negativa (Riesgo de Acoplamiento)**: Riesgo de degradación de las fronteras entre módulos por malas prácticas de desarrollo.
  * *Mitigación*: Se establece la segregación lógica de esquemas de base de datos independientes por módulo (`auth_schema`, `itinerary_schema`, etc.) y se prohíben estrictamente los *JOINs* SQL cruzados entre esquemas.
* **Consecuencia Negativa (Escalado de Unidad Completa)**: Replicación de todo el contenedor al escalar.
  * *Mitigación*: Se diseñará el monolito con nodos sin estado (*stateless*) detrás de un balanceador de carga para permitir escalado horizontal simple.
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
| **QA-01** | Frescura e ingesta | Una reserva recibida por correo se refleja en el itinerario en un máximo de 5 minutos. |
| **QA-02** | Rendimiento web | La interfaz responde en menos de 800 ms mientras se procesan reservas en segundo plano. |
| **QA-04** | Aislamiento analítico | Los reportes masivos degradan el motor OLTP en un máximo del 5 %. |
| **QA-07** | Resiliencia a terceros | Ante la caída de una API externa, el sistema falla rápido (fast-fail) y responde desde caché, sin afectar la disponibilidad general. |
| **QA-20** | Extensibilidad | Incorporar un nuevo proveedor de transporte toma menos de 10 días-persona. |


## 2. Opciones consideradas

### Opción A: Ingesta asincrónica por colas, adaptadores con Circuit Breaker y réplica analítica (CQRS) — SELECCIONADA

- **Procesamiento asincrónico por colas:** `WorkerIngestion` recibe la notificación, persiste el comprobante crudo de forma durable, confirma la recepción al origen y encola la tarea para su procesamiento diferido.
- **Patrón Adaptador (`ITransportAdapter`) + Circuit Breaker:** los contratos heterogéneos de los proveedores quedan detrás de adaptadores desacoplados, protegidos por un cortacircuitos que ejecuta fast-fail y retorna datos en caché (stale data) si la API externa falla.
- **Segregación analítica (CQRS / Read Replica):** las consultas de reportes se redirigen a una réplica de lectura dedicada (`DB_OLAP`).

### Opción B: Integración sincrónica bloqueante punto a punto y consultas directas sobre la base transaccional — RECHAZADA

Procesamiento sincrónico del correo en el mismo hilo HTTP de la petición, acoplamiento directo a los formatos de cada proveedor y reportes analíticos masivos sobre `DB_OLTP`.

- Incumple **QA-02**: la petición HTTP queda bloqueada esperando a terceros (más de 800 ms).
- Incumple **QA-04**: las consultas analíticas bloquean las tablas de los viajeros activos.

### Opción C: Ingesta por procesos batch nocturnos con modificación directa de código — RECHAZADA

Acumulación de correos y pasajes para procesarlos una vez al día (Cron Job / ETL), e integración de nuevos proveedores modificando directamente la lógica del módulo principal.

- Incumple **QA-01**: las reservas tardarían horas en aparecer.
- Incumple **QA-20**: cada nuevo proveedor exige refactorizar el núcleo.

## 3. Decisión tomada

Se selecciona la **Opción A**.

**Justificación:**

- **Latencia web (QA-02) y frescura (QA-01):** al desacoplar la ingesta mediante colas asincrónicas, el servidor web no bloquea sus hilos esperando servicios externos. La interfaz responde en menos de 800 ms mientras la reserva se procesa en segundo plano dentro del límite de 5 minutos.
- **Aislamiento de fallas (QA-07) y extensibilidad (QA-20):** el patrón Adapter aísla la lógica del dominio de los protocolos cambiantes de aerolíneas y hoteles, y permite sumar nuevos transportes en menos de 10 días-persona. Ante caídas externas, el Circuit Breaker evita el consumo de recursos en reintentos infinitos y responde desde caché.
- **Protección del motor transaccional (QA-04):** las lecturas analíticas sobre `DB_OLAP` evitan bloqueos de tablas en `DB_OLTP`.

### Reglas de ingesta que forman parte de la decisión

1. **Persistir antes de confirmar.** `WorkerIngestion` guarda el comprobante crudo en una tabla de eventos pendientes (patrón outbox) en `DB_OLTP` antes de responder al origen. La cola en memoria solo distribuye el trabajo; la fuente de verdad del evento es la tabla.
2. **Recuperación al arranque.** Al iniciar el proceso, el worker vuelve a encolar los eventos pendientes no procesados, de modo que una caída no pierde reservas (QA-01).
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
**Iteración:** 3

## 1. Contexto de la decisión

Con la estructura lógica y los módulos internos definidos en las iteraciones previas, la Iteración 3 define la topología de despliegue físico/virtual y la estrategia de persistencia de datos para garantizar la continuidad del negocio y el rendimiento ante un uso masivo. Los drivers son:

| Driver | Atributo | Medida de respuesta |
| :-- | :-- | :-- |
| **CON-01** (restricción) | Escala de cuentas | El sistema debe soportar 15 millones de cuentas de usuario, con datos particionados por hash de `usuario_id`. |
| **QA-08** | Picos de tráfico | Absorber picos de hasta 10× el tráfico normal sin saturar la infraestructura. |
| **QA-05** | Disponibilidad | 99.9 % anual, sin punto único de falla. |
| **QA-06** | Tolerancia a fallas | Failover automático de base de datos en ≤ 30 s con RPO = 0 (ninguna reserva confirmada se pierde). |
| **QA-03** | Rendimiento móvil | First Contentful Paint (FCP) ≤ 1.4 s en clientes móviles. |


## 2. Opciones consideradas

### Opción A: Nodos stateless redundantes, capa de borde con CDN, replicación síncrona con Patroni y hash sharding por `usuario_id` — SELECCIONADA

- **Capa de borde (Edge / CDN):** distribución y caché de activos estáticos mediante CDN Cloudflare, con terminación TLS cercana al usuario, para optimizar el acceso móvil.
- **Nodos backend sin estado:** un conjunto de instancias del Monolito Modular detrás de un balanceador de carga (ALB), con al menos dos nodos activos y escalado horizontal ante picos. El estado de sesión se centraliza en un clúster Redis.
- **Redundancia y failover automático de base de datos:** cada shard de PostgreSQL cuenta con un primario y un standby con replicación síncrona (referida en la documentación como semi-síncrona), gestionados por Patroni para conmutar automáticamente en ≤ 30 s con RPO = 0. El nodo standby opera como *warm spare*.
- **Particionado (hash sharding):** distribución horizontal de las tablas principales de PostgreSQL según el hash de `usuario_id`.

### Opción B: Redundancia activa multimaestro sin CDN — RECHAZADA

Clúster de base de datos con múltiples nodos de escritura activos simultáneamente y sin capa de distribución en el borde.

- **Riesgo de corrupción e inconsistencia:** la alta complejidad de resolver colisiones en transacciones concurrentes sobre un mismo itinerario compromete la integridad de los datos transaccionales.
- Incumple **QA-03**: sin CDN, los activos estáticos se sirven directamente desde el origen.
- Ventaja descartada: aprovecha el 100 % de la capacidad de cómputo de todos los nodos.

### Opción C: Escalado vertical (scale-up) de servidor único sin replicación — RECHAZADA

Incremento de CPU y memoria en un único servidor de aplicación y base de datos, sin nodos de respaldo ni particionado.

- Incumple **QA-05** y **QA-06**: cualquier falla de hardware provoca caídas prolongadas y pérdida irrecuperable de datos.
- Incumple **QA-08** y **CON-01**: un único servidor tiene un techo de crecimiento para picos de 10× y 15 millones de cuentas.
- Ventaja descartada: simplicidad total de administración.

## 3. Decisión tomada

Se selecciona la **Opción A**.

**Justificación:**

- **RPO = 0 y uptime (QA-05, QA-06):** la replicación síncrona de PostgreSQL, orquestada por Patroni, permite que ante la caída del primario el standby sea promocionado en ≤ 30 s sin haber perdido una sola reserva confirmada. La redundancia en todas las capas evita puntos únicos de falla y sostiene el 99.9 % anual.
- **Escala y picos (CON-01, QA-08):** el hash sharding por `usuario_id` distribuye de forma uniforme escrituras e índices entre los shards para 15 millones de cuentas. Los nodos de cómputo sin estado se suman o retiran tras el ALB para absorber picos de 10×.
- **Latencia móvil (QA-03):** la CDN de Cloudflare atiende los activos estáticos desde el borde y logra un FCP ≤ 1.4 s en dispositivos móviles.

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


# ADR-04: Autenticación Stateless con JWT de Vida Corta, Refresh Token en Redis y Contratos de API Spec-Driven

**Estatus:** Aceptado (Accepted)   
**Iteración:** 4

## 1. Contexto de la decisión

Con la estructura lógica (Iteraciones 1 y 2) y la infraestructura de alta disponibilidad (Iteración 3) ya definidas, la Iteración 4 diseña la autenticación del `AuthModule` y la capa de entrada del monolito para:

- Soportar la gestión de cuentas de los viajeros: registro, inicio y cierre de sesión (US-01 a US-03).
- Validar credenciales y tokens de forma rápida y stateless.
- Garantizar que cada viajero acceda únicamente a su propia información.
- Formalizar los contratos de la API antes de escribir el código (Spec-Driven).

Los drivers de la decisión son:

| Driver | Atributo | Medida de respuesta |
| :--- | :--- | :--- |
| **QA-15** | Autenticación y aislamiento | La validación del token en cada solicitud toma ≤ 50 ms, y cada viajero accede solo a su propia información. |
| **CON-02** (restricción) | Web y móvil | Un mismo mecanismo y los mismos endpoints REST sirven a ambos clientes. |
| **CON-03** (restricción) | Baja complejidad operativa | Solución simple, consistente con el monolito modular y sin servicios nuevos (reutiliza el Redis de la Iteración 3). |
| **CON-06** (restricción) | Spec-Driven | Los contratos de API se escriben antes del código y se validan automáticamente en las pruebas. |
| **QA-02, QA-08** (a preservar) | Rendimiento y picos | Respuesta web < 800 ms y absorción de picos de 10× con nodos stateless. La autenticación no debe degradarlos. |


## 2. Opciones consideradas

### Opción A: JWT de vida corta validado localmente + refresh token en Redis — SELECCIONADA

- **Emisión:** `AuthModule` emite un JWT firmado (RS256) de 15 minutos con `sub = usuario_id`.
- **Validación:** el `JwtAuthFilter` de los API Controllers valida firma, vigencia y claims con la clave pública en memoria.
- **Renovación y cierre:** el refresh token es opaco, se guarda como hash en Redis con TTL, se rota en cada renovación y se borra en el logout.
- **Aislamiento:** el `usuario_id` se obtiene solo del token validado y se agrega a toda consulta en la capa de repositorio.
- **Contratos:** OpenAPI v3 (y AsyncAPI v2 para los eventos de ingesta de la Iteración 2) se escriben antes del código y se validan en las pruebas del repositorio.

### Opción B: Sesión opaca consultada en Redis en cada solicitud — RECHAZADA

El cliente envía un ID de sesión que el backend resuelve en Redis.

- Agrega un viaje de red a Redis por solicitud y lo pone en la ruta crítica, afectando **QA-02** y la disponibilidad (**QA-05**, Iteración 3).
- Ventaja descartada: permite revocar sesiones de forma inmediata.

### Opción C: Proveedor de identidad externo para todo el ciclo de sesión — RECHAZADA

Registro y login delegados a un servicio externo (por ejemplo, Auth0 o Cognito).

- El costo por usuario con 15 millones de cuentas y la dependencia crítica de un tercero van contra **CON-03**.
- Ventaja descartada: menos código propio de autenticación.

## 3. Decisión tomada

Se selecciona la **Opción A**.

**Justificación:**

- **Rendimiento (QA-15, QA-02):** la verificación del JWT ocurre en memoria, muy por debajo de 50 ms, sin consultas a base de datos ni a Redis por solicitud. Los 50 ms aplican a la validación del token en cada solicitud; el inicio de sesión incluye un hash de contraseña deliberadamente lento y no forma parte de esa medida.
- **Nodos stateless (QA-08):** al no consultar estado por solicitud, los nodos se suman o retiran tras el balanceador sin coordinación. Redis queda reservado a refresh y logout, lo que resuelve la convivencia JWT/Redis de la Iteración 3.
- **Web y móvil (CON-02):** el mismo token y los mismos endpoints sirven a ambos clientes.
- **Aislamiento (US-03, QA-15):** el `usuario_id` sale únicamente del claim `sub`, lo que impide que un cliente pida datos de otro viajero. Es coherente con el sharding por `usuario_id` de la Iteración 3, porque el mismo identificador enruta la consulta al shard correcto.
- **Simplicidad (CON-03):** reutiliza el monolito y el Redis existentes, sin servicios nuevos.
- **Spec-Driven (CON-06):** los contratos versionados en el repositorio guían la implementación y se verifican de forma automática.

### Reglas que forman parte de la decisión

1. **Validación en memoria.** El `JwtAuthFilter` valida firma, vigencia y claims sin consultar BD ni Redis, inyecta el `usuario_id` en la solicitud y responde `401` ante un token inválido o vencido.
2. **Rutas públicas.** `/auth/register`, `/auth/login` y `/auth/refresh` quedan exentas de la validación del access token, porque el cliente aún no lo tiene o ya venció.
3. **Identidad solo desde el token.** El `usuario_id` nunca se toma de parámetros, rutas ni cuerpo de la solicitud, y toda consulta de itinerarios y reservas lo incluye.
4. **Refresh token rotado.** Cada renovación reemplaza el hash en Redis. El logout borra el refresh token, por lo que ya no puede renovar la sesión.
5. **Revocación acotada.** Un access token ya emitido no se revoca de forma inmediata y expira como máximo a los 15 minutos.
6. **Contratos primero.** `openapi.yaml` de `/auth/*` y de los endpoints de itinerarios, y AsyncAPI de los eventos de ingesta, se versionan en el repositorio y se validan en las pruebas.

## 4. Consecuencias

### Positivas (+)

- **Validación inmediata:** la verificación local mantiene la autenticación muy por debajo de los 50 ms.
- **Redis fuera de la ruta crítica:** si Redis no está disponible, las sesiones activas siguen funcionando hasta que expira el access token; solo se ven afectados el inicio de sesión y la renovación.
- **Un solo mecanismo para web y móvil,** sin duplicar lógica de autenticación.
- **Aislamiento por construcción:** el `usuario_id` proviene del token y se aplica en la capa de repositorio.

### Negativas (−) y mitigaciones

| Consecuencia | Mitigación |
| :--- | :--- |
| **Revocación tardía:** un access token robado o de una sesión cerrada sigue siendo válido hasta 15 minutos. | Vida corta del token. El logout elimina el refresh token, de modo que la sesión no puede renovarse. |
| **Gestión de la clave de firma RS256:** exige proteger la clave privada y distribuir la pública a los nodos. | La clave privada solo la usa `AuthModule`. Las claves se identifican con `kid` para rotarlas sin cortar sesiones. |
| **Dependencia de Redis para login y renovación.** | Redis se despliega con replicación (ADR-03). |
| **Robo de refresh token.** | Rotación en cada uso y TTL definido. |
| **El login no conoce el shard:** al iniciar sesión se identifica al usuario por sus credenciales, no por `usuario_id`, y los datos están particionados por esa clave (ADR-03). | Mantener un directorio global (credencial → `usuario_id`) fuera del particionado, o definir `auth_schema` sin particionar. Debe decidirse. |

## 5. Elementos afectados

| Elemento | Responsabilidad en esta decisión |
| :--- | :--- |
| `AuthModule` | Registro, inicio y cierre de sesión, renovación de tokens y hash de contraseñas (`IAuthService`, endpoints `/auth/*`). |
| `TokenService` | Emisión de JWT (RS256, 15 min) y generación y rotación de refresh tokens. |
| `JwtAuthFilter` | Validación en memoria en los API Controllers, inyección del `usuario_id` y rechazo con 401. |
| Redis (Iteración 3) | Hash de refresh tokens con TTL (RESP, 6379). |
| Repositorios de datos | Toda consulta incluye el `usuario_id` del token. Los usuarios residen en `auth_schema`. |
| Contratos de API | OpenAPI v3 y AsyncAPI v2 versionados y validados en las pruebas. |
