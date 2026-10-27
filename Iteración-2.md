## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Impulsores

- **Objetivo de la Iteración 2:** Diseñar la estructura e interacciones internas de los módulos del backend para dar soporte al procesamiento de reservas recibidas por correo, la comunicación con proveedores externos y la generación de reportes, satisfaciendo los atributos de latencia, frescura de datos y resiliencia ante fallas.
- **Drivers Seleccionados:**
  - **Requerimientos Funcionales Primarios:** US-04..06, US-11/12, US-16/17, US-30/31.
  - **Escenarios de Atributos de Calidad Primarios:** QA-01, QA-02, QA-04, QA-07, QA-20.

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
            EventQueue["📨 <b>Cola de Eventos en Memoria</b><br/>Internal Message Queue"]:::queue
        end

        subgraph CoreSubsystem["🧠 Subsistema Core & Integración"]
            ItineraryModule["🗺️ <b>Módulo de Itinerarios</b><br/>ItineraryModule"]:::module
            AdaptersProvider["🔌 <b>Administrador de Adaptadores</b><br/>AdaptersProvider (Circuit Breaker & Retry)"]:::module
        end

        AnalyticsModule["📊 <b>Módulo de Analítica</b><br/>AnalyticsModule"]:::module
    end

    subgraph StorageLayer["💾 Capa de Almacenamiento / Storage Layer"]
        DB_OLTP[("🗄️ <b>Base de Datos Principal - OLTP</b><br/>itinerary_schema")]:::db
        DB_OLAP[("📈 <b>Réplica de Lectura - OLAP</b><br/>analytics_schema")]:::db
    end

    Controllers -->|"Llamada Interna"| ItineraryModule
    Controllers -->|"Llamada Interna"| AnalyticsModule

    MailServer -.->|"Webhook / IMAP"| WorkerIngestion
    WorkerIngestion -->|"Encolar Eventos"| EventQueue
    EventQueue -->|"Consumo Asíncrono"| ItineraryModule

    ItineraryModule <-->|"Llamada Interna"| AdaptersProvider
    AdaptersProvider <-->|"REST / Circuit Breaker"| ExternalAPIs

    ItineraryModule -->|"Lectura / Escritura ACID"| DB_OLTP
    AnalyticsModule -.->|"Lectura Aislada"| DB_OLAP
    DB_OLTP -.->|"Replicación Asíncrona"| DB_OLAP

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
            C3["📨 <b>Cola de Eventos en Memoria</b><br/>Desacopla la ingesta del procesamiento"]:::queue
            C4[("🗄️ <b>Bases de Datos</b><br/>OLTP principal y réplica OLAP")]:::db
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
            A6["OLTP"]:::db -.->|"Replicación asíncrona"| B6[("OLAP")]:::db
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
    participant Worker as WorkerIngestion
    participant Queue as Cola de Eventos / Queue
    participant Core as ItineraryModule
    participant Adapter as AdaptersProvider
    participant CB as Circuit Breaker
    participant ExternalAPI as API Proveedor Externo
    participant DB as DB_OLTP

    rect rgba(56, 189, 248, 0.12)
        Note over MailServer, DB: Flujo 1: Ingesta Asincrónica de Correos (QAS-01, QAS-02)
        MailServer->>Worker: Webhook / Notificación Nuevo Correo
        Worker->>Worker: Parsear y extraer comprobante
        Worker->>Queue: Encolar evento 'reserva_recibida'
        Worker-->>MailServer: HTTP 200 OK (Recepción Desacoplada)
        Queue->>Core: Consumir evento en segundo plano (Worker Thread)
        Core->>DB: Persistir nueva reserva en itinerario
        DB-->>Core: Confirmación de Escritura
    end

    rect rgba(168, 85, 247, 0.12)
        Note over Core, ExternalAPI: Flujo 2: Sincronización con Proveedor y Resiliencia (QAS-07)
        Core->>Adapter: Solicitar estado actualizado
        Adapter->>CB: Ejecutar petición vía Adaptador
        alt Circuito CERRADO (Operación Normal)
            rect rgba(34, 197, 94, 0.15)
                CB->>ExternalAPI: HTTP GET /reserva-status
                ExternalAPI-->>CB: HTTP 200 OK
                CB-->>Adapter: Respuesta exitosa
                Adapter-->>Core: Retornar datos actualizados
            end
        else Circuito ABIERTO (API Externa Caída)
            rect rgba(239, 68, 68, 0.15)
                CB--xExternalAPI: Petición Bloqueada (Fast Fail)
                CB-->>Adapter: Fallback Activado
                Adapter-->>Core: Retornar Datos en Caché (Stale Data)
            end
        end
    end
```

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban

| Driver | Estado | Análisis de Cobertura en Iteración 2  |
| :--- | :--- | :--- |
| **US-04..06** | Completo | Resuelto mediante `WorkerIngestion` asincrónico. |
| **US-11/12** | Completo | Resuelto vía `AdaptersProvider` e interfaz `ITransportAdapter`. |
| **US-16/17** | Completo | Resuelto mediante `ItineraryModule`. |
| **US-30/31** | Completo| Resuelto mediante `AnalyticsModule` sobre `DB_OLAP`. |
| **QA-01** | Completo | Ingesta procesada en cola en segundo plano. |
| **QA-02** | Completo | Lecturas locales en memoria sin bloqueos externos. |
| **QA-04** | Completo | Consultas redirigidas a la réplica `DB_OLAP`. |
| **QA-07** | Completo | Cortocircuito y respuesta desde caché (*stale data*). |
| **QA-20** | Completo | Contrato `ITransportAdapter` independiente del core. |