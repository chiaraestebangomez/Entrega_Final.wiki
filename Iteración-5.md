## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Drivers

- **Objetivo de la Iteración 5:** Incorporar el módulo avanzado de **Sistema de Recomendación (Opción A)**, que sugiere de forma proactiva alternativas de alojamiento, transporte y rutas a partir del historial y las preferencias del viajero, con un esquema *human-in-the-loop* donde el viajero acepta, descarta o ajusta parámetros para refinar continuamente las recomendaciones. El diseño se integra como un módulo más del monolito modular, **sin modificar los elementos definidos en las iteraciones 1 a 4** y reutilizando la réplica analítica (Iteración 2), Redis (Iteración 3) y la capa de entrada con JWT (Iteración 4).
- **Drivers Seleccionados:**
  - **Requerimientos Funcionales Primarios:** `US-23..28` (agencia favorita, recomendaciones y respuesta a una recomendación), `US-29` (contacto con la agencia, que reutiliza el mismo adaptador) y `US-37` (nueva, ver más abajo).
  - **Escenarios de Atributos de Calidad Primarios:** `QA-24` y `QA-25` (nuevos, ver Anexo A).
  - **Restricciones Técnicas:** `CON-03`, `CON-06`.
  - **Atributos a preservar:** `QA-02`, `QA-04`, `QA-07`, `QA-08`, `QA-15` y `QA-19`.

**Historia de usuario nueva (a agregar en la página de User Stories):**

### US-37 · Refinar recomendaciones

> Como viajero quiero marcar una recomendación como de mi interés y ajustar parámetros (presupuesto, tipo de alojamiento o transporte, fechas) para que las recomendaciones se adapten a lo que busco.

- **Criterios de aceptación:**
  - Puedo marcar una recomendación como de mi interés o descartarla (`US-28`).
  - Puedo ajustar parámetros y la lista se actualiza al instante.
  - Mis acciones se usan para mejorar las recomendaciones futuras.
  - Marcar una recomendación como de interés no la agrega a mi itinerario: eso lo decido yo (`US-16`).



---



## Paso 3: Elegir el Elemento del Sistema a Refinar

- **Elementos Seleccionados:** el `Monolito Modular` (Iteración 1), donde se instancia el nuevo `RecommendationModule`, y los elementos existentes que éste reutiliza sin modificarlos: `AdaptersProvider` (Iteración 2), `DB_OLAP` (Iteración 2), `Redis Session Cluster` (Iteración 3) y `API Controllers` con `JwtAuthFilter` (Iteración 4).



---



## Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas por Decisión / Atributo de Calidad



---



### Decisión 1: Estrategia de generación y refinamiento de recomendaciones (`QA-24`, `QA-25`, `QA-19`, `QA-04`, `CON-03`)

- **Drivers Atendidos:** `US-27`, `US-28`, `US-37`, `QA-24` (tiempo de respuesta), `QA-25` (incorporación del feedback), `QA-19` (privacidad en la analítica), `QA-04` (aislamiento de la carga analítica), `QA-02` y `QA-08` (preservar), `CON-03` (baja complejidad operativa).
- **Módulos e Infraestructura Involucrados:** `RecommendationModule`, `DB_OLAP`, `Redis`, `ItineraryModule`.

#### Tabla 5.4.1a: Evaluación de Estrategias de Recomendación

| **Concepto / Táctica Evaluada**                                                                                                                          | **Descripción Estructural**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   | **Ventajas respecto a los Drivers**                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         | **Desventajas respecto a los Drivers**                                                                                                                                                                                  |
| -------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Opción A: Recomendación Híbrida dentro del Monolito: Modelo Global por Lotes + Re-ranking por Solicitud + Feedback en Dos Velocidades (SELECCIONADO)** | Un job programado entrena un **modelo global** (afinidades agregadas por destino y perfil) sobre `DB_OLAP`, que solo contiene datos anonimizados, y publica en Redis un *snapshot* del modelo y un *pool* de candidatos obtenidos por `AdaptersProvider`. Por cada solicitud, `RecommendationService` **re-rankea** el pool con el historial y las preferencias del propio usuario (leídos por `usuario_id`). El feedback actúa **de inmediato** (re-ranking con los parámetros ajustados) y **de forma diferida** (las señales se replican anonimizadas a `DB_OLAP` y entran en el siguiente entrenamiento). | ✓ **Respuesta rápida (QA-24):** lectura desde Redis y re-ranking liviano, sin consultas pesadas en la ruta crítica.\<br>✓ **Aislamiento analítico (QA-04):** el entrenamiento corre sobre la réplica, fuera del OLTP.\<br>✓ **Privacidad (QA-19):** el modelo se entrena solo con datos anonimizados. Los datos personales solo se leen del propio usuario autenticado.\<br>✓ **Human-in-the-loop (QA-25):** refinamiento inmediato y mejora continua del modelo.\<br>✓ **Simplicidad (CON-03):** sin servicios ni infraestructura nuevos.\<br>✓ **Nodos stateless (QA-08):** el snapshot es reconstruible desde Redis y `DB_OLAP`.\<br>✓ **Aislamiento (QA-15):** el `usuario_id` sale solo del token, y las consultas por usuario respetan el sharding de la Iteración 3. | El modelo global es menos preciso que uno entrenado con el historial individual. La frescura del modelo depende del ciclo del lote. El job requiere un lock distribuido en Redis para ejecutarse en un único nodo.      |
| **Opción B: Microservicio de ML Independiente con Almacén de Features e Inferencia en Línea (RECHAZADO)**                                                | Servicio separado de recomendación con su propio almacenamiento de características, entrenamiento incremental e inferencia en línea.                                                                                                                                                                                                                                                                                                                                                                                                                                                                          | - Mayor precisión y escalado independiente del componente.\<br>- Aislamiento total de fallas del recomendador.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | Introduce un servicio e infraestructura nuevos, contra `CON-03` y contra la decisión de la Iteración 1 de rechazar microservicios. Obliga a mover datos personales de los viajeros a otro sistema, tensionando `QA-19`. |
| **Opción C: Cálculo Sincrónico por Solicitud sobre el OLTP, Entrenando con el Historial Identificado (RECHAZADO)**                                       | Cada solicitud calcula las recomendaciones consultando el historial completo en la base transaccional. El entrenamiento usa el historial por usuario con identificadores.                                                                                                                                                                                                                                                                                                                                                                                                                                     | - Máxima frescura. Implementación directa.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Consultas pesadas en la ruta crítica comprometen `QA-02` y `QA-04`. Entrenar con historial identificado sobre el repositorio analítico viola `QA-19`.                                                                   |

**Justificación de la Decisión 1 (Fondo para ADR-5.1):** Se selecciona la **Opción A**. Separa el trabajo costoso (entrenamiento sobre datos anonimizados, fuera del OLTP) del trabajo liviano por solicitud (re-ranking sobre datos del propio usuario), lo que permite cumplir `QA-24` sin degradar `QA-02` ni `QA-04` y sin exponer datos personales en el repositorio analítico (`QA-19`). El esquema de dos velocidades responde al requisito *human-in-the-loop*: los ajustes del viajero se reflejan al instante, y sus señales mejoran el modelo en el siguiente ciclo. Como todo se ejecuta dentro del monolito y sobre infraestructura existente, se respeta `CON-03`. Si Redis no está disponible, el módulo responde sin recomendaciones y el resto del panel sigue funcionando.



---



### Decisión 2: Fuente de las recomendaciones y rol de la agencia favorita (`US-23..29`, `QA-07`)

- **Drivers Atendidos:** `US-23..26` (agencia favorita), `US-27` (cada recomendación indica la agencia que la propone), `US-28` y `US-29` (consultas y contacto con la agencia), `QA-07` (caída de un proveedor externo), `QA-20` (extensibilidad).
- **Módulos Involucrados:** `RecommendationModule`, `AdaptersProvider`.

#### Tabla 5.4.1b: Evaluación de Alternativas para la Fuente de Recomendaciones

| **Concepto / Táctica Evaluada**                                                                    | **Descripción Estructural**                                                                                                                                                                                                                          | **Ventajas respecto a los Drivers**                                                                                                                                                                                                                                                                                                                                                                                                                               | **Desventajas respecto a los Drivers**                                                                                                                       |
| -------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Opción A: Motor Propio que Filtra y Prioriza el Catálogo de la Agencia Favorita (SELECCIONADO)** | El motor de Trotamundos genera y ordena candidatos, restringiéndolos al catálogo de la agencia favorita del viajero, consultado mediante un nuevo `IAgencyAdapter` dentro de `AdaptersProvider`. Cada recomendación lleva la agencia que la propone. | ✓ **US-23..27:** respeta la agencia favorita y la etiqueta de origen.\<br>✓ **US-25:** cambiar de agencia solo cambia el filtro, sin reentrenar.\<br>✓ **Resiliencia (QA-07):** el adaptador reutiliza Circuit Breaker y, ante una caída, el último catálogo en caché.\<br>✓ **Extensibilidad (QA-20):** una agencia nueva se incorpora por interfaz, sin tocar el núcleo.\<br>✓ **US-28/29:** el mismo adaptador envía las consultas y solicitudes a la agencia. | Depende de que cada agencia exponga un catálogo consultable. La calidad de las sugerencias queda acotada por ese catálogo.                                   |
| **Opción B: Recomendaciones Provistas Íntegramente por la Agencia (RECHAZADO)**                    | La agencia envía sus propuestas y Trotamundos solo las muestra, sin motor propio.                                                                                                                                                                    | - Sin lógica de recomendación propia.                                                                                                                                                                                                                                                                                                                                                                                                                             | No aplica análisis del historial ni *human-in-the-loop*, por lo que incumple el requerimiento avanzado. Acopla la calidad del servicio a cada agencia.       |
| **Opción C: Motor Propio sin Considerar la Agencia Favorita (RECHAZADO)**                          | El motor recomienda sobre el universo completo de proveedores, ignorando la agencia elegida.                                                                                                                                                         | - Independiente de las agencias.                                                                                                                                                                                                                                                                                                                                                                                                                                  | Contradice `US-23..27` (la agencia como fuente, la etiqueta de origen y el cambio de agencia) y elimina el canal natural de derivación de `US-28` y `US-29`. |

**Justificación de la Decisión 2 (Fondo para ADR-5.2):** Se selecciona la **Opción A**. Combina el análisis propio del historial, que exige el requerimiento avanzado, con la agencia favorita como fuente y canal de contacto, que definen las historias `US-23..29`. Reutiliza el patrón Adaptador y el Circuit Breaker de la Iteración 2, por lo que no se agregan mecanismos de integración nuevos.



---



## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| **Elemento Instanciado**      | **Capa / Tipo de Elemento**            | **Responsabilidades Asignadas**                                                                                                                                                                                                                                                                            | **Interfaces & Conexión**                                                               |
| ----------------------------- | -------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Módulo de Recomendación**   | Módulo Lógico (nuevo)                  | Agrupa la generación, el servicio y el refinamiento de recomendaciones, y la gestión de agencia favorita.                                                                                                                                                                                                  | Interfaz interna `IRecommendationService`. REST (OpenAPI v3).                           |
| **Servicio de Recomendación** | Componente Interno                     | Re-ranking por solicitud con el historial y las preferencias del `usuario_id` del token. Excluye las descartadas y etiqueta la agencia de cada recomendación.                                                                                                                                              | Lee Redis (RESP) y `IItineraryService`. Interna al módulo.                              |
| **Servicio de Preferencias**  | Componente Interno                     | Preferencias de recomendación, agencia favorita (alta, consulta, cambio y baja) y recomendaciones descartadas.                                                                                                                                                                                             | Acceso a datos por `usuario_id` en `recommendation_schema`.                             |
| **Servicio de Interacciones** | Componente Interno                     | Registra el feedback del viajero (interés, descarte, ajuste), dispara el re-ranking inmediato y gestiona las solicitudes a la agencia (`US-28`, `US-29`) con su estado.                                                                                                                                    | Acceso a datos por `usuario_id`. `IAgencyAdapter`.                                      |
| **Generador por Lotes**       | Job Programado                         | Entrena el modelo global sobre `DB_OLAP`, obtiene catálogo y alternativas, y publica snapshot y pool en Redis. Usa un lock distribuido para ejecutarse en un solo nodo y prioriza ventanas fuera de los picos.                                                                                             | JDBC de solo lectura a `DB_OLAP`. RESP a Redis. `IAgencyAdapter` e `ITransportAdapter`. |
| **Adaptador de Agencias**     | Capa de Integración (extensión)        | Consulta del catálogo y envío de solicitudes a la agencia favorita, con Circuit Breaker y último catálogo en caché.                                                                                                                                                                                        | Interfaz `IAgencyAdapter` dentro de `AdaptersProvider` (Iteración 2). REST.             |
| **Caché de Recomendaciones**  | Memoria Distribuida (reutilizado)      | Snapshot del modelo, pool de candidatos y resultado por usuario con TTL (*cache-aside*).                                                                                                                                                                                                                   | Protocolo RESP (Puerto 6379), Redis de la Iteración 3.                                  |
| **Esquema de Recomendación**  | Almacenamiento Transaccional           | Preferencias, agencia favorita, señales de feedback, descartadas y solicitudes a la agencia, particionado por `usuario_id`.                                                                                                                                                                                | Conexión JDBC / PostgreSQL sobre `DB_OLTP`.                                             |
| **Modelo Global**             | Almacenamiento Analítico (reutilizado) | Afinidades agregadas y anonimizadas, derivadas de las señales replicadas desde el OLTP.                                                                                                                                                                                                                    | Réplica `DB_OLAP`, esquema `analytics_schema`.                                          |
| **Contratos de API**          | Especificación (extensión)             | Se agregan al `openapi.yaml`: `GET /agencies`, `GET/PUT/DELETE /me/favorite-agency`, `GET/PUT /me/preferences`, `GET /recommendations`, `POST /recommendations/{id}/feedback`, `POST /recommendations/{id}/info-request`, `POST /agency-requests` y `GET /agency-requests/{id}`. Validados en las pruebas. | Archivo versionado en el repositorio (OpenAPI v3).                                      |

### Impacto sobre las iteraciones anteriores

| **Iteración** | **Elemento**                | **Cambio**                                                                                                             |
| ------------- | --------------------------- | ---------------------------------------------------------------------------------------------------------------------- |
| **1**         | API Controllers             | Se agregan endpoints. No cambia su rol.                                                                                |
| **2**         | AdaptersProvider            | Se agrega la interfaz `IAgencyAdapter` junto a `ITransportAdapter`. Sin cambios en el núcleo (`QA-20`).                |
| **2**         | `DB_OLTP` / `DB_OLAP`       | Se agrega `recommendation_schema` en OLTP. La replicación hacia OLAP incluye sus señales ya anonimizadas.              |
| **3**         | Infraestructura             | **Sin cambios.** El módulo corre en los mismos nodos stateless, sobre el mismo Redis y con la misma clave de sharding. |
| **4**         | `JwtAuthFilter` y contratos | Sin cambios en el filtro. Los nuevos endpoints quedan detrás de él. Se extiende el `openapi.yaml`.                     |



---



## Paso 6: Bosquejar Vistas y Registrar Decisiones

> La vista de despliegue de la Iteración 3 **no cambia**: el `RecommendationModule` se ejecuta dentro del monolito, en los nodos existentes.

### 1. Diagrama de Componentes y Conectores (C&C View) — Módulo de Recomendación en el Monolito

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
    classDef module fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef reco fill:#0f2e33,stroke:#26c6da,stroke-width:2px,color:#e0f7fa,rx:10,ry:10;
    classDef sec fill:#3d1214,stroke:#ef5350,stroke-width:2px,color:#ffebee,rx:10,ry:10;
    classDef external fill:#1f2a30,stroke:#90a4ae,stroke-width:2px,color:#eceff1,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;

    ClientWeb["💻 <b>Cliente Navegador Web</b><br/>Web Client"]:::client
    ClientMobile["📱 <b>Cliente Aplicación Móvil</b><br/>Mobile Client"]:::client

    subgraph Externos["🔌 Sistemas Externos / External Systems"]
        ExternalAPIs["🏢 <b>Agencias y Proveedores</b><br/>Agencies & Provider APIs"]:::external
    end

    subgraph Monolito["🏛️ Monolito Modular Trotamundos / Trotamundos Modular Monolith (Iteración 5)"]
        subgraph Entrada["🚪 Capa de Entrada / Entry Layer"]
            JwtFilter["🛡️ <b>JwtAuthFilter</b>"]:::sec
            Controllers["🚪 <b>Controladores API</b><br/>API Controllers"]:::module
        end
        ItineraryModule["🗺️ <b>Módulo de Itinerarios</b><br/>ItineraryModule"]:::module
        AdaptersProvider["🔌 <b>Administrador de Adaptadores</b><br/>AdaptersProvider (+ IAgencyAdapter)"]:::module

        subgraph RecoModule["🎯 Módulo de Recomendación / RecommendationModule (nuevo)"]
            RecoService["🎯 <b>RecommendationService</b><br/>Re-ranking por solicitud"]:::reco
            PrefService["⚙️ <b>PreferencesService</b><br/>Preferencias y agencia favorita"]:::reco
            InteractionService["💬 <b>InteractionService</b><br/>Feedback y solicitudes a la agencia"]:::reco
            BatchJob["🧠 <b>RecommendationBatchJob</b><br/>Modelo global por lotes"]:::reco
        end
    end

    Redis[("⚡ <b>Redis</b><br/>Snapshot, Pool y Caché")]:::db
    DB_OLTP[("🗄️ <b>Base de Datos Principal</b><br/>OLTP · recommendation_schema")]:::db
    DB_OLAP[("📈 <b>Réplica de Lectura</b><br/>OLAP · datos anonimizados")]:::db

    ClientWeb -->|"HTTPS / REST + Bearer JWT"| JwtFilter
    ClientMobile -->|"HTTPS / REST + Bearer JWT"| JwtFilter
    JwtFilter -->|"usuario_id del claim sub"| Controllers
    Controllers -->|"Llamada interna"| ItineraryModule
    Controllers -->|"GET /recommendations"| RecoService
    Controllers -->|"/me/preferences · /me/favorite-agency"| PrefService
    Controllers -->|"Feedback · solicitudes a la agencia"| InteractionService
    RecoService -->|"Preferencias y descartadas"| PrefService
    RecoService -->|"Historial del usuario"| ItineraryModule
    RecoService <-->|"Pool, modelo y caché · RESP"| Redis
    PrefService -->|"recommendation_schema"| DB_OLTP
    InteractionService -->|"Señales de feedback con usuario_id"| DB_OLTP
    InteractionService -->|"Solicitud de información / contacto"| AdaptersProvider
    AdaptersProvider <-->|"REST / Circuit Breaker"| ExternalAPIs
    BatchJob -.->|"Lectura anonimizada"| DB_OLAP
    BatchJob -->|"Catálogo y alternativas"| AdaptersProvider
    BatchJob -->|"Publica pool y snapshot · RESP"| Redis
    DB_OLTP -.->|"Replicación asíncrona anonimizada"| DB_OLAP
    ItineraryModule -->|"Consultas con usuario_id"| DB_OLTP

    style Externos fill:#141b1f,stroke:#78909c,stroke-width:1.5px,stroke-dasharray:6 4,color:#b0bec5
    style Monolito fill:#0d1117,stroke:#ffb74d,stroke-width:1.5px,stroke-dasharray:6 4,color:#ffcc80
    style Entrada fill:#2a0f11,stroke:#ef5350,stroke-width:1px,stroke-dasharray:3 3,color:#ef9a9a
    style RecoModule fill:#0b2226,stroke:#26c6da,stroke-width:1.5px,stroke-dasharray:3 3,color:#80deea

    linkStyle 0,1 stroke:#4fc3f7,stroke-width:2px
    linkStyle 2 stroke:#ef5350,stroke-width:2px
    linkStyle 3,8,15 stroke:#66bb6a,stroke-width:2px
    linkStyle 4,5,6,7,12 stroke:#26c6da,stroke-width:2px
    linkStyle 9,10,11,16,18 stroke:#ba68c8,stroke-width:2px
    linkStyle 13 stroke:#90a4ae,stroke-width:2px
    linkStyle 14,17 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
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
    classDef container fill:#0d1117,stroke:#ffb74d,stroke-width:2px,color:#ffcc80,rx:10,ry:10;
    classDef module fill:#12301a,stroke:#66bb6a,stroke-width:2px,color:#e8f5e9,rx:10,ry:10;
    classDef reco fill:#0f2e33,stroke:#26c6da,stroke-width:2px,color:#e0f7fa,rx:10,ry:10;
    classDef sec fill:#3d1214,stroke:#ef5350,stroke-width:2px,color:#ffebee,rx:10,ry:10;
    classDef external fill:#1f2a30,stroke:#90a4ae,stroke-width:2px,color:#eceff1,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef desc fill:#0d1117,stroke:#30363d,stroke-width:1px,color:#c9d1d9,rx:6,ry:6;

    subgraph Leyenda["📋 Leyenda Explícita del Diagrama C&C (Iteración 5)"]
        direction TB

        subgraph Componentes["🧱 Componentes"]
            direction TB
            C1["🏛️ <b>Monolito Modular</b><br/>Frontera del artefacto ejecutable único"]:::container
            C2["💻 <b>Clientes Externos</b><br/>Navegador web y app móvil que envían el Bearer JWT"]:::client
            C3["🛡️ <b>Componentes de Seguridad</b><br/>JwtAuthFilter (valida el token e inyecta el usuario_id)"]:::sec
            C4["🧩 <b>Módulos Existentes</b><br/>Controladores API, Itinerarios y Adaptadores (Iteraciones 1 a 4)"]:::module
            C5["🎯 <b>Módulo de Recomendación (nuevo)</b><br/>Servicio, Preferencias, Interacciones y Generador por lotes"]:::reco
            C6[("🗄️ <b>Almacenes de Datos</b><br/>Redis, OLTP principal y réplica OLAP anonimizada")]:::db
            C7["🔌 <b>Agencias y Proveedores</b><br/>Sistemas externos consultados por adaptadores"]:::external
            C8["📦 <b>Subsistemas (cajas punteadas)</b><br/>Capa de Entrada y Módulo de Recomendación"]:::desc
            C1 ~~~ C2 ~~~ C3 ~~~ C4 ~~~ C5 ~~~ C6 ~~~ C7 ~~~ C8
        end

        subgraph Lineas["🔗 Conexiones (Líneas)"]
            direction TB
            A1["Cliente"]:::client -->|"HTTPS / REST + Bearer JWT"| B1["JwtAuthFilter"]:::sec
            A2["JwtAuthFilter"]:::sec -->|"usuario_id del claim sub"| B2["Controladores"]:::module
            A3["Controladores"]:::module -->|"Llamada interna al módulo nuevo"| B3["Recomendación"]:::reco
            A4["Recomendación"]:::reco <-->|"RESP"| B4[("Redis")]:::db
            A5["Adaptadores"]:::module <-->|"REST / Circuit Breaker"| B5["Agencia / Proveedor"]:::external
            A6["Generador por lotes"]:::reco -.->|"Lectura anonimizada"| B6[("OLAP")]:::db
            A7["OLTP"]:::db -.->|"Replicación asíncrona anonimizada"| B7[("OLAP")]:::db
            A8["Módulo"]:::reco -->|"Consultas con usuario_id"| B8[("OLTP")]:::db
        end
    end

    style Leyenda fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,color:#58a6ff
    style Componentes fill:#161b22,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:6 4,color:#ffcc80
    style Lineas fill:#161b22,stroke:#4fc3f7,stroke-width:1px,stroke-dasharray:6 4,color:#81d4fa

    linkStyle 7 stroke:#4fc3f7,stroke-width:2px
    linkStyle 8 stroke:#ef5350,stroke-width:2px
    linkStyle 9 stroke:#26c6da,stroke-width:2px
    linkStyle 10 stroke:#ba68c8,stroke-width:2px
    linkStyle 11 stroke:#90a4ae,stroke-width:2px
    linkStyle 12 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 13 stroke:#ba68c8,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 14 stroke:#ba68c8,stroke-width:2px
```



---



### 2. Diagrama de Secuencia UML (Vista Dinámica): Recomendación, Refinamiento por Feedback y Reentrenamiento por Lotes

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
    actor Client as 🧳 Viajero / Cliente (Web / Mobile)
    participant Filter as 🛡️ JwtAuthFilter
    participant Reco as 🎯 RecommendationService
    participant Inter as 💬 InteractionService
    participant Redis as ⚡ Redis
    participant Core as 🗺️ ItineraryModule
    participant DB as 🗄️ DB_OLTP
    participant Batch as 🧠 RecommendationBatchJob
    participant Adapter as 🔌 AdaptersProvider
    participant OLAP as 📈 DB_OLAP

    rect rgba(79, 195, 247, 0.12)
        Note over Client, DB: 🎯 Flujo 1: Consulta de Recomendaciones Personalizadas (QAS-24, QAS-15)
        Client->>Filter: GET /recommendations con Bearer JWT
        Filter->>Filter: Validar firma y vigencia en memoria
        alt ✅ Token válido
            Filter->>Reco: Solicitar recomendaciones del usuario_id del token
            Reco->>Redis: Buscar resultado en caché del usuario
            alt Caché con resultado vigente
                Redis-->>Reco: Recomendaciones en caché
            else Sin resultado en caché
                Reco->>Redis: Leer snapshot del modelo y pool de candidatos
                Reco->>Core: Obtener historial del usuario_id
                Reco->>DB: Leer preferencias, descartadas y agencia favorita por usuario_id
                Reco->>Reco: Re-rankear, excluir descartadas y etiquetar la agencia
                Reco->>Redis: Guardar resultado con TTL
            end
            Reco-->>Client: HTTP 200 OK con recomendaciones separadas de los viajes
        else ❌ Token inválido o vencido
            Filter-->>Client: HTTP 401 Unauthorized
        end
    end

    rect rgba(102, 187, 106, 0.12)
        Note over Client, DB: 🔁 Flujo 2: Refinamiento Inmediato por Feedback (QAS-25, US-28, US-37)
        Client->>Filter: POST /recommendations/id/feedback (interés, descarte o ajuste)
        Filter->>Inter: Registrar feedback del usuario_id del token
        Inter->>DB: Guardar señal y marcar descartada por usuario_id
        Inter->>Redis: Invalidar caché del usuario
        Inter->>Reco: Re-rankear con los parámetros ajustados
        Reco-->>Client: HTTP 200 OK con la lista refinada
        Note over Client, Core: ℹ️ Marcar interés no agrega nada al itinerario. El viajero lo decide aparte con el alta manual de reservas (US-16)
    end

    rect rgba(255, 183, 77, 0.14)
        Note over Batch, OLAP: 🧠 Flujo 3: Reentrenamiento por Lotes sobre Datos Anonimizados (QAS-04, QAS-19)
        DB-->>OLAP: Replicación asíncrona de las señales ya anonimizadas
        Batch->>Redis: Adquirir lock distribuido (un solo nodo ejecuta)
        Batch->>OLAP: Leer señales anonimizadas
        Batch->>Batch: Reentrenar el modelo global
        Batch->>Adapter: Obtener catálogo y alternativas de la agencia y proveedores
        alt Circuito CERRADO (operación normal)
            Adapter-->>Batch: Catálogo actualizado
        else Circuito ABIERTO (agencia o proveedor caído)
            Adapter-->>Batch: Último catálogo en caché (stale data)
        end
        Batch->>Redis: Publicar snapshot del modelo y pool de candidatos
        Batch->>Redis: Liberar lock
    end
```



---



## ADR-5

- **ADR-5.1:** Recomendación híbrida dentro del monolito: modelo global por lotes sobre datos anonimizados y re-ranking por solicitud con feedback en dos velocidades.
- **ADR-5.2:** Motor propio que filtra y prioriza el catálogo de la agencia favorita mediante `IAgencyAdapter`.



---



## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban

| **Driver**                               | **Estado** | **Análisis de Cobertura en Iteración 5**                                                                                                                                |
| ---------------------------------------- | ---------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **US-23..26 (Agencia favorita)**         | Completo   | Resuelto mediante `PreferencesService` y los endpoints `/agencies` y `/me/favorite-agency`.                                                                             |
| **US-27 (Recibir recomendaciones)**      | Completo   | `RecommendationService` devuelve las recomendaciones separadas de los viajes, con la agencia que las propone. Ninguna se agrega al itinerario sin decisión del viajero. |
| **US-28 / US-37 (Responder y refinar)**  | Completo   | `InteractionService` registra interés, descarte y ajustes, con re-ranking inmediato. Las descartadas no vuelven a mostrarse.                                            |
| **US-29 (Contactar a la agencia)**       | Completo   | `InteractionService` envía la solicitud con los datos de la reserva por `IAgencyAdapter` y expone su estado. Solo disponible con agencia favorita.                      |
| **QA-24 (Respuesta de recomendaciones)** | Completo   | Resultado en Redis (*cache-aside*) y re-ranking liviano por solicitud, sin consultas pesadas en la ruta crítica.                                                        |
| **QA-25 (Incorporación del feedback)**   | Completo   | Refinamiento inmediato y mejora del modelo en el siguiente ciclo de entrenamiento.                                                                                      |
| **QA-02 / QA-08 (Preservar)**            | Completo   | Sin cambios en la ruta crítica de itinerarios. Los nodos siguen stateless: el snapshot es reconstruible.                                                                |
| **QA-04 / QA-19 (Preservar)**            | Completo   | El entrenamiento corre sobre `DB_OLAP` con datos anonimizados. Los datos personales se leen solo del usuario autenticado.                                               |
| **QA-07 (Preservar)**                    | Completo   | `IAgencyAdapter` reutiliza Circuit Breaker y el último catálogo en caché. Sin Redis, el módulo responde sin recomendaciones y el resto no se ve afectado.               |
| **QA-15 (Preservar)**                    | Completo   | Todos los endpoints nuevos quedan detrás de `JwtAuthFilter`, y toda consulta incluye el `usuario_id` del token.                                                         |
| **CON-03 / CON-06**                      | Completo   | Sin servicios nuevos. Contratos OpenAPI v3 extendidos y validados en las pruebas.                                                                                       |