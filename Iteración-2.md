## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Drivers

- **Objetivo de la Iteración 2:** Diseñar la estructura e interacciones internas de los módulos del backend para dar soporte al procesamiento de reservas recibidas por correo, la comunicación con proveedores externos y la generación de reportes, satisfaciendo los atributos de latencia, frescura de datos y resiliencia ante fallas.
- **Drivers Seleccionados:**
  - **Requerimientos Funcionales:** US-04..06, US-11/12, US-16/17, US-30/31.
  - **Escenarios de Atributos de Calidad:** QA-01, QA-02, QA-04, QA-07, QA-20.

> **Nota de corrección de alcance (lea antes que las tablas):** la redacción original decía "colas en memoria", `ITransportAdapter`, "datos en caché" y "réplica `DB_OLAP` con replicación < 1 s". Lo implementado es: **outbox persistente** en `itinerary.ingestion_events` (más un canal `chan string` sólo para despertar al worker, no como cola de eventos), interfaz Go **`providers.Adapter`** (equivalente al concepto `ITransportAdapter`), **fallback con la reserva persistida como `stale`** (no caché del adaptador) y **aislamiento analítico por esquema/pool de solo lectura sobre el mismo Postgres** (`OLAP_DATABASE_URL` configurable para una réplica real, hoy no desplegada). Las cifras ≤ 800 ms, ≤ 5 min, ≤ 5 % y ≤ 10 d-p son objetivos, no mediciones.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar
- **Elementos Seleccionados:** Los módulos internos del Monolito: `ItineraryModule`, `WorkerIngestion`, `AdaptersProvider` y `AnalyticsModule`.

---

### Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas por Decisión / Atributo de Calidad

---

####  Decisión 1: Ingesta Asincrónica y Latencia Web (`QA-01` y `QA-02`) — implementada como outbox persistente
* **Drivers Atendidos**: `QA-01` (Frescura e ingesta de reservas en ≤ 5 min), `QA-02` (Latencia de consulta web < 800 ms), `US-04..06`.
* **Módulo Involucrado**: `WorkerIngestion`.

##### Tabla 2.4.1a: Evaluación de Alternativas para Ingesta y Latencia Web

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Procesamiento Asincrónico con Outbox Persistente + Worker (SELECCIONADO; redacción original: "colas en memoria")** | El webhook inserta el evento en la tabla `itinerary.ingestion_events` (outbox en PostgreSQL) y responde `200 OK` sin bloquear; un worker con `FOR UPDATE SKIP LOCKED` lo procesa en segundo plano. Un `chan string` sólo despierta al worker, no es la cola. | ✓ **Latencia Web (`QA-02`)**: la respuesta HTTP no espera el procesamiento (objetivo < 800 ms, sin benchmark).<br>✓ **Ingesta en Tiempo (`QA-01`)**: el worker procesa periódicamente el outbox (objetivo ≤ 5 min).<br>✓ **Durabilidad**: los eventos sobreviven al reinicio del worker. | Consistencia eventual temporal en la interfaz; requiere Postgres disponible y no hay medición de latencia en el prototipo. |
| **Opción B: Procesamiento Sincrónico Directo (RECHAZADO)** | Recepción HTTP que invoca de forma bloqueante a la API de correo en tiempo real durante la petición del usuario. | • Implementación sencilla sin hilos secundarios ni infraestructura de colas en memoria. | **Inviable para `QA-02`**: La petición HTTP se congela esperando la respuesta del servidor externo (> 800 ms). |
| **Opción C: Ingesta Batch Nocturna (RECHAZADO)** | Procesamiento diferido en lote una vez al día de todos los correos acumulados. | • Cero sobrecarga de procesamiento en cola durante el horario pico del día. | **Violación estricta de `QA-01`**: Las reservas tardan horas en reflejarse en el itinerario del usuario. |

**Justificación de la Decisión 1:**
Se selecciona la **Opción A**, ajustada en la implementación: el desacoplamiento asincrónico se hace con un **outbox persistente en PostgreSQL**, coherente con la Iteración 1, en lugar de colas en memoria. Así se responde sin bloquear (`QA-02`, objetivo < 800 ms) y se procesan los comprobantes en segundo plano (`QA-01`, objetivo ≤ 5 min) sin perder eventos por reinicios del worker. Ninguna de esas cifras está medida en el prototipo.

---

####  Decisión 2: Resiliencia y Extensibilidad con Proveedores Externos (`QA-07` y `QA-20`)
* **Drivers Atendidos**: `QA-07` (Resiliencia ante caídas de terceros con Circuit Breaker), `QA-20` (Extensibilidad para incorporar nuevos transportes en ≤ 10 d-p), `US-11/12`.
* **Módulo Involucrado**: `AdaptersProvider`.

##### Tabla 2.4.1b: Evaluación de Alternativas para Integración y Resiliencia

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Patrón Adaptador (`providers.Adapter`, antes `ITransportAdapter`) + `Circuit Breaker` (SELECCIONADO)** | Aislamiento de APIs externas mediante adaptadores Go registrables en `AdaptersProvider`, protegidos por un breaker propio con estados *Closed/Open/Half-Open* y reintentos con backoff. | ✓ **Extensibilidad (`QA-20`)**: registro de un nuevo adaptador sin tocar el core (objetivo ≤ 10 d-p, no medido).<br>✓ **Resiliencia (`QA-07`)**: el cortacircuito hace *fast fail*; la reserva se persiste como `stale` y se reporta como no exitosa. | Requiere gestionar estados del breaker; el fallback no es una caché de respuestas y los proveedores son mocks, sin llamadas externas reales. |
| **Opción B: Integración Sincrónica Directa Punto a Punto (RECHAZADO)** | Invocación directa desde el módulo principal a las APIs externas sin capa de adaptación ni protección ante fallas. | • Menor cantidad de clases e interfaces intermedias en el código. | Las caídas de proveedores bloquean el sistema transaccional y agotan los hilos de ejecución (`QA-07`). |
| **Opción C: Modificación Directa de Lógica Core por Proveedor (RECHAZADO)** | Integrar cada nuevo proveedor modificando directamente el código fuente y la lógica interna del módulo de itinerarios. | • Evita definir interfaces genéricas o patrones de diseño adicionales. | **Violación estricta de `QA-20`**: Modificar el núcleo requiere refactorización completa e incrementa el tiempo de desarrollo (> 10 d-p). |

**Justificación de la Decisión 2:**
Se selecciona la **Opción A**. El patrón Adaptador (en Go, `providers.Adapter`) aísla al sistema de cambios en las APIs externas y permite registrar nuevos transportes sin modificar el core (`QA-20`); el *Circuit Breaker* propio con tres estados evita que fallas de terceros afecten la disponibilidad (`QA-07`). En el prototipo los adaptadores son mocks y el fallback persiste la reserva como `stale` en lugar de devolver datos de una caché.

---

####  Decisión 3 (OBJETIVO — réplica física no implementada): Aislamiento de Carga Analítica (`QA-04`)
* **Drivers Atendidos**: `QA-04` (Aislamiento analítico con degradación sobre el motor OLTP ≤ 5%), `US-30/31`.
* **Módulo e Infraestructura Involucrados**: `AnalyticsModule` y Réplica `DB_OLAP`.

##### Tabla 2.4.1c: Evaluación de Alternativas para Aislamiento Analítico

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Segregación Analítica sobre Réplica de Lectura `DB_OLAP` (SELECCIONADO como objetivo; en el prototipo es un esquema/pool de solo lectura)** | Redirección de consultas analíticas pesadas hacia una réplica de lectura dedicada (`DB_OLAP`). En el prototipo, `AnalyticsModule` usa `OLAP_DATABASE_URL` (por defecto, el mismo Postgres) con un pool `default_transaction_read_only`. | ✓ **Aislamiento Analítico (`QA-04`)**: objetivo de degradación ≤ 5 % del motor OLTP; el prototipo aísla carga lógicamente, no físicamente. | Sin réplica real ni replicación asíncrona en el entregable; la degradación ≤ 5 % no está medida. |
| **Opción B: Consultas Analíticas Directas sobre Base de Datos Única OLTP (RECHAZADO)** | Ejecución de reportes masivos y agregaciones complejas directamente sobre las tablas de la base de datos principal transaccional. | • Implementación sencilla sin necesidad de réplicas de lectura ni infraestructura de sincronización. | **Inviable para `QA-04`**: Las consultas pesadas de analítica bloquean las tablas de los viajeros activos, degradando la BD principal (> 5%). |
| **Opción C: Extracción Manual de Archivos Planos (RECHAZADO)** | Exportación periódica de datos a archivos planos para su posterior análisis en herramientas externas. | • Cero sobrecarga directa en la base de datos durante el horario de operación. | No satisface la disponibilidad de reportes en tiempo casi real requerida por el módulo corporativo de agencias. |

**Justificación de la Decisión 3:**
Se selecciona la **Opción A** como objetivo: una réplica analítica `DB_OLAP` evitaría la degradación del motor transaccional (≤ 5 %, `QA-04`). En el prototipo el aislamiento es un **esquema `analytics` con pool de solo lectura sobre la misma BD**; para acercarse al diseño hay que configurar `OLAP_DATABASE_URL` con una réplica real. La cifra de degradación no está medida.

---

## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Interfaces & Conexión |
| :--- | :--- | :--- | :--- |
| **Módulo de Itinerarios** | Módulo Core | Lógica de negocio de itinerarios, días, tramos y persistencia transaccional. | Paquete Go `itinerary` y operaciones ACID en el esquema `itinerary` (antes `auth_schema`). |
| **Trabajador de Ingesta** | Worker Asíncrono | El controlador/servicio recibe webhooks y escanea el buzón simulado; el worker consume y parsea los eventos del outbox. | Outbox persistente `itinerary.ingestion_events` + `chan string` para despertar al worker. Sin cliente IMAP real. |
| **Administrador de Adaptadores** | Capa de Integración  | Aislamiento y traducción de llamadas a APIs externas de transporte y hoteles (mocks en el prototipo). | Patrón Adapter con interfaz Go `providers.Adapter` (antes `ITransportAdapter`) + Circuit Breaker. |
| **Módulo de Analítica** | Módulo OLAP (aislamiento lógico) | Procesamiento de reportes para agencias sobre datos consolidados anonimizados. | Consultas SQL con pgx sobre el esquema `analytics` / `OLAP_DATABASE_URL` (pool de solo lectura). |
| **BD Principal** | Almacenamiento Transaccional | Persistencia con esquemas lógicos independientes por módulo. | Driver PostgreSQL (pgx). |
| **Réplica Analítica** (objetivo; ausente en el prototipo) | Almacenamiento Analítico | Almacén de lectura desnormalizado para consultas de reportería. | Replicación asíncrona desde `DB_OLTP` (configurable con `OLAP_DATABASE_URL`, no desplegada). |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones

### 1. Diagrama de Componentes y Conectores (C&C View) — Estructura Interna del Backend

```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {
  'fontFamily': 'Segoe UI, Roboto, sans-serif',
  'fontSize': '15px',
  'lineColor': '#8b949e',
  'edgeLabelBackground': '#0d1117',
  'clusterBkg': '#161b22',
  'clusterBorder': '#30363d'
}}}%%
graph TD
    classDef module fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef queue fill:#3d2a0a,stroke:#ffb74d,stroke-width:2px,color:#fff3e0,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef external fill:#1f2a30,stroke:#90a4ae,stroke-width:2px,color:#eceff1,rx:10,ry:10;

    subgraph ExternalSystems["🔌 Sistemas y APIs Externas / External Systems & APIs"]
        MailServer["📧 <b>Servidores de Correo</b><br/>Mail Servers (Gmail, Outlook via IMAP/Webhook)"]:::external
        ExternalAPIs["✈️ <b>APIs de Proveedores</b><br/>Provider APIs (Aerolíneas, Hoteles, Transporte)"]:::external
    end

    subgraph Monolito["🏛️ Monolito Modular Trotamundos / Trotamundos Modular Monolith (Iteración 2)"]
        Controllers["🚪 <b>Controladores REST</b><br/>API Controllers"]:::module

        subgraph IngestionSubsystem["📥 Subsistema de Ingesta Asincrónica"]
            WorkerIngestion["⚙️ <b>Trabajador de Ingesta</b><br/>WorkerIngestion"]:::module
            EventQueue["📨 <b>Outbox PostgreSQL (persistente)</b><br/>itinerary.ingestion_events"]:::queue
        end

        subgraph CoreSubsystem["🧠 Subsistema Core & Integración"]
            ItineraryModule["🗺️ <b>Módulo de Itinerarios</b><br/>ItineraryModule"]:::module
            AdaptersProvider["🔌 <b>Administrador de Adaptadores</b><br/>AdaptersProvider (Circuit Breaker & Retry)"]:::module
        end

        AnalyticsModule["📊 <b>Módulo de Analítica</b><br/>AnalyticsModule"]:::module
    end

    subgraph StorageLayer["💾 Capa de Almacenamiento / Storage Layer"]
        DB_OLTP[("🗄️ <b>Base de Datos Principal - OLTP</b><br/>esquema itinerary")]:::db
        DB_OLAP[("📈 <b>Esquema analítico (réplica: objetivo)</b><br/>analytics, pool de solo lectura")]:::db
    end

    Controllers -->|"Llamada Interna"| ItineraryModule
    Controllers -->|"Llamada Interna"| AnalyticsModule

    MailServer -.->|"Webhook / escaneo del buzón simulado"| Controllers
    Controllers -->|"Insertar evento (transacción)"| EventQueue
    EventQueue -->|"Consumo con FOR UPDATE SKIP LOCKED"| ItineraryModule

    ItineraryModule <-->|"Llamada Interna"| AdaptersProvider
    AdaptersProvider <-->|"Mock en memoria + Circuit Breaker (REST externo: objetivo)"| ExternalAPIs

    ItineraryModule -->|"Lectura / Escritura ACID"| DB_OLTP
    AnalyticsModule -.->|"Lectura Aislada"| DB_OLAP
    DB_OLTP -.->|"Replicación asíncrona (objetivo; no desplegada)"| DB_OLAP

    style ExternalSystems fill:#141b1f,stroke:#78909c,stroke-width:1.5px,stroke-dasharray:6 4,color:#b0bec5
    style Monolito fill:#0d1117,stroke:#ffb74d,stroke-width:1.5px,stroke-dasharray:6 4,color:#ffcc80
    style IngestionSubsystem fill:#1f1608,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:3 3,color:#ffcc80
    style CoreSubsystem fill:#0f1f14,stroke:#66bb6a,stroke-width:1px,stroke-dasharray:3 3,color:#a5d6a7
    style StorageLayer fill:#1a1022,stroke:#ba68c8,stroke-width:1.5px,stroke-dasharray:6 4,color:#ce93d8

    linkStyle 0,1 stroke:#66bb6a,stroke-width:2px
    linkStyle 2 stroke:#ffb74d,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 3,4 stroke:#ffb74d,stroke-width:2px
    linkStyle 5 stroke:#66bb6a,stroke-width:2px
    linkStyle 6 stroke:#90a4ae,stroke-width:2px
    linkStyle 7 stroke:#ba68c8,stroke-width:2px
    linkStyle 8,9 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
```
```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {
  'fontFamily': 'Segoe UI, Roboto, sans-serif',
  'fontSize': '15px',
  'lineColor': '#8b949e',
  'edgeLabelBackground': '#0d1117',
  'clusterBkg': '#161b22',
  'clusterBorder': '#30363d'
}}}%%
graph TB
    classDef container fill:#0d1117,stroke:#ffb74d,stroke-width:2px,color:#ffcc80,rx:10,ry:10;
    classDef module fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef queue fill:#3d2a0a,stroke:#ffb74d,stroke-width:2px,color:#fff3e0,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef external fill:#1f2a30,stroke:#90a4ae,stroke-width:2px,color:#eceff1,rx:10,ry:10;
    classDef desc fill:#0d1117,stroke:#30363d,stroke-width:1px,color:#c9d1d9,rx:6,ry:6;

    subgraph Leyenda["📋 Leyenda Explícita del Diagrama C&C (Iteración 2)"]
        direction TB

        subgraph Componentes["🧱 Componentes"]
            direction TB
            C1["🏛️ <b>Monolito Modular</b><br/>Frontera del artefacto ejecutable único"]:::container
            C2["🧩 <b>Módulos Internos</b><br/>Controladores, Itinerarios, Analítica,<br/>Ingesta y Adaptadores"]:::module
            C3["📨 <b>Outbox PostgreSQL</b><br/>Desacopla la ingesta del procesamiento de forma persistente"]:::queue
            C4[("🗄️ <b>Bases de Datos</b><br/>OLTP principal y esquema analítico (réplica OLAP: objetivo)")]:::db
            C5["🔌 <b>Sistemas y APIs Externas</b><br/>Servidores de correo y proveedores de terceros"]:::external
            C6["📦 <b>Subsistemas y Capas</b><br/>Agrupaciones punteadas: Ingesta, Core y Almacenamiento"]:::desc
            C1 ~~~ C2 ~~~ C3 ~~~ C4 ~~~ C5 ~~~ C6
        end

        subgraph Lineas["🔗 Conexiones (Líneas)"]
            direction TB
            A1["Módulo"]:::module -->|"Llamada interna"| B1["Módulo"]:::module
            A2["Origen externo"]:::external -.->|"Webhook / IMAP (asíncrono)"| B2["Ingesta"]:::module
            A3["Ingesta"]:::module -->|"Encolar / Consumo asíncrono"| B3["Cola"]:::queue
            A4["Adaptador"]:::module <-->|"REST / Circuit Breaker"| B4["API externa"]:::external
            A5["Módulo"]:::module -->|"Lectura / Escritura ACID"| B5[("OLTP")]:::db
            A6["OLTP"]:::db -.->|"Replicación asíncrona (objetivo)"| B6[("OLAP")]:::db
            A7["Analítica"]:::module -.->|"Lectura aislada"| B7[("OLAP")]:::db
        end
    end

    style Leyenda fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,color:#58a6ff
    style Componentes fill:#161b22,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:6 4,color:#ffcc80
    style Lineas fill:#161b22,stroke:#4fc3f7,stroke-width:1px,stroke-dasharray:6 4,color:#81d4fa

    linkStyle 5 stroke:#66bb6a,stroke-width:2px
    linkStyle 6 stroke:#ffb74d,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 7 stroke:#ffb74d,stroke-width:2px
    linkStyle 8 stroke:#90a4ae,stroke-width:2px
    linkStyle 9 stroke:#ba68c8,stroke-width:2px
    linkStyle 10 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 11 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
```

---

### 2. Diagrama de Secuencia UML (Vista Dinámica): Ingesta Asincrónica y Resiliencia con Circuit Breaker (Iteración 2)

```mermaid
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#0f172a',
    'actorBkg': '#1e293b',
    'actorBorder': '#38bdf8',
    'actorTextColor': '#e2e8f0',
    'actorLineColor': '#475569',
    'signalColor': '#94a3b8',
    'signalTextColor': '#e2e8f0',
    'noteBkgColor': '#422006',
    'noteBorderColor': '#f59e0b',
    'noteTextColor': '#fde68a',
    'labelBoxBkgColor': '#312e81',
    'labelBoxBorderColor': '#818cf8',
    'labelTextColor': '#e0e7ff',
    'loopTextColor': '#e0e7ff',
    'sequenceNumberColor': '#0f172a',
    'activationBkgColor': '#334155',
    'activationBorderColor': '#38bdf8'
  }
}}%%
sequenceDiagram
    autonumber
    actor MailServer as Servidor de Correo / Mail Server
    participant Worker as Controlador de ingesta (webhook)
    participant Queue as Outbox PostgreSQL (persistente)
    participant Core as ItineraryModule
    participant Adapter as AdaptersProvider
    participant CB as Circuit Breaker
    participant ExternalAPI as API Proveedor Externo
    participant DB as DB_OLTP

    rect rgba(56, 189, 248, 0.12)
        Note over MailServer, DB: Flujo 1: Ingesta Asincrónica de Correos (QA-01, QA-02)
        MailServer->>Worker: Webhook / Notificación Nuevo Correo
        Worker->>Worker: Extraer campos canónicos del correo (sin guardar el cuerpo)
        Worker->>Queue: Insertar evento de canal webhook en outbox
        Worker-->>MailServer: HTTP 200 OK (Recepción Desacoplada)
        Queue->>Core: Consumir evento en segundo plano (FOR UPDATE SKIP LOCKED)
        Core->>DB: Persistir nueva reserva en itinerario
        DB-->>Core: Confirmación de Escritura
    end

    rect rgba(168, 85, 247, 0.12)
        Note over Core, ExternalAPI: Flujo 2: Sincronización con Proveedor y Resiliencia (QA-07)
        Core->>Adapter: Solicitar estado actualizado
        Adapter->>CB: Ejecutar petición vía Adaptador
        alt Circuito CERRADO (Operación Normal)
            rect rgba(34, 197, 94, 0.15)
                CB->>ExternalAPI: GetReservation(locator) (mock en memoria; HTTP externo = objetivo)
                ExternalAPI-->>CB: HTTP 200 OK
                CB-->>Adapter: Respuesta exitosa
                Adapter-->>Core: Retornar datos actualizados
            end
        else Circuito ABIERTO (API Externa Caída)
            rect rgba(239, 68, 68, 0.15)
                CB--xExternalAPI: Petición Bloqueada (Fast Fail)
                CB-->>Adapter: Fallback Activado
                Adapter-->>Core: Reserva persistida como stale (sin caché del adaptador; operación no reportada como exitosa)
            end
        end
    end
```

---

##  ADR-2:

* ADR-2.1: Ingesta Asincrónica con Outbox Persistente para Procesamiento de Reservas (antes "colas en memoria")
* ADR-2.2: Integración Resiliente con Proveedores Externos mediante Adaptadores y Circuit Breaker
* ADR-2.3: Segregación de Carga Analítica sobre Réplica de Lectura Dedicada `DB_OLAP`

https://github.com/chiaraestebangomez/Entrega_Final/wiki/ADR-%E2%80%90--Iteracion-2

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban

| Driver | Estado del diseño | Estado en el prototipo | Análisis de Cobertura en Iteración 2 |
| :--- | :--- | :--- | :--- |
| **US-04..06** | Completo | Implementado | `WorkerIngestion` asincrónico con outbox persistente. |
| **US-11/12** | Completo | Parcial | `AdaptersProvider` con interfaz Go `providers.Adapter`; adaptadores mock, sin llamadas externas reales. |
| **US-16/17** | Completo | Implementado | `ItineraryModule` con operaciones ACID en el esquema `itinerary`. |
| **US-30/31** | Completo | Parcial | `AnalyticsModule` consulta el esquema `analytics` con pool de solo lectura, no una réplica `DB_OLAP` dedicada. |
| **QA-01** | Completo | Implementado (≤ 5 min sin medir) | Ingesta desacoplada mediante outbox PostgreSQL y worker. |
| **QA-02** | Completo | Objetivo (≤ 800 ms sin medir) | La respuesta HTTP no bloquea; las lecturas son SQL sobre Postgres, no "lecturas locales en memoria". |
| **QA-04** | Completo | Parcial | Aislamiento lógico por esquema/pool; sin réplica física ni medición de degradación ≤ 5 %. |
| **QA-07** | Completo | Parcial | Breaker con tres estados y fallback de reserva `stale` persistida; no hay caché de respuestas ni proveedores reales. |
| **QA-20** | Completo | Parcial | Contrato `providers.Adapter` desacoplado del core; el esfuerzo ≤ 10 d-p no está medido. |