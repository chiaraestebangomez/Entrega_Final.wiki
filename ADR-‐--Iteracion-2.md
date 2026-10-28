
# ADR-2

---
#  ADR-2.1: Ingesta Asincrónica por Colas en Memoria para Procesamiento de Reservas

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

#### **Opción A: Procesamiento Asincrónico por Colas en Memoria (SELECCIONADO)**
Ingesta desacoplada mediante hilos secundarios y colas de tareas en memoria administradas por el componente `WorkerIngestion`. La recepción HTTP responde de inmediato `200 OK` al servidor de correo y procesa la extracción y persistencia de la reserva en segundo plano.
* **Ventajas (Pros)**:
  *  **Latencia Web (`QA-02`)**: Libera el hilo HTTP inmediatamente, garantizando respuestas en $< 800\text{ ms}$.
  *  **Frescura de Datos (`QA-01`)**: Cumple holgadamente con el tiempo límite de $5\text{ min}$ para procesar el comprobante.
* **Desventajas (Contras)**:
  *  **Consistencia Eventual**: Se genera una ventana temporal corta ($\le 5\text{ min}$) entre la recepción del correo y la aparición visual del pasaje en la pantalla del usuario.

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

Se selecciona la **Opción A: Procesamiento Asincrónico por Colas en Memoria**.

El desacoplamiento asincrónico es la única estrategia que satisface simultáneamente la latencia web exigida (`QA-02`) y la frescura de datos de ingesta (`QA-01`). Al responder instantáneamente `200 OK` a los *webhooks* o notificaciones de correo, el hilo de ejecución principal queda libre para atender consultas de usuarios, asignando el trabajo pesado de parseo y persistencia a los *workers* secundarios dentro del margen de 5 minutos.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Mantiene el backend receptivo y previene la saturación del servidor web ante ráfagas entrantes de correos (`QA-02`).
* **Consecuencia Negativa (Consistencia Eventual)**: La interfaz puede no mostrar el itinerario actualizado inmediatamente durante la ventana de $5\text{ min}$.
  * *Mitigación*: Se implementa un estado intermedio en la interfaz de usuario (*"Procesando reserva recibida..."*) para informar al viajero mientras la tarea concluye en la cola.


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

#### **Opción A: Patrón Adaptador (`ITransportAdapter`) + `Circuit Breaker` (SELECCIONADO)**
Abstracción de proveedores detrás del módulo `AdaptersProvider` utilizando interfaces fuertemente tipadas (`ITransportAdapter`). Las invocaciones externas están envueltas por un mecanismo de cortacircuitos (*Circuit Breaker*) que gestiona estados (*Closed*, *Open*, *Half-Open*) y reintentos.
* **Ventajas (Pros)**:
  *  **Extensibilidad (`QA-20`)**: Mantiene un contrato estándar; incorporar un nuevo proveedor toma $\le 10\text{ d-p}$.
  *  **Resiliencia (`QA-07`)**: Corta las llamadas salientes si el proveedor cae (*Open State*), evitando reintentos infinitos y respondiendo con datos en caché (*stale data*).
* **Desventajas (Contras)**:
  *  Requiere definir y mantener interfaces estrictas y configurar umbrales de fallo en la librería de resiliencia (ej. Resilience4j).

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

Se selecciona la **Opción A: Patrón Adaptador (`ITransportAdapter`) + `Circuit Breaker`**.

El patrón Adaptador aísla completamente al dominio de Trotamundos de las variaciones y protocolos heterogéneos de terceros, permitiendo cumplir con el indicador de extensibilidad de $10\text{ d-p}$ (`QA-20`). Por su parte, la inclusión de *Circuit Breaker* satisface `QA-07` al interceptar fallas repetidas y activar respuestas automáticas de contingencia (*fallback*) con datos cacheados, impidiendo que la caída de una aerolínea o cadena hotelera afecte la operación general de la plataforma.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Tolerancia a fallas y rápido aislamiento de errores provenientes de servicios de terceros (`QA-07`).
* **Consecuencia Negativa (Complejidad de Interfaces)**: Aumento inicial en la cantidad de componentes y contratos a mantener dentro del módulo `AdaptersProvider`.
  * *Mitigación*: Uso de anotaciones y librerías estándar de resiliencia probadas en la industria (ej. Resilience4j / Polly) integradas mediante la interfaz `ITransportAdapter`.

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

Se selecciona la **Opción A: Segregación Analítica sobre Réplica de Lectura `DB_OLAP`**.

La separación física/lógica de las cargas de trabajo (CQRS) es la única estrategia que garantiza el cumplimiento estricto de `QA-04`. Al redirigir el $100\%$ de las consultas pesadas del `AnalyticsModule` hacia la réplica de lectura `DB_OLAP`, la base de datos principal `DB_OLTP` queda completamente liberada para procesar las transacciones ACID de los viajeros sin experimentar bloqueos ni degradación superior al $5\%$.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Blindaje del rendimiento del entorno transaccional ante picos de generación de reportes por parte de agencias corporativas (`QA-04`).
* **Consecuencia Negativa (Latencia de Replicación)**: Ligero desfase en tiempo real (milisegundos) entre la escritura transaccional y su disponibilidad en la réplica analítica.
  * *Mitigación*: Uso de replicación streaming asíncrona nativa de PostgreSQL con latencia $< 1\text{ segundo}$, perfectamente aceptable para reportes analíticos.