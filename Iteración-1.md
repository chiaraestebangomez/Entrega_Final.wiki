## Paso 1: Revisar Insumos de Entrada

- **Propósito del Diseño:** Diseño inicial de la arquitectura de referencia para un sistema desde cero (Greenfield), correspondiente a la plataforma Trotamundos, enfocado en seleccionar la estructura de nivel superior del sistema y acotar el alcance inicial para asegurar la viabilidad del prototipo.
- **Design Backlog:**
  - **User Stories:**
    - **US-01..03:** Registro, inicio de sesión y aislamiento seguro de cuentas de viajeros.
    - **US-04..06:** Ingesta e importación de reservas desde correos electrónicos.
    - **US-11/12:** Sincronización e integración con APIs externas de proveedores (aerolíneas, hoteles, transporte).
    - **US-16/17:** Gestión de reservas del viajero.
    - **US-30/31:** Módulo de reportes y analítica de reservas para equipos de datos.
  - **Escenarios de Atributos de Calidad Primarios:**
    - **QA-01 (Performance):** Frescura de reservas reflejadas en itinerario.
    - **QA-02 (Performance):** Consulta de panel de itinerario en navegador web.
    - **QA-03 (Performance):** Carga inicial móvil.
    - **QA-04 (Performance):** Consultas analíticas masivas con degradación del motor transaccional.
    - **QA-05 (Disponibilidad):** SLA de servicio continuo.
    - **QA-06 (Disponibilidad):** Conmutación por falla (Failover).
    - **QA-07 (Disponibilidad):** Tolerancia a caídas de APIs externas sin interrupción del núcleo.
    - **QA-08 (Escalabilidad):** Escalado horizontal de las instancias del backend.
    - **QA-15 (Seguridad):** Aislamiento de los datos del usuario
    - **QA-20 (Modificabilidad):** Incorporación de un nuevo medio de transporte.

  - **Restricciones Técnicas:**
    - **CON-01:** Manejo de cuotas (Rate Limiting) y API Key para 15 millones de cuentas.
    - **CON-02:** Heterogeneidad de Fuentes de Información.
    - **CON-03:** Compatibilidad con Interfaces Externas.
    - **CON-06:** Enfoque Spec-Driven utilizando contratos OpenAPI v3 y AsyncAPI v2.

---

##  Paso 2: Establecer el Objetivo de la Iteración Seleccionando Drivers

- **Objetivo de la Iteración 1:** Definir la estructura arquitectónica de nivel superior del sistema para la plataforma Trotamundos, seleccionando una alternativa que organice el sistema en subdominios cohesivos, maximice la velocidad de desarrollo del prototipo y minimice la complejidad operativa inicial.
- **Drivers Seleccionados:**
  - **Restricciones:** CON-03 y CON-02.
  - **Requerimientos Funcionales:** US-01..03, US-04..06, US-11/12, US-16/17, US-30/31.
  - **Atributos de Calidad:** QA-01, QA-02, QA-04, QA-05.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar

- **Elemento Seleccionado:** El contexto completo de la plataforma "Trotamundos".

---

## Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas

### Tabla 1.4.1: Evaluación de Estilos Arquitectónicos Base

| Estilo Arquitectónico Evaluado | Descripción Estructural | Ventajas (Pros) respecto a los Impulsores | Desventajas (Contras) respecto a los Impulsores |
| :--- | :--- | :--- | :--- |
| **Opción A: Monolito Modular (SELECCIONADO)** | Sistema empaquetado y desplegado como un único ejecutable o contenedor, pero organizado internamente en capas estipuladas y módulos fuertemente encapsulados por subdominio. | **✓** Máxima velocidad de desarrollo y despliegue inicial: minimiza la complejidad técnica y evita la sobrecarga de infraestructura distribuida.<br/>**✓** Mantenibilidad y modularidad: aislamiento claro de código entre Cuentas, Ingesta e Itinerarios.<br/>**✓** Base de código unificada: facilidades para pruebas globales e integración continua.<br/>**✓** Evolucionabilidad: permite migrar módulos específicos a microservicios en el futuro mediante el patrón Higuera Estranguladora (*Strangler Fig*) si la escala lo exige. | Escalamiento global: para escalar un componente se replica toda la unidad ejecutable. Requiere estricta disciplina en el código para no violar los límites entre módulos. |
| **Opción B: Microservicios con Arquitectura Orientada a Eventos (EDA) (RECHAZADO)** | Descomposición en múltiples servicios autónomos con bases de datos independientes, comunicados de forma asincrónica mediante un bus de eventos (ej. Kafka). | **✓** Escalabilidad elástica e independiente por microservicio ante picos de carga.<br/>**✓** Aislamiento total de fallas entre servicios en tiempo de ejecución (QA-04, QA-05). | Alta complejidad técnica y operativa: requiere orquestadores, trazabilidad distribuida y gestión de consistencia eventual. En proyectos con baja complejidad inicial, reduce drásticamente la productividad del equipo. |
| **Opción C: Arquitectura Orientada a Servicios (SOA Tradicional con ESB) (RECHAZADO)** | Servicios corporativos desacoplados cuyas interacciones y transformaciones de datos son orquestadas centralmente por un Bus de Servicios Empresariales (ESB). | **✓** Simplifica la transformación y ruteo de formatos heterogéneos de correos y proveedores externos.<br/>**✓** Gobierno centralizado de integraciones. | El ESB representa un punto único de falla y un cuello de botella que perjudica la disponibilidad (QA-05). Alto acoplamiento en el bus de integración y elevada complejidad de mantenimiento. |

**Justificación de la Selección:**  
Se prioriza y selecciona la **Opción A: Monolito Modular**. En las etapas iniciales de un sistema, la sobrecarga de infraestructura de los microservicios reduce la productividad del equipo sin ofrecer un retorno de inversión inmediato. El Monolito Modular permite acotar el alcance, desarrollar rápidamente el prototipo y cumplir con los escenarios de calidad aplicando las siguientes tácticas internas:
- **Ingesta Asincrónica (QA-01):** Procesamiento en segundo plano (*Background Workers* / cola persistente de tareas en PostgreSQL (tabla outbox `ingestion_events`)) dentro del mismo ejecutable.
- **Aislamiento Analítico (QA-04):** Segregación lógica de datos (CQRS a nivel de base de datos), ejecutando las consultas analíticas pesadas sobre una réplica de lectura o esquema separado.
- **Resiliencia a Terceros (QA-07):** Implementación del patrón Corta-circuitos (*Circuit Breaker*) y reintentos en memoria dentro del módulo de adaptadores externos.

---

## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Interfaces & Conexión |
| :--- | :--- | :--- | :--- |
| **Clientes Web y Móviles** | Cliente Externo | Interfaz de usuario para navegadores Web y aplicaciones móviles nativas. | REST / HTTPS hacia los controladores. |
| **Controladores API** | Capa de Entrada | Enrutamiento de peticiones, validación de API Key y control de cuotas. | HTTP REST (OpenAPI v3) hacia clientes externos. |
| **Módulo de Autenticación** | Módulo Lógico | Registro de usuarios, gestión de credenciales y emisión/validación de tokens JWT. | Interfaz interna Go. |
| **Módulo de Itinerarios** | Módulo Lógico | Gestión transaccional del ciclo de vida de itinerarios y reservas del viajero. | Interfaz interna Go. |
| **Trabajador de Ingesta** | Módulo Lógico | Recepción y procesamiento asincrónico de correos de confirmación. | Escucha asíncrona de webhooks e hilos secundarios. |
| **Adaptadores Proveedores** | Módulo Lógico | Abstracción de llamadas hacia APIs externas de transporte y hoteles. | Interfaz estándar. |
| **Módulo de Analítica** | Módulo Lógico | Generación de reportes y métricas consolidando datos de reservas. | Interfaz interna Go. |
| **Bases de Datos** | Almacenamiento | Persistencia transaccional con esquemas aislados y réplica para análisis. | Conexión PostgreSQL Driver. |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones

### 1. Diagrama de Contexto — Vista de Caja Negra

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
    classDef system fill:#3d2a0a,stroke:#ffb74d,stroke-width:3px,color:#fff3e0,rx:10,ry:10;
    classDef actor fill:#0b2f47,stroke:#4fc3f7,stroke-width:2px,color:#e1f5fe,rx:10,ry:10;
    classDef external fill:#1f2a30,stroke:#90a4ae,stroke-width:2px,color:#eceff1,rx:10,ry:10;

    subgraph UsuariosActores["👥 Usuarios y Actores Humanos / Users & Human Actors"]
        Viajero["🧳 <b>Viajero / Traveler</b><br/>(Navegador Web & App Móvil)"]:::actor
        Agencia["🏢 <b>Agencia de Viajes / Travel Agency</b><br/>(Portal Corporativo / Analytics)"]:::actor
    end

    subgraph Frontera["🔶 Frontera del Sistema / System Boundary"]
        Trotamundos["🌍 <b>Plataforma Trotamundos</b><br/>(Sistema Principal / System Black Box)"]:::system
    end

    subgraph SistemasExternos["🔌 Sistemas Externos & Proveedores / External Systems & Providers"]
        ServidorCorreo["📧 <b>Servidores de Correo / Mail Servers</b><br/>(Gmail, Outlook via IMAP/OAuth2)"]:::external
        APIsProveedores["✈️ <b>APIs de Proveedores / Provider APIs</b><br/>(Aerolíneas, Hoteles, Transporte)"]:::external
        OAuthProviders["🔐 <b>Proveedores de Identidad / Identity Providers</b><br/>(Google, Apple OAuth2)"]:::external
    end

    Viajero -->|"HTTPS / REST<br/>Gestión de Itinerarios"| Trotamundos
    Agencia -->|"HTTPS / REST<br/>Reportes & Métricas"| Trotamundos

    Trotamundos <-->|"OAuth 2.0 / IMAP<br/>Ingesta de Confirmaciones"| ServidorCorreo
    Trotamundos <-->|"REST / HTTPS<br/>Sincronización de Reservas"| APIsProveedores
    Trotamundos <-->|"OAuth 2.0 / OpenID<br/>Autenticación de Usuarios"| OAuthProviders

    style UsuariosActores fill:#0d1b2a,stroke:#4fc3f7,stroke-width:1.5px,stroke-dasharray:6 4,color:#81d4fa
    style Frontera fill:#1f1608,stroke:#ffb74d,stroke-width:1.5px,stroke-dasharray:6 4,color:#ffcc80
    style SistemasExternos fill:#141b1f,stroke:#78909c,stroke-width:1.5px,stroke-dasharray:6 4,color:#b0bec5

    linkStyle 0,1 stroke:#4fc3f7,stroke-width:2px
    linkStyle 2,3,4 stroke:#ffb74d,stroke-width:2px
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
graph LR
    classDef system fill:#3d2a0a,stroke:#ffb74d,stroke-width:3px,color:#fff3e0,rx:10,ry:10;
    classDef actor fill:#0b2f47,stroke:#4fc3f7,stroke-width:2px,color:#e1f5fe,rx:10,ry:10;
    classDef external fill:#1f2a30,stroke:#90a4ae,stroke-width:2px,color:#eceff1,rx:10,ry:10;
    classDef desc fill:#0d1117,stroke:#30363d,stroke-width:1px,color:#c9d1d9,rx:6,ry:6;

    subgraph Leyenda["📖 Leyenda de la Vista de Contexto (Iteración 1)"]
        direction LR

        subgraph L1[" "]
            direction LR
            K1["🌍 <b>Trotamundos</b>"]:::system
            D1["<b>Caja Central</b><br/>Frontera del sistema como<br/>caja negra (System Boundary)"]:::desc
            K1 --- D1
        end

        subgraph L2[" "]
            direction LR
            K2["🧳 <b>Viajero</b> · 🏢 <b>Agencia</b>"]:::actor
            D2["<b>Actores Humanos</b><br/>Usuarios que consumen servicios<br/>desde la web y la app móvil"]:::desc
            K2 --- D2
        end

        subgraph L3[" "]
            direction LR
            K3["📧 <b>ServidorCorreo</b><br/>✈️ <b>APIsProveedores</b><br/>🔐 <b>OAuthProviders</b>"]:::external
            D3["<b>Sistemas Externos</b><br/>Servicios de terceros que<br/>interactúan con la plataforma"]:::desc
            K3 --- D3
        end

        L1 ~~~ L2 ~~~ L3
    end

    style Leyenda fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,color:#58a6ff
    style L1 fill:#1f1608,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:6 4
    style L2 fill:#0d1b2a,stroke:#4fc3f7,stroke-width:1px,stroke-dasharray:6 4
    style L3 fill:#141b1f,stroke:#78909c,stroke-width:1px,stroke-dasharray:6 4

    linkStyle 0 stroke:#ffb74d,stroke-width:2px
    linkStyle 1 stroke:#4fc3f7,stroke-width:2px
    linkStyle 2 stroke:#78909c,stroke-width:2px
```

### 2. Diagrama de Componentes y Conectores (C&C) — Distribución Interna del Monolito Modular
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
    classDef client fill:#0b2f47,stroke:#4fc3f7,stroke-width:2px,color:#e1f5fe,rx:10,ry:10;
    classDef gateway fill:#3d2a0a,stroke:#ffb74d,stroke-width:3px,color:#fff3e0,rx:10,ry:10;
    classDef module fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;

    subgraph Clientes["🌐 Clientes Externos / External Clients"]
        ClientWeb["💻 <b>Cliente Navegador Web</b><br/>Web Client"]:::client
        ClientMobile["📱 <b>Cliente Aplicación Móvil</b><br/>Mobile Client"]:::client
    end

    subgraph Monolito["🏛️ Monolito Modular Trotamundos / Trotamundos Modular Monolith"]
        Controllers["🚪 <b>Controladores API</b><br/>API Controllers"]:::gateway

        AuthModule["🔐 <b>Módulo de Autenticación</b><br/>AuthModule"]:::module
        ItineraryModule["🗺️ <b>Módulo de Itinerarios</b><br/>ItineraryModule"]:::module
        AnalyticsModule["📊 <b>Módulo de Analítica</b><br/>AnalyticsModule"]:::module

        subgraph ProcesoAsincrono["⚙️ Procesamiento Asincrónico / Async Processing"]
            WorkerIngestion["📥 <b>Trabajador de Ingesta</b><br/>WorkerIngestion"]:::module
            AdaptersProvider["🔌 <b>Adaptadores Proveedores</b><br/>AdaptersProvider"]:::module
        end

        DB_OLTP[("🗄️ <b>Base de Datos Principal</b><br/>OLTP")]:::db
        DB_OLAP[("📈 <b>Esquema / Réplica</b><br/>OLAP")]:::db
    end

    ClientWeb -->|"HTTPS / REST"| Controllers
    ClientMobile -->|"HTTPS / REST"| Controllers

    Controllers --> AuthModule
    Controllers --> ItineraryModule
    Controllers --> AnalyticsModule

    WorkerIngestion -->|"cola persistente de tareas en PostgreSQL (tabla outbox `ingestion_events`)"| ItineraryModule
    AdaptersProvider -->|"Llamada Interna"| ItineraryModule

    AuthModule --> DB_OLTP
    ItineraryModule --> DB_OLTP
    AnalyticsModule -.->|"Lectura Aislada / Réplica"| DB_OLAP

    style Clientes fill:#0d1b2a,stroke:#4fc3f7,stroke-width:1.5px,stroke-dasharray:6 4,color:#81d4fa
    style Monolito fill:#0d1117,stroke:#ffb74d,stroke-width:1.5px,stroke-dasharray:6 4,color:#ffcc80
    style ProcesoAsincrono fill:#0f1f14,stroke:#66bb6a,stroke-width:1.5px,stroke-dasharray:6 4,color:#a5d6a7

    linkStyle 0,1 stroke:#4fc3f7,stroke-width:2px
    linkStyle 2,3,4 stroke:#ffb74d,stroke-width:2px
    linkStyle 5,6 stroke:#66bb6a,stroke-width:2px
    linkStyle 7,8 stroke:#ba68c8,stroke-width:2px
    linkStyle 9 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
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
    classDef client fill:#0b2f47,stroke:#4fc3f7,stroke-width:2px,color:#e1f5fe,rx:10,ry:10;
    classDef gateway fill:#3d2a0a,stroke:#ffb74d,stroke-width:3px,color:#fff3e0,rx:10,ry:10;
    classDef module fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef desc fill:#0d1117,stroke:#30363d,stroke-width:1px,color:#c9d1d9,rx:6,ry:6;

    subgraph Leyenda["📋 Leyenda Explícita del Diagrama C&C (Iteración 1)"]
        direction TB

        subgraph Componentes["🧱 Componentes"]
            direction TB
            C1["🏛️ <b>Caja de Contención Externa (Monolito)</b><br/>Frontera del artefacto ejecutable único"]:::gateway
            C2["💻 <b>Clientes Externos</b><br/>Navegador web y app móvil que consumen la API"]:::client
            C3["🚪 <b>Controladores API</b><br/>Punto de entrada que enruta hacia los módulos"]:::gateway
            C4["🧩 <b>Módulos Internos</b><br/>Subdominios con responsabilidades desacopladas<br/>(incluye procesamiento asincrónico)"]:::module
            C5[("🗄️ <b>Base de Datos</b><br/>OLTP principal y esquema OLAP aislado (réplica física: objetivo)")]:::db
            C1 ~~~ C2 ~~~ C3 ~~~ C4 ~~~ C5
        end

        subgraph Lineas["🔗 Conexiones (Líneas)"]
            direction TB
            A1["Cliente"]:::desc -->|"HTTPS / REST"| B1["Controladores"]:::desc
            A2["Controladores"]:::desc -->|"Enrutamiento"| B2["Módulo"]:::desc
            A3["Worker / Adaptador"]:::desc -->|"Outbox PostgreSQL (cola persistente) / Llamada interna"| B3["Módulo"]:::desc
            A4["Módulo"]:::desc -->|"Acceso a datos"| B4[("OLTP")]:::db
            A5["Módulo Analítica"]:::desc -.->|"Lectura aislada (pool solo lectura; réplica física: objetivo)"| B5[("OLAP")]:::db
        end
    end

    style Leyenda fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,color:#58a6ff
    style Componentes fill:#161b22,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:6 4,color:#ffcc80
    style Lineas fill:#161b22,stroke:#4fc3f7,stroke-width:1px,stroke-dasharray:6 4,color:#81d4fa

    linkStyle 4 stroke:#4fc3f7,stroke-width:2px
    linkStyle 5 stroke:#ffb74d,stroke-width:2px
    linkStyle 6 stroke:#66bb6a,stroke-width:2px
    linkStyle 7 stroke:#ba68c8,stroke-width:2px
    linkStyle 8 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
```
---

## ADR-1
* ADR-1: Selección del Estilo Arquitectónico Base (Monolito Modular)

https://github.com/chiaraestebangomez/Entrega_Final/wiki/ADR-%E2%80%90-Iteracion-1

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban
|  Driver | Estado | Análisis de Cobertura en Iteración 1 |
| :--- | :--- | :--- |
| **CON-01** | Refuerzo implementado (no seleccionado en el Paso 2) | Rate limiting por IP/endpoint y `X-API-Key` (`RATE_LIMIT_*`, `API_KEYS`, `WEB_API_KEY`), junto con el modelo de datos particionable para el volumen nominal. |
| **CON-03** | Completo | Resuelto mediante la elección del Monolito Modular y adaptadores anti-corrupción para correo y proveedores. |
| **CON-02** | Completo | Resuelto mediante la capa de Controllers y el modelo canónico de reservas compartido por ingesta, proveedores y carga manual. |
| **CON-06** | Refuerzo implementado (no seleccionado en el Paso 2) | `api/openapi.yaml` y `api/asyncapi.yaml` parsean y la paridad OpenAPI ↔ router se valida en tests. |
| **US-01..03** | Implementado (prototipo) | `AuthModule`: registro, login JWT RS256, refresh rotativo, denylist de `jti` y aislamiento por `user_id`. |
| **US-04..06 / US-11..17 / US-30..31** | Implementado (prototipo) | Módulos `WorkerIngestion`, `ProviderSync`, `ItineraryModule` y `AnalyticsModule`; recubiertos por el smoke E2E. Las iteraciones posteriores los refinan. |
| **QA-01 / QA-02 / QA-04 / QA-05** | Implementado en prototipo (SLA no medido) | Ingesta asíncrona con outbox persistente, SPA embebida, esquema analítico separado (pool de solo lectura sobre la misma BD), healthchecks y circuit breakers. No hay benchmarks de ≤ 800 ms ni verificación del SLA 99,988 %; la conmutación automática pertenece a la topología objetivo de la Iteración 3. |
