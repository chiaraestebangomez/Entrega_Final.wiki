
# ADR-2

> **Nota de corrección de alcance:** estos ADR conservan la redacción original por trazabilidad, pero el prototipo implementó: (2.1) **outbox persistente** en `itinerary.ingestion_events` en lugar de colas en memoria; (2.2) interfaz Go **`providers.Adapter`** con breaker propio y fallback de reserva `stale` persistida, no caché ni Resilience4j; (2.3) **esquema `analytics` con pool de solo lectura sobre el mismo Postgres**, no una réplica física con replicación < 1 s. `OLAP_DATABASE_URL` permite apuntar a una réplica real si se despliega. Las cifras de latencia/degradación/esfuerzo son objetivos sin medición en el entregable.

---
#  ADR-2.1: Ingesta Asincrónica con Outbox Persistente para Procesamiento de Reservas (antes "colas en memoria")

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 2 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
El sistema debe procesar e importar automáticamente reservas a partir de correos electrónicos de confirmación enviados por los viajeros (`US-04..06`). 

Esta funcionalidad debe cumplir con dos restricciones temporales críticas y potencialmente contrapuestas:
1. **Frescura e Ingesta (`QA-01`)**: La reserva extraída debe verse reflejada en el itinerario del usuario en $\le 5\text{ minutos}$.
2. **Latencia de Consulta Web (`QA-02`)**: El tiempo de respuesta al consultar el panel de itinerarios desde la interfaz web no debe superar los $800\text{ ms}$, evitando bloqueos durante la recepción de comprobantes.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Garantía de Latencia Web (`QA-02`)**: Respuesta web en $< 800\text{ ms}$ sin bloquear el hilo HTTP principal.
* **Procesamiento en Tiempo (`QA-01`)**: Procesamiento asincrónico completo dentro de la ventana de $5\text{ min}$.
* **Desacoplamiento de Ingesta (`US-04..06`)**: Recepción fluida de notificaciones de correo sin acoplamiento sincrónico al servidor emisor.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Procesamiento Asincrónico con Outbox Persistente (SELECCIONADO; redacción original: "colas en memoria")**
Ingesta desacoplada mediante la tabla `itinerary.ingestion_events` en PostgreSQL y un `WorkerIngestion` que consume con `FOR UPDATE SKIP LOCKED`. La recepción HTTP responde `200 OK` y el worker persiste la reserva en segundo plano; el `chan string` interno sólo despierta al worker, no es la cola.
* **Ventajas (Pros)**:
  *  **Latencia Web (`QA-02`)**: Libera el hilo HTTP inmediatamente (objetivo $< 800\text{ ms}$, sin medición).
  *  **Frescura de Datos (`QA-01`)**: El worker procesa el outbox dentro del objetivo de $5\text{ min}$.
  *  **Durabilidad**: Los eventos sobreviven al reinicio del worker, coherente con la Iteración 1.
* **Desventajas (Contras)**:
  *  **Consistencia Eventual**: Ventana temporal entre la recepción y la aparición del pasaje; depende de que Postgres esté disponible.

#### **Opción B: Procesamiento Sincrónico Directo (RECHAZADO)**
Recepción HTTP que invoca de forma bloqueante el parseo del correo y las llamadas a proveedores en tiempo real durante la solicitud del usuario.
* **Ventajas (Pros)**:
  * • Implementación sencilla sin hilos secundarios ni infraestructura de colas en memoria.
* **Desventajas (Contras)**:
  *  **Inviable para `QA-02`**: La petición HTTP del navegador se congela esperando la respuesta del servidor externo, superando ampliamente los $800\text{ ms}$.

#### **Opción C: Ingesta Batch Nocturna (RECHAZADO)**
Acumulación de correos para su procesamiento diferido en lote una vez al día mediante un trabajo programado (*Cron Job*).
* **Ventajas (Pros)**:
  * • Cero sobrecarga de procesamiento en cola durante las horas pico de uso del sistema.
* **Desventajas (Contras)**:
  *  **Violación Estricta de `QA-01`**: Las reservas tardan horas en aparecer en el itinerario del viajero.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A**, implementada con **outbox persistente** en lugar de colas en memoria.

El desacoplamiento asincrónico satisface simultáneamente la latencia web (`QA-02`) y la frescura de ingesta (`QA-01`): el webhook responde `200 OK` sin bloquear y el worker procesa los eventos en segundo plano dentro del objetivo de 5 minutos, sin perderlos si reinicia. Las cifras no están medida en el prototipo.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Mantiene el backend receptivo y previene la saturación del servidor web ante ráfagas entrantes de correos (`QA-02`).
* **Consecuencia Negativa (Consistencia Eventual)**: La interfaz puede no mostrar el itinerario actualizado inmediatamente durante la ventana de $5\text{ min}$.
  * *Mitigación (diseño)*: Estado intermedio en la interfaz para informar al viajero mientras concluye la tarea. **En el prototipo la SPA usa la etiqueta genérica "Procesando", no el mensaje exacto propuesto.**


---

#  ADR-2.2: Integración Resiliente con Proveedores Externos mediante Adaptadores y Circuit Breaker

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 2 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
El sistema debe comunicarse con heterogéneas APIs externas de terceros (aerolíneas, hoteles, sistemas de transporte) para la sincronización de reservas (`US-11/12`). 

Esta capa de integración enfrenta dos desafíos de diseño principales:
1. **Extensibilidad (`QA-20`)**: Incorporar un nuevo proveedor o medio de transporte debe requerir $\le 10\text{ días-persona}$ de desarrollo.
2. **Resiliencia ante Fallas Externas (`QA-07`)**: Las caídas, errores HTTP o latencias elevadas en las APIs externas no deben propagarse ni degradar la disponibilidad del núcleo del sistema.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Extensibilidad de Integraciones (`QA-20`)**: Contrato desacoplado que permita sumar proveedores en $\le 10\text{ d-p}$.
* **Resiliencia a Terceros (`QA-07`)**: Interrupción automática de llamadas salientes ante caídas externas mediante *Circuit Breaker*.
* **Encapsulamiento de Dominio (`US-11/12`)**: Aislar la lógica interna de itinerarios de los formatos JSON/XML de cada proveedor.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Patrón Adaptador (`providers.Adapter`, antes `ITransportAdapter`) + `Circuit Breaker` (SELECCIONADO)**
Abstracción de proveedores detrás del módulo `AdaptersProvider` mediante la interfaz Go `providers.Adapter`, con registro dinámico. Las invocaciones están envueltas por un breaker propio con estados *Closed/Open/Half-Open* y reintentos con backoff.
* **Ventajas (Pros)**:
  *  **Extensibilidad (`QA-20`)**: Contrato desacoplado que permite registrar adaptadores sin tocar el core (objetivo ≤ 10 d-p, no medido).
  *  **Resiliencia (`QA-07`)**: *Fast fail* ante caídas; la reserva se persiste como `stale` y la operación no se reporta como exitosa.
* **Desventajas (Contras)**:
  *  Requiere mantener interfaces y umbrales del breaker; los adaptadores del prototipo son mocks y no hay caché de respuestas ni librería externa de resiliencia.

#### **Opción B: Integración Sincrónica Directa Punto a Punto (RECHAZADO)**
Invocación directa de HTTP REST/SOAP desde el módulo de itinerarios hacia las APIs de proveedores sin capa de adaptación ni cortacircuitos.
* **Ventajas (Pros)**:
  * • Menor cantidad de clases e interfaces intermedias en la estructura del código.
* **Desventajas (Contras)**:
  *  **Inviable para `QA-07`**: Caídas en un proveedor agotan el *pool* de hilos del servidor esperando respuestas, provocando caídas en cascada en todo el sistema.

#### **Opción C: Modificación Directa de Lógica Core por Proveedor (RECHAZADO)**
Integrar cada nuevo proveedor modificando directamente el código fuente y las estructuras de datos del núcleo de itinerarios.
* **Ventajas (Pros)**:
  * • Evita diseñar abstracciones o patrones de diseño genéricos.
* **Desventajas (Contras)**:
  *  **Violación Estricta de `QA-20`**: Modificar el núcleo genera alto riesgo de regresión e incrementa el tiempo de desarrollo ($> 10\text{ d-p}$).

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Patrón Adaptador + `Circuit Breaker`**, materializada con `providers.Adapter`.

El patrón Adaptador aísla el dominio de los protocolos de terceros (`QA-20`) y el breaker propio intercepta fallas repetidas (`QA-07`). En el prototipo no hay APIs externas reales ni caché de respuestas: el *fallback* persiste la reserva como `stale`. El indicador de $10\text{ d-p}$ no está medido.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Tolerancia a fallas y rápido aislamiento de errores provenientes de servicios de terceros (`QA-07`).
* **Consecuencia Negativa (Complejidad de Interfaces)**: Aumento inicial en la cantidad de componentes y contratos a mantener dentro del módulo `AdaptersProvider`.
  * *Mitigación*: Contrato Go `providers.Adapter` e implementación propia de breaker en `internal/platform/breaker` (en la redacción original se citaban librerías como Resilience4j/Polly).

---

#  ADR-2.3: Segregación de Carga Analítica sobre Réplica de Lectura Dedicada `DB_OLAP`

* **Estatus**: **Aceptado (Accepted)**

* **Origen de Decisión**: Iteración 2 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
El sistema incluye un módulo de reportes y métricas consolidado para agencias de viajes (`US-30/31`), el cual ejecuta consultas analíticas pesadas, agregaciones y promedios sobre grandes volúmenes de datos.

Se debe garantizar el **Aislamiento Analítico (`QA-04`)**: La ejecución de reportes analíticos masivos por parte de agencias corporativas debe generar una degradación en el rendimiento del motor transaccional principal de viajes (`DB_OLTP`) de como máximo un $\le 5\%$.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Aislamiento de Carga de Trabajo (`QA-04`)**: Degradación del motor OLTP $\le 5\%$ durante consultas pesadas.
* **Autonomía Analítica (`US-30/31`)**: Capacidad de ejecutar agregaciones complejas sin bloquear operaciones de escritura de itinerarios de viajeros.
* **Consistencia de Datos**: Replicación continua de información desde la base transaccional hacia el entorno analítico.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Segregación Analítica sobre Réplica de Lectura `DB_OLAP` (SELECCIONADO)**
Implementación del patrón CQRS a nivel de base de datos. El módulo `AnalyticsModule` realiza sus consultas exclusivas de solo lectura sobre una réplica de base de datos dedicada y desnormalizada (`DB_OLAP`), alimentada mediante replicación asíncrona desde `DB_OLTP`.
* **Ventajas (Pros)**:
  *  **Aislamiento Analítico (`QA-04`)**: La carga de trabajo de lectura pesada se traslada a la réplica, manteniendo la degradación sobre `DB_OLTP` en $\le 5\%$.
  *  **Optimización de Consultas**: Permite indexar y desnormalizar la réplica para consultas analíticas sin penalizar las escrituras OLTP.
* **Desventajas (Contras)**:
  *  Requiere infraestructura adicional y mantenimiento del proceso de replicación asíncrona entre bases de datos.

#### **Opción B: Consultas Analíticas Directas sobre Base de Datos Única OLTP (RECHAZADO)**
Ejecución de reportes masivos y agregaciones directamente sobre las tablas transaccionales de la base de datos principal.
* **Ventajas (Pros)**:
  * • Estructura simple sin necesidad de bases de datos adicionales ni sincronización.
* **Desventajas (Contras)**:
  *  **Inviable para `QA-04`**: Las agregaciones masivas bloquean tablas relacionales, degradando significativamente a los viajeros activos ($> 5\%$).

#### **Opción C: Extracción Manual de Archivos Planos (RECHAZADO)**
Generación de reportes exportando periódicamente datos a archivos CSV/Excel para su procesamiento externo.
* **Ventajas (Pros)**:
  * • Cero sobrecarga directa en la base de datos durante el horario operativo del sistema.
* **Desventajas (Contras)**:
  *  No brinda la disponibilidad de métricas en tiempo casi real requerida por el portal de agencias corporativas.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Segregación Analítica sobre Réplica de Lectura `DB_OLAP`** como **objetivo de producción**.

La separación de cargas (CQRS) es la estrategia elegida para aspirar a `QA-04`. En el prototipo la separación es **lógica**: el módulo analítico usa el esquema `analytics` y un pool `default_transaction_read_only`, pero `OLAP_DATABASE_URL` apunta al mismo Postgres por defecto, no hay réplica física ni replicación, y la degradación ≤ 5 % no está medida. Para acercarse al diseño basta configurar `OLAP_DATABASE_URL` con una réplica real.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Blindaje del rendimiento del entorno transaccional ante picos de generación de reportes por parte de agencias corporativas (`QA-04`).
* **Consecuencia Negativa (Latencia de Replicación)**: Ligero desfase en tiempo real (milisegundos) entre la escritura transaccional y su disponibilidad en la réplica analítica.
  * *Mitigación (objetivo)*: Replicación streaming asíncrona nativa de PostgreSQL con latencia $< 1\text{ segundo}$ (no desplegada en el prototipo). La analítica del entregable escribe y lee en la misma instancia, por lo que no hay desfase de replicación que medir.