## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Impulsores

- **Objetivo de la Iteración 3:** Diseñar la infraestructura física/virtual y las estrategias de almacenamiento de datos para garantizar la disponibilidad continua del servicio, la conmutación automática ante fallas de servidores y la capacidad de responder eficientemente a picos masivos de usuarios.
- **Drivers elegidos:**
  - **Escenarios de Atributos de Calidad Primarios:** QA-03, QA-05, QA-06, QA-08.
  - **Restricciones Técnicas:** CON-01.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar

- **Elementos Seleccionados:** La infraestructura de despliegue, los nodos de aplicación, la capa de borde (CDN/ALB) y el clúster de base de datos PostgreSQL.

---

### Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas por Decisión / Atributo de Calidad

---

####  Decisión 1: Alta Disponibilidad y Conmutación Automática por Falla (`QA-05` y `QA-06`)
* **Drivers Atendidos**: `QA-05` (Uptime / Disponibilidad global del 99.9%), `QA-06` (Failover automático en ≤ 30 s con RPO=0).
* **Módulo / Componente Involucrado**: Clúster PostgreSQL + Patroni Orchestrator + DB_OLTP Standby.

##### Tabla 3.4.1a: Evaluación de Alternativas para Disponibilidad y Failover de BD

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Redundancia Pasiva Warm Spare con Patroni (SELECCIONADO)** | Clúster PostgreSQL con réplica semi-síncrona (RPO=0) gestionada por el orquestador Patroni para conmutación automática. | ✓ **Failover en Tiempo (`QA-06`)**: Conmutación automática en ≤ 30 s con RPO=0 mediante replicación semi-síncrona.<br>✓ **Uptime Global (`QA-05`)**: Disponibilidad del 99.9% al eliminar el punto único de falla en la base de datos. | Costo adicional de infraestructura por servidores de respaldo en standby inactivos para escrituras directas. |
| **Opción B: Redundancia Activa Multimaestro Sin Orquestación (RECHAZADO)** | Clúster de base de datos con múltiples nodos de escritura activos de forma simultánea. | • Aprovechamiento al 100% de la capacidad de cómputo de todos los nodos de la BD en todo momento. | **Riesgo de Corrupción de Datos**: Alta complejidad y colisiones/conflictos en transacciones concurrentes de itinerarios. |
| **Opción C: Servidor Único Sin Replicación (RECHAZADO)** | Servidor de base de datos único de gran capacidad (Scale-Up) sin nodos de respaldo ni réplica. | • Simplicidad total de administración sin entornos ni sincronizaciones distribuidas. | **Violación estricta de `QA-05` y `QA-06`**: Cualquier fallo de hardware provoca caídas prolongadas (Downtime) y pérdida irrecuperable de transacciones. |

**Justificación de la Decisión 1 (Fondo para ADR-01 / Iteración 3):**
Se selecciona la **Opción A**. La redundancia pasiva guiada por Patroni permite lograr la conmutación automática en menos de 30 segundos sin arriesgar la integridad de los datos transaccionales (`QA-06`), asegurando el 99.9% de uptime anual (`QA-05`).

---

####  Decisión 2: Rendimiento Móvil y Distribución en la Capa de Borde (`QA-03`)
* **Drivers Atendidos**: `QA-03` (Rendimiento Móvil con First Contentful Paint FCP ≤ 1.4 s).
* **Módulo / Componente Involucrado**: Capa de Borde (CDN Cloudflare) + Balanceador ALB.

##### Tabla 3.4.1b: Evaluación de Alternativas para Rendimiento Móvil Borde

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Capa de Borde con CDN Cloudflare (SELECCIONADO)** | Almacenamiento en caché de activos estáticos y terminación TLS en la red de borde (Edge Layer) cercana al usuario final. | ✓ **Rendimiento Móvil (`QA-03`)**: FCP ≤ 1.4 s gracias al almacenamiento en caché y descarga acelerada en la capa de borde.<br>✓ **Reducción de Carga al Origen**: Absorbe el tráfico de activos estáticos sin saturar los servidores backend. | Costo del servicio de CDN y necesidad de gestionar políticas de invalidación de caché. |
| **Opción B: Servidor de Origen Directo sin CDN (RECHAZADO)** | Entrega de activos estáticos y respuestas desde los servidores de aplicación de origen tras el balanceador de carga (ALB). | • Menor complejidad de integración y eliminación de intermediarios en la red. | **Incapaz de cumplir `QA-03`**: Servir activos estáticos directamente desde el origen genera latencia de red elevada en dispositivos móviles (FCP > 1.4 s). |
| **Opción C: Descarga Local de Activos en Dispositivo Móvil (RECHAZADO)** | Empaquetar la totalidad de recursos e imágenes dentro de la aplicación móvil instalada. | • Elimina peticiones de red para recursos gráficos estáticos de la interfaz. | Incrementa drásticamente el tamaño del instalador de la app y dificulta la actualización dinámica de contenido. |

**Justificación de la Decisión 2 (Fondo para ADR-02 / Iteración 3):**
Se selecciona la **Opción A**. La colocación de una CDN en la capa de borde asegura que la carga inicial en dispositivos móviles no supere los 1.4 segundos (`QA-03`), reduciendo además la sobrecarga en la infraestructura principal.

---

####  Decisión 3: Escalabilidad de Almacenamiento y Cuentas (`CON-01` y `QA-08`)
* **Drivers Atendidos**: `CON-01` (Fragmentación por hash en PostgreSQL), `QA-08` (Escalabilidad para 15M de cuentas y picos de tráfico de 10x).
* **Módulo / Componente Involucrado**: Nodos Backend Stateless + Clúster Redis + Sharded PostgreSQL (`usuario_id`).

##### Tabla 3.4.1c: Evaluación de Alternativas para Escalabilidad de Almacenamiento y Cuentas

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Hash Sharding por `usuario_id` + Nodos Backend Stateless (SELECCIONADO)** | Particionado horizontal por hash de la base de datos PostgreSQL en la clave `usuario_id`, combinado con nodos de aplicación sin estado detrás de ALB. | ✓ **Escalabilidad de Cuentas (`CON-01`, `QA-08`)**: Distribución uniforme de escrituras e índices para 15M de cuentas.<br>✓ **Soporte a Picos de Carga (`QA-08`)**: Permite escalar horizontalmente los nodos de backend sin estado apoyándose en Redis. | Complejidad en la ejecución de consultas globales cruzadas que no incluyen la clave de partición (*shard key*). |
| **Opción B: Escalado Vertical (Scale-Up) de Servidor Único de Base de Datos (RECHAZADO)** | Aumentar capacidad de hardware (CPU/RAM/NVMe) en un único nodo de datos sin particionar. | • Operación simple que no requiere definir esquemas de particionado ni resolver consultas distribuidas. | **Inviable para `CON-01` y `QA-08`**: Alcanza rápidamente un techo físico de hardware y genera cuellos de botella en picos de tráfico de 10x. |
| **Opción C: Particionado Vertical por Tablas o Módulos (RECHAZADO)** | Mover tablas completas (ej. todas las cuentas a un servidor, todos los itinerarios a otro). | • Aísla módulos enteros en servidores separados. | Provoca desbalance severo si un módulo (ej. itinerarios) concentra el 90% del volumen de almacenamiento y escrituras. |

**Justificación de la Decisión 3 (Fondo para ADR-03 / Iteración 3):**
Se selecciona la **Opción A**. El Hash Sharding por `usuario_id` distribuye equilibradamente la carga de escrituras para los 15 millones de cuentas (`CON-01`, `QA-08`), asegurando que el sistema pueda absorber picos de tráfico de 10x sin degradar el almacenamiento.

---

## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Interfaces & Conexión |
| :--- | :--- | :--- | :--- |
| **CDN Cloudflare** | Capa de Borde | Almacenamiento en caché de activos estáticos y terminación TLS cercana al usuario. | HTTPS (Puerto 443) desde el cliente hacia el origen. |
| **Balanceador de Carga / ALB** | Balanceo de Carga  | Distribución de tráfico web y móvil entre las instancias backend activas. | HTTP/2 (Puerto 8080) hacia los nodos backend. |
| **Nodos Backend / AppServer Node 1 & Node 2** | Cómputo | Instancias *stateless* ejecutando el Monolito Modular de Trotamundos. | REST HTTP / Conexión a Redis y PostgreSQL. |
| **Clúster de Sesiones / Redis Session Cluster** | Memoria Distribuida | Almacenamiento centralizado de sesiones de usuario para habilitar nodos *stateless*. | Protocolo RESP (Puerto 6379). |
| **BD Principal / DB_OLTP Primary Shards** | Base de Datos Transaccional | Nodos primarios de escritura particionados por `usuario_id`. | Conexión JDBC (Puerto 5432) / Replicación Streaming. |
| **BD Secundaria / DB_OLTP Standby (Patroni)** | Base de Datos Standby | Nodo de respaldo en réplica semi-síncrona para conmutación automática. | Replicación Streaming / Healthcheck Patroni (Puerto 8008). |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones

### 1. Diagrama de Despliegue — Infraestructura y Alta Disponibilidad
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
    classDef borde fill:#0b2f47,stroke:#4fc3f7,stroke-width:2px,color:#e1f5fe,rx:10,ry:10;
    classDef compute fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef monitor fill:#3d1214,stroke:#ef5350,stroke-width:2px,color:#ffebee,rx:10,ry:10;

    subgraph CapaBorde["🌐 Capa de Borde y Enrutamiento / Edge Layer"]
        CDN["☁️ <b>CDN Cloudflare</b><br/>Caché Móvil FCP ≤ 1.4s (QAS-03)"]:::borde
        ALB["⚖️ <b>Balanceador de Carga / ALB</b><br/>NGINX"]:::borde
    end

    subgraph CapaComputo["🖥️ Capa de Cómputo Backend / Stateless Compute Tier"]
        Node1["🟢 <b>Nodo App 1 (Activo - Primario)</b><br/>Monolito Modular"]:::compute
        Node2["🟡 <b>Nodo App 2 (Standby / Auto-Scale)</b><br/>Monolito Modular"]:::compute
    end

    subgraph CapaEstado["🧠 Capa de Estado y Sesiones / State Tier"]
        Redis[("⚡ <b>Cluster Redis</b><br/>Sesiones Distribuidas & JWT")]:::db
    end

    subgraph CapaDatos["💾 Capa de Datos Persistente / Sharded Data Tier"]
        DBPrimary[("🗄️ <b>PostgreSQL Primary Master</b><br/>Escrituras / Shard Key usuario_id")]:::db
        DBStandby[("🗄️ <b>PostgreSQL Standby Replica</b><br/>Réplica Semi-Síncrona RPO=0")]:::db
    end

    subgraph CapaMonitoreo["🩺 Capa de Orquestación y Salud / HA Management"]
        Patroni["🛡️ <b>Patroni / Health Monitor Manager</b><br/>Heartbeat / Failover ≤ 30s (QAS-06)"]:::monitor
    end

    CDN -->|"HTTPS / 443"| ALB
    ALB -->|"HTTP / 8080 (Tráfico Normal)"| Node1
    ALB -.->|"HTTP / 8080 (Failover / Pico)"| Node2

    Node1 <-->|"RESP / 6379"| Redis
    Node2 <-->|"RESP / 6379"| Redis

    Node1 -->|"JDBC / 5432 (Escrituras/Lecturas)"| DBPrimary
    Node2 -.->|"JDBC / 5432 (Backup)"| DBPrimary

    DBPrimary ==>|"Replicación Semi-Síncrona (RPO=0)"| DBStandby

    Patroni -.->|"Heartbeat / Ping-Echo"| Node1
    Patroni -.->|"Heartbeat / Ping-Echo"| Node2
    Patroni -.->|"Heartbeat / Check BD"| DBPrimary
    Patroni -.->|"Promoción Automática en Failover"| DBStandby

    style CapaBorde fill:#0d1b2a,stroke:#4fc3f7,stroke-width:1.5px,stroke-dasharray:6 4,color:#81d4fa
    style CapaComputo fill:#0f1f14,stroke:#66bb6a,stroke-width:1.5px,stroke-dasharray:6 4,color:#a5d6a7
    style CapaEstado fill:#1a1022,stroke:#ba68c8,stroke-width:1.5px,stroke-dasharray:6 4,color:#ce93d8
    style CapaDatos fill:#1a1022,stroke:#ba68c8,stroke-width:1.5px,stroke-dasharray:6 4,color:#ce93d8
    style CapaMonitoreo fill:#2a0f11,stroke:#ef5350,stroke-width:1.5px,stroke-dasharray:6 4,color:#ef9a9a

    linkStyle 0,1 stroke:#4fc3f7,stroke-width:2px
    linkStyle 2 stroke:#4fc3f7,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 3,4 stroke:#66bb6a,stroke-width:2px
    linkStyle 5 stroke:#ba68c8,stroke-width:2px
    linkStyle 6 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 7 stroke:#e040fb,stroke-width:4px
    linkStyle 8,9,10,11 stroke:#ef5350,stroke-width:2px,stroke-dasharray:5 4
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
    classDef borde fill:#0b2f47,stroke:#4fc3f7,stroke-width:2px,color:#e1f5fe,rx:10,ry:10;
    classDef compute fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef monitor fill:#3d1214,stroke:#ef5350,stroke-width:2px,color:#ffebee,rx:10,ry:10;
    classDef desc fill:#0d1117,stroke:#30363d,stroke-width:1px,color:#c9d1d9,rx:6,ry:6;

    subgraph Leyenda["📋 Leyenda Explícita del Diagrama de Despliegue"]
        direction TB

        subgraph Componentes["🧱 Componentes"]
            direction TB
            C1["🌐 <b>Capa de Borde</b><br/>CDN y balanceador de carga (ALB)"]:::borde
            C2["🖥️ <b>Capa de Cómputo</b><br/>Nodos del monolito modular sin estado"]:::compute
            C3[("⚡ <b>Capa de Estado</b><br/>Redis: sesiones distribuidas y JWT")]:::db
            C4[("🗄️ <b>Capa de Datos</b><br/>PostgreSQL Primary y Standby")]:::db
            C5["🛡️ <b>Orquestación y Salud</b><br/>Patroni: heartbeat y failover automático"]:::monitor
            C6["📦 <b>Capas (cajas punteadas)</b><br/>Agrupan los nodos por responsabilidad"]:::desc
            C1 ~~~ C2 ~~~ C3 ~~~ C4 ~~~ C5 ~~~ C6
        end

        subgraph Lineas["🔗 Conexiones (Líneas)"]
            direction TB
            A1["CDN"]:::borde -->|"HTTPS / 443 · HTTP / 8080 (tráfico normal)"| B1["Destino"]:::desc
            A2["ALB"]:::borde -.->|"HTTP / 8080 (Failover / Pico)"| B2["Nodo Standby"]:::compute
            A3["Nodo App"]:::compute <-->|"RESP / 6379"| B3[("Redis")]:::db
            A4["Nodo App"]:::compute -->|"JDBC / 5432 (Lecturas / Escrituras)"| B4[("Primary")]:::db
            A5["Nodo Standby"]:::compute -.->|"JDBC / 5432 (Backup)"| B5[("Primary")]:::db
            A6["Primary"]:::db ==>|"Replicación Semi-Síncrona (RPO=0)"| B6[("Standby")]:::db
            A7["Patroni"]:::monitor -.->|"Heartbeat / Ping-Echo / Promoción en Failover"| B7["Nodo / BD"]:::desc
        end
    end

    style Leyenda fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,color:#58a6ff
    style Componentes fill:#161b22,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:6 4,color:#ffcc80
    style Lineas fill:#161b22,stroke:#4fc3f7,stroke-width:1px,stroke-dasharray:6 4,color:#81d4fa

    linkStyle 5 stroke:#4fc3f7,stroke-width:2px
    linkStyle 6 stroke:#4fc3f7,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 7 stroke:#66bb6a,stroke-width:2px
    linkStyle 8 stroke:#ba68c8,stroke-width:2px
    linkStyle 9 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 10 stroke:#e040fb,stroke-width:4px
    linkStyle 11 stroke:#ef5350,stroke-width:2px,stroke-dasharray:5 4
```

---

### 2. Diagrama de Secuencia UML (Vista Dinámica): Conmutación Automática por Falla (Failover & Replicación)
```mermaid
%%{init: {'theme': 'dark', 'themeVariables': {
  'fontFamily': 'Segoe UI, Roboto, sans-serif',
  'fontSize': '15px',
  'actorBkg': '#0b2f47',
  'actorBorder': '#4fc3f7',
  'actorTextColor': '#e1f5fe',
  'actorLineColor': '#484f58',
  'signalColor': '#8b949e',
  'signalTextColor': '#c9d1d9',
  'noteBkgColor': '#3d2a0a',
  'noteBorderColor': '#ffb74d',
  'noteTextColor': '#fff3e0',
  'activationBkgColor': '#161b22',
  'activationBorderColor': '#58a6ff',
  'sequenceNumberColor': '#0d1117',
  'labelBoxBkgColor': '#161b22',
  'labelBoxBorderColor': '#30363d',
  'labelTextColor': '#c9d1d9'
}}}%%
sequenceDiagram
    autonumber
    actor Client as 🧳 Cliente / Client (Web / Mobile)
    participant ALB as ⚖️ Balanceador de Carga / ALB
    participant Primary as 🗄️ DB_OLTP Primary (Master)
    participant Patroni as 🛡️ Patroni / Health Monitor
    participant Standby as 🗄️ DB_OLTP Standby (Replica)

    rect rgba(102, 187, 106, 0.12)
        Note over Primary, Standby: ✅ Operación Normal: Replicación Semi-síncrona (RPO=0)
        Client->>ALB: Petición HTTP / Transacción de Reserva
        ALB->>Primary: Escritura JDBC en Master
        Primary->>Standby: Replicar log WAL (Streaming Replication)
        Standby-->>Primary: ACK Confirmación de Réplica
        Primary-->>ALB: Confirmación de Transacción
        ALB-->>Client: HTTP 200 OK (Reserva Confirmada)
    end

    rect rgba(239, 83, 80, 0.14)
        Note over Primary, Patroni: ⚠️ Detección de Falla en Nodo Master (QAS-05, QAS-06)
        Patroni-x Primary: Ping / Heartbeat Check (Primary Caído)
        Patroni->>Patroni: Detectar falla (Timeout de respuesta)
    end

    rect rgba(255, 183, 77, 0.14)
        Note over Patroni, Standby: 🔄 Proceso de Failover Automático (≤ 30 s)
        Patroni->>Standby: Promocionar Standby a NUEVO MASTER
        Standby->>Standby: Cambiar estado a Escritura (Read-Write)
        Patroni->>ALB: Actualizar punteros de conexión JDBC / Routing
    end

    rect rgba(79, 195, 247, 0.12)
        Note over Client, Standby: 🚀 Recuperación Transparente sin Pérdida de Datos
        Client->>ALB: Nueva Petición HTTP / Transacción
        ALB->>Standby: Escritura JDBC en NUEVO MASTER
        Standby-->>ALB: Confirmación de Transacción
        ALB-->>Client: HTTP 200 OK (0 Reservas Perdidas - RPO=0)
    end
```

---

##  ADR-3: 
*   ADR-3.1: Conmutación Automática por Falla y Alta Disponibilidad con Patroni Orchestrator
*   ADR-3.2: Distribución en la Capa de Borde con CDN Cloudflare para Rendimiento Móvil
*   ADR-3.3: Escalabilidad Horizontal y Hash Sharding en PostgreSQL por `usuario_id`

https://github.com/chiaraestebangomez/Entrega_Final/wiki/ADR-%E2%80%90-Iteracion-3/_edit

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban 

| Driver | Estado | Análisis de Cobertura en Iteración 3 |
| :--- | :--- | :--- |
| **QA-03 (Móvil FCP $\le 1.4\text{ s}$)** | Completo | Resuelto mediante la capa de borde CDN Cloudflare. |
| **QA-05 (Disponibilidad $99.9\%$)** | Completo | Resuelto mediante nodos redundantes y balanceo ALB. |
| **QA-06 (Failover $\le 30\text{ s}$)** | Completo | Resuelto con Patroni y réplica semi-síncrona ($\text{RPO}=0$). |
| **QA-08 (Picos $10\times$)** | Completo | Resuelto con nodos *stateless* y auto-escalado horizontal. |
| **CON-01 (Hash Sharding)** | Completo | Resuelto particionando PostgreSQL por `usuario_id`. |
| **QA-23 (Deployability CI/CD)** | Sin terminar | Pasa al backlog para ser resuelto en la Iteración 4. |