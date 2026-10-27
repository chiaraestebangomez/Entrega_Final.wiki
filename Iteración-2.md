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
%%{init: {
  'theme': 'base',
  'themeVariables': {
    'background': '#0b1220',
    'primaryColor': '#1e293b',
    'primaryTextColor': '#e2e8f0',
    'primaryBorderColor': '#475569',
    'lineColor': '#94a3b8',
    'textColor': '#e2e8f0',
    'clusterBkg': '#111827',
    'clusterBorder': '#334155',
    'titleColor': '#f1f5f9',
    'edgeLabelBackground': '#0b1220',
    'fontFamily': 'Inter, Segoe UI, sans-serif'
  },
  'flowchart': { 'curve': 'basis', 'htmlLabels': true }
}}%%
graph TD
    classDef module fill:#052e16,stroke:#4ade80,stroke-width:2px,color:#dcfce7;
    classDef queue fill:#431407,stroke:#fb923c,stroke-width:2px,color:#ffedd5;
    classDef db fill:#2e1065,stroke:#c084fc,stroke-width:2px,color:#f3e8ff;
    classDef external fill:#082f49,stroke:#38bdf8,stroke-width:2px,color:#e0f2fe;
    classDef legend fill:#422006,stroke:#facc15,stroke-width:2px,color:#fef9c3;

    subgraph ExternalSystems["Sistemas y APIs Externas / External Systems #amp; APIs"]
        MailServer["Servidores de Correo / Mail Servers<br/>(Gmail, Outlook via IMAP/Webhook)"]:::external
        ExternalAPIs["APIs de Proveedores / Provider APIs<br/>(Aerolíneas, Hoteles, Transporte)"]:::external
    end

    subgraph Monolito["Monolito Modular Trotamundos / Trotamundos Modular Monolith (Iteración 2)"]
        Controllers["Controladores REST / API Controllers"]:::module

        subgraph IngestionSubsystem["Subsistema de Ingesta Asincrónica"]
            WorkerIngestion["Trabajador de Ingesta / WorkerIngestion"]:::module
            EventQueue["Cola de Eventos en Memoria / Internal Message Queue"]:::queue
        end

        subgraph CoreSubsystem["Subsistema Core #amp; Integración"]
            ItineraryModule["Módulo de Itinerarios / ItineraryModule"]:::module
            AdaptersProvider["Administrador de Adaptadores / AdaptersProvider<br/>(Circuit Breaker #amp; Retry)"]:::module
        end

        AnalyticsModule["Módulo de Analítica / AnalyticsModule"]:::module
    end

    subgraph StorageLayer["Capa de Almacenamiento / Storage Layer"]
        DB_OLTP[("Base de Datos Principal - OLTP<br/>itinerary_schema")]:::db
        DB_OLAP[("Réplica de Lectura - OLAP<br/>analytics_schema")]:::db
    end

    subgraph Leyenda["📋 Leyenda Explícita del Diagrama de Componentes y Conectores (C#amp;C - Iteración 2)"]

        subgraph Simbologia["🎨 Simbología"]
            S1["<b>Colores</b><br/>🟦 Sistema externo<br/>🟩 Módulo / componente interno<br/>🟧 Cola de mensajes<br/>🟪 Base de datos"]:::legend
            S2["<b>Formas</b><br/>▭ Rectángulo: componente de software<br/>⛁ Cilindro: almacenamiento persistente<br/>⬚ Contenedor punteado: subsistema o frontera del sistema"]:::legend
            S3["<b>Conectores</b><br/>⟶ Línea continua: invocación interna directa<br/>⇢ Línea punteada: comunicación asíncrona, externa o de replicación<br/>⟷ Flecha doble: comunicación bidireccional (petición / respuesta)<br/>Etiqueta sobre la flecha: protocolo o tipo de interacción"]:::legend
            S1 ~~~ S2 ~~~ S3
        end

        subgraph Descripcion["🧩 Descripción de componentes y subsistemas"]
            L0["<b>Controladores REST</b> (Controllers)<br/>Punto de entrada de las peticiones del usuario web.<br/>Delegan en ItineraryModule y AnalyticsModule mediante llamadas internas."]:::legend
            L1["<b>Subsistema de Ingesta</b> (WorkerIngestion + EventQueue)<br/>Procesa notificaciones de correos en segundo plano de forma desacoplada<br/>para no afectar la latencia del usuario web (QAS-01, QAS-02)."]:::legend
            L2["<b>Subsistema Core</b> (ItineraryModule + AdaptersProvider)<br/>Aísla la lógica del negocio de los protocolos heterogéneos de proveedores<br/>mediante adaptadores (QAS-20) y protege las invocaciones<br/>con Circuit Breaker (QAS-07)."]:::legend
            L3["<b>Réplica Analítica</b> (AnalyticsModule + DB_OLAP)<br/>Redirige las consultas analíticas masivas de agencias hacia una réplica<br/>de lectura para no degradar el motor OLTP (QAS-04)."]:::legend
            L4["<b>Sistemas externos</b> (Mail Servers + Provider APIs)<br/>Fuentes de notificaciones de reservas (Webhook / IMAP) y proveedores<br/>de servicios de viaje consumidos vía REST."]:::legend
            L0 ~~~ L1 ~~~ L2 ~~~ L3 ~~~ L4
        end

        Simbologia ~~~ Descripcion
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

    DB_OLAP ~~~ Leyenda

    style ExternalSystems fill:#06202e,stroke:#38bdf8,stroke-width:2px,stroke-dasharray:6 4,color:#bae6fd
    style Monolito fill:#0a1f14,stroke:#4ade80,stroke-width:2px,color:#bbf7d0
    style IngestionSubsystem fill:#1c1208,stroke:#fb923c,stroke-width:1.5px,stroke-dasharray:4 3,color:#fed7aa
    style CoreSubsystem fill:#0d1f2d,stroke:#2dd4bf,stroke-width:1.5px,stroke-dasharray:4 3,color:#99f6e4
    style StorageLayer fill:#1a0f2e,stroke:#c084fc,stroke-width:2px,color:#e9d5ff
    style Leyenda fill:#1a1405,stroke:#facc15,stroke-width:2px,color:#fde68a
    style Simbologia fill:#201a07,stroke:#eab308,stroke-width:1.5px,stroke-dasharray:4 3,color:#fde68a
    style Descripcion fill:#201a07,stroke:#eab308,stroke-width:1.5px,stroke-dasharray:4 3,color:#fde68a

    linkStyle default stroke:#94a3b8,stroke-width:2px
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