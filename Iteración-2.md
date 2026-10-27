## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Impulsores

- **Objetivo de la Iteración 2:** Diseñar la estructura e interacciones internas de los módulos del backend para dar soporte al procesamiento de reservas recibidas por correo, la comunicación con proveedores externos y la generación de reportes, satisfaciendo los atributos de latencia, frescura de datos y resiliencia ante fallas.
- **Drivers Seleccionados:**
  - **Requerimientos Funcionales Primarios:** US-04..06, US-11/12, US-16/17, US-30/31.
  - **Escenarios de Atributos de Calidad Primarios:** QAS-01, QAS-02, QAS-04, QAS-07, QAS-20.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar
- **Elementos Seleccionados:** Los módulos internos del Monolito: `ItineraryModule`, `WorkerIngestion`, `AdaptersProvider` y `AnalyticsModule`.

---

## Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas

### Tabla 2.4.1: Evaluación de Conceptos de Diseño Internos

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Procesamiento Asincrónico por Colas en Memoria + Pattern Adapter + Read Replica (SELECCIONADO)** | Ingesta desacoplada por hilos secundarios de cola en memoria (`WorkerIngestion`), aislamiento de APIs externas mediante adaptadores fuertemente tipados con Circuit Breaker (`AdaptersProvider`), y segregación de consultas analíticas pesadas sobre una réplica de lectura `DB_OLAP`. | ✓ **Garantía de Latencia Web (QA-02):** Respuesta web en $< 800\text{ ms}$ al no bloquear el hilo HTTP.<br/>✓ **Ingesta en Tiempo (QA-01):** Procesamiento asincrónico dentro de los $5\text{ min}$.<br/>✓ **Extensibilidad (QA-20):** Incorporación de un nuevo transporte en $10\text{ d-p}$ mediante la interfaz `ITransportAdapter`.<br/>✓ **Resiliencia (QA-07):** El cortocircuito interrumpe llamadas salientes ante caídas externas.<br/>✓ **Aislamiento Analítico (QA-04):** Degradación del motor OLTP $\le 5\%$. | Consistencia eventual temporal en la interfaz durante la ventana de ingesta ($5\text{ min}$). Requiere mantenimiento de réplicas de datos. |
| **Opción B: Procesamiento Sincrónico Directo sobre BD Única (RECHAZADO)** | Recepción HTTP que invoca directamente a la API de correo y proveedores en tiempo de petición, realizando consultas de reportes directamente sobre la base de datos OLTP. | - Implementación sencilla sin hilos secundarios ni infraestructura de replicación. | **Inviable para QA-02:** La petición HTTP se congela esperando la respuesta de terceros ($>800\text{ ms}$). Las consultas de analítica bloquean las tablas de los viajeros activos, violando **QA-04**. |
| **Opción C: Ingesta Batch Nocturna con Modificación Directa de Código (RECHAZADO)** | Procesamiento en diferido una vez al día de todos los correos e integración de nuevos proveedores modificando directamente la lógica del módulo principal. | - Cero sobrecarga de red durante el día. | **Violación estricta de QA-01** (las reservas tardan horas en aparecer) y de **QA-20** (requiere refactorización completa del núcleo). |

**Justificación de la Selección:**  
Se prioriza y selecciona la **Opción A**. El desacoplamiento asincrónico es indispensable para responder al usuario web en menos de $800\text{ ms}$ (**QA-02**) mientras los workers procesan los comprobantes en segundo plano dentro de los $5\text{ minutos}$ exigidos (**QA-01**). La utilización del patrón Adaptador aísla al sistema de cambios en las APIs externas y permite sumar nuevos transportes en menos de $10\text{ días-persona}$ (**QA-20**), mientras que el Circuit Breaker evita que fallas de terceros afecten la disponibilidad del servicio (**QA-07**). Por último, la réplica analítica previene la degradación del motor transaccional (**QA-04**).

---

## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Interfaces & Conexión |
| :--- | :--- | :--- | :--- |
| **Módulo de Itinerarios** | Módulo Core | Lógica de negocio de itinerarios, días, tramos y persistencia transaccional. | Interfaz Java/Go (`IItineraryService`) y operaciones ACID en `auth_schema` |
| **Trabajador de Ingesta** | Worker Asíncrono | Escucha de Webhooks/IMAP, extracción de datos de correo e inserción en cola. | Suscripción asíncrona a cola de tareas en memoria. |
| **Administrador de Adaptadores** | Capa de Integración  | Aislamiento y traducción de llamadas a APIs externas de transporte y hoteles. | Patrón Adapter e interfaz `ITransportAdapter` con Circuit Breaker. |
| **Módulo de Analítica** | Módulo OLAP | Procesamiento de reportes masivos para agencias sobre datos consolidados. | Consulta JDBC de solo lectura sobre la réplica `DB_OLAP`. |
| **BD Principal** | Almacenamiento Transaccional | Persistencia con esquemas lógicos independientes por módulo. | Driver PostgreSQL |
| **Réplica Analítica** | Almacenamiento Analítico | Almacén de lectura desnormalizado para consultas de reportería. | Replicación asíncrona desde `DB_OLTP`. |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones

### 1. Diagrama de Componentes y Conectores (C&C View) — Estructura Interna del Backend
https://drive.google.com/file/d/1cH4nnG5JBRm1GAiUVVBUQht1NWhMF2Wf/view?usp=drive_link

---

### 2. Diagrama de Secuencia UML (Vista Dinámica): Ingesta Asincrónica y Resiliencia con Circuit Breaker (Iteración 2)
https://drive.google.com/file/d/12zZe0b8F80rTTw142NF05It9YcckVdaZ/view?usp=drive_link

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban

| Driver | Estado | Análisis de Cobertura en Iteración 2  |
| :--- | :--- | :--- |
| **US-04..06** | Completo | Resuelto mediante `WorkerIngestion` asincrónico. |
| **US-11/12** | Completo | Resuelto vía `AdaptersProvider` e interfaz `ITransportAdapter`. |
| **US-16/17** | Completo | Resuelto mediante `ItineraryModule`. |
| **US-30/31** | Completo| Resuelto mediante `AnalyticsModule` sobre `DB_OLAP`. |
| **QAS-01** | Completo | Ingesta procesada en cola en segundo plano. |
| **QAS-02** | Completo | Lecturas locales en memoria sin bloqueos externos. |
| **QAS-04** | Completo | Consultas redirigidas a la réplica `DB_OLAP`. |
| **QAS-07** | Completo | Cortocircuito y respuesta desde caché (*stale data*). |
| **QAS-20** | Completo | Contrato `ITransportAdapter` independiente del core. |