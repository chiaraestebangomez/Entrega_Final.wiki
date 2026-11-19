## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Drivers 

- **Objetivo de la Iteración 4:** Diseñar la autenticación del `AuthModule` y la capa de entrada para validar credenciales y tokens de forma rápida y stateless, garantizar que cada viajero acceda solo a su propia información, y formalizar los contratos de la API (Spec-Driven), con soluciones simples y consistentes con el monolito modular y la infraestructura de las iteraciones anteriores.
- **Drivers Seleccionados:**
  - **Requerimientos Funcionales Primarios:** `US-01..03`.
  - **Escenarios de Atributos de Calidad Primarios:** `QA-15`.
  - **Restricciones Técnicas:** `CON-06`, `CON-03`, `CON-02`.
  - **Atributos a preservar:** `QA-02` y `QA-08`.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar

- **Elementos Seleccionados:** `AuthModule`, la capa de entrada `API Controllers` (Iteración 1) y el `Clúster de Sesiones Redis` (Iteración 3).

---

### Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas por Decisión / Atributo de Calidad

---

####  Decisión 1: Autenticación Stateless y Rendimiento de Seguridad (`QA-15`, `US-01..03`, `CON-02`, `CON-03`)
* **Drivers Atendidos**: `QA-15` (Aislamiento de los datos del usuario), `US-01..03` (Registro, login/logout y aislamiento estricto de información por `usuario_id`), `CON-02` (Heterogeneidad de Fuentes de Información), `CON-03` (Compatibilidad con Intefaces Externas), `QA-08` (Soporte de la carga nominal).
* **Módulos e Infraestructura Involucrados**: `AuthModule`, `API Controllers` (`JwtAuthFilter`), y Clúster de Sesiones `Redis`.

##### Tabla 4.4.1a: Evaluación de Alternativas para Autenticación y Seguridad Stateless

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: JWT de Vida Corta con Denylist de `jti` en Redis + Refresh Token en Redis (SELECCIONADO)** | `AuthModule` emite un JWT firmado (RS256) de 15 min con `sub = usuario_id` y `jti`. El middleware `auth` valida la firma con la clave pública en memoria **y** consulta una denylist de `jti` en Redis para detectar revocaciones. El refresh token (hash opaco en Redis con rotación atómica) renueva la sesión. El cierre de sesión revoca el `jti` del access token y el refresh token. | ✓ **Nodos Stateless (`QA-08`)**: Sin estado de sesión local; la denylist es estado compartido y efímero en Redis.<br>✓ **Web y Móvil (`CON-02`)**: Un mismo esquema de token sirve de forma transparente a ambos clientes.<br>✓ **Aislamiento (`US-03`)**: El `usuario_id` proviene exclusivamente del token validado y se agrega a las consultas.<br>✓ **Revocación inmediata**: El `logout` revoca el `jti`, por lo que el access token deja de aceptarse antes de los 15 min.<br>✓ **Simplicidad (`CON-03`)**: Reutiliza la infraestructura Redis existente de la Iteración 3. | La denylist introduce una dependencia de Redis en la ruta crítica; está diseñada *fail-closed* (`503 revocation_unavailable`) para no aceptar tokens revocados, por lo que una caída de Redis bloquea las rutas autenticadas. |
| **Opción B: Sesión Opaca Consultada en Redis por Solicitud (RECHAZADO)** | El cliente envía un ID de sesión opaco que el backend debe resolver mediante una consulta síncrona a Redis en cada petición HTTP. | • Permite la revocación inmediata de sesiones en tiempo real. | Agrega un viaje de red a Redis por solicitud en la ruta crítica, afectando la latencia web (`QA-02`) y poniendo a Redis como punto de fallo directo. |
| **Opción C: Proveedor de Identidad Externo Gestionado SaaS (RECHAZADO)** | Registro e inicio de sesión delegados enteramente a un servicio externo (ej. Auth0, Cognito). | • Menor cantidad de código propio de autenticación a desarrollar y mantener. | Costo por usuario elevado al escalar a 15M de cuentas y dependencia crítica de un tercero, atentando contra `CON-03`. |

**Justificación de la Decisión 1:**
Se selecciona la **Opción A**, ajustada con una **denylist de `jti` en Redis** para permitir revocación inmediata del access token. La firma del JWT se valida localmente y la denylist agrega una consulta liviana a Redis en la ruta crítica; `QA-15` (≤ 50 ms) es un objetivo: las pruebas cubren firma, revocación por JTI, rotación y fail-closed, pero no hay benchmarks ni tests de latencia con Redis real. Los nodos siguen siendo stateless (`QA-08`) porque la denylist es estado compartido y efímero, no memoria local. Redis ya no queda reservado sólo a actualizar/cerrar sesión: también participa en la validación. El inicio de sesión incluye un hash de contraseña deliberadamente más lento y no forma parte de esa medida. El aislamiento (`US-03`) se logra tomando el `usuario_id` únicamente del token y agregándolo a toda consulta iniciada por una petición autenticada; los trabajos internos de archivado y sincronización operan globalmente sin `user_id`. La denylist es *fail-closed*: si Redis no está disponible, la API responde `503 revocation_unavailable` para no aceptar tokens potencialmente revocados.

---

####  Decisión 2: Gobernanza de Contratos de API y Especificación Spec-Driven (`CON-06`)
* **Drivers Atendidos**: `CON-06` (Enfoque Spec-Driven utilizando contratos OpenAPI v3 para REST y AsyncAPI v2 para eventos de ingesta).
* **Módulos y Componentes Involucrados**: `API Controllers`, `AuthModule`, y Pruebas del Repositorio de Código.

##### Tabla 4.4.1b: Evaluación de Alternativas para Gobernanza Spec-Driven

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: Contratos OpenAPI v3 y AsyncAPI v2 Redactados Previamente con Validación Automática (SELECCIONADO)** | Especificación previa de contratos OpenAPI v3 para `/auth/*` e itinerarios, y AsyncAPI v2 para los eventos de ingesta de la Iteración 2, validados automáticamente en las pruebas: se comprueba que ambos YAML parsean y que las rutas declaradas coinciden con el router; no se comparan respuestas reales ni esquemas, y AsyncAPI no se contrasta con los eventos. | ✓ **Gobernanza Spec-Driven (`CON-06`)**: Garantiza la consistencia estricta de la API entre el backend, el cliente Web y la App Móvil (`CON-02`).<br>✓ **Desarrollo Desacoplado**: Permite generar mocks para trabajar el frontend en paralelo y detectar desacoples en la suite de pruebas. | Requiere la disciplina de redactar y actualizar los archivos de especificación antes de implementar código Go. |
| **Opción B: Documentación Code-First Generada desde el Código (RECHAZADO)** | Desarrollar primero los controladores de la aplicación y extraer la documentación Swagger/OpenAPI mediante anotaciones en el código compilado. | • Menor esfuerzo inicial de diseño de interfaces previo a la etapa de codificación. | **Violación estricta de `CON-06`**: Rompe el enfoque *Spec-Driven*, incrementa el riesgo de desalineación con aplicaciones móviles y genera cambios no coordinados en la API. |
| **Opción C: Documentación Manual No Vinculante en Texto o Wiki (RECHAZADO)** | Mantenimiento informal de los endpoints y estructuras JSON en documentos o tablas de texto externas. | • Cero sobrecarga de herramientas de prueba o esquemas formales de especificación. | Documentación propenso a desactualizarse rápidamente, sin posibilidad de validación automatizada en las pruebas del repositorio. |

**Justificación de la Decisión 2:**
Se selecciona la **Opción A**. Como táctica complementaria para `CON-06`, los contratos OpenAPI v3 (y AsyncAPI v2 para los eventos de ingesta) se escriben antes del código y se validan automáticamente en las pruebas (parseo de ambos YAML y paridad OpenAPI ↔ router), asegurando consistencia multiplataforma (`CON-02`). No se validan respuestas reales contra los esquemas.

---

## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Interfaces & Conexión  |
| :--- | :--- | :--- | :--- |
| **AuthModule** | Módulo Lógico | Registro, inicio y cierre de sesión, renovación de tokens y hash de contraseñas. | Interfaz interna `AuthModule`. REST `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` (OpenAPI v3). |
| **TokenService** | Componente Interno | Emisión de JWT (RS256, 15 min), generación y rotación de refresh tokens. | Interna a `AuthModule`. Protocolo RESP hacia Redis. |
| **JwtAuthFilter** | Capa de Entrada  | Validación de firma, vigencia y claims en memoria más consulta de la denylist de `jti` en Redis. Inyecta el `usuario_id`, rechaza con 401 los tokens inválidos o revocados y con 503 (`revocation_unavailable`) si Redis no responde. | Se ejecuta en los `API Controllers` antes de cada módulo. |
| **Clúster de Sesiones Redis** | Memoria Distribuida | Hash del refresh token con TTL y lista de tokens cerrados (`jti`) hasta su expiración. | Protocolo RESP (Puerto 6379), Redis de la Iteración 3. |
| **Repositorios de Datos** | Acceso a Datos | Toda consulta iniciada por una petición autenticada filtra por el `usuario_id` del token; los trabajos internos de archivado y sincronización son globales. Usuarios en el esquema `auth`. | PostgreSQL. |
| **Contratos de API** | Especificación | `openapi.yaml` de `/auth/*`, `/trips/*` y `/reservations/*`, y `asyncapi.yaml` de los eventos de ingesta. Las pruebas verifican el parseo de ambos YAML y la paridad de rutas OpenAPI ↔ router; no validan respuestas ni esquemas. | Archivos versionados en el repositorio (OpenAPI v3 / AsyncAPI v2). |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones 

### 1. Diagrama de Componentes y Conectores (C&C View) — Autenticación en el Monolito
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
    classDef sec fill:#3d1214,stroke:#ef5350,stroke-width:2px,color:#ffebee,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;

    ClientWeb["💻 <b>Cliente Navegador Web</b><br/>Web Client"]:::client
    ClientMobile["📱 <b>Cliente Aplicación Móvil</b><br/>Mobile Client"]:::client

    subgraph Monolito["🏛️ Monolito Modular Trotamundos / Trotamundos Modular Monolith (Iteración 4)"]
        subgraph Entrada["🚪 Capa de Entrada / Entry Layer"]
            JwtFilter["🛡️ <b>JwtAuthFilter</b>"]:::sec
            Controllers["🚪 <b>Controladores API</b><br/>API Controllers"]:::module
        end
        AuthModule["🔐 <b>Módulo de Autenticación</b><br/>AuthModule"]:::module
        TokenService["🔑 <b>TokenService</b>"]:::sec
        ItineraryModule["🗺️ <b>Módulo de Itinerarios</b><br/>ItineraryModule"]:::module
    end

    Redis[("⚡ <b>Redis</b><br/>Refresh Tokens y Denylist")]:::db
    DB_OLTP[("🗄️ <b>Base de Datos Principal</b><br/>OLTP")]:::db

    ClientWeb -->|"HTTPS / REST + Bearer JWT"| JwtFilter
    ClientMobile -->|"HTTPS / REST + Bearer JWT"| JwtFilter
    JwtFilter -->|"usuario_id del claim sub"| Controllers
    Controllers --> AuthModule
    Controllers --> ItineraryModule
    AuthModule --> TokenService
    TokenService -->|"RESP"| Redis
    JwtFilter -.->|"Consulta de tokens cerrados"| Redis
    AuthModule -->|"auth_schema"| DB_OLTP
    ItineraryModule -->|"Consultas con usuario_id"| DB_OLTP

    style Monolito fill:#0d1117,stroke:#ffb74d,stroke-width:1.5px,stroke-dasharray:6 4,color:#ffcc80
    style Entrada fill:#2a0f11,stroke:#ef5350,stroke-width:1px,stroke-dasharray:3 3,color:#ef9a9a

    linkStyle 0,1 stroke:#4fc3f7,stroke-width:2px
    linkStyle 2 stroke:#ef5350,stroke-width:2px
    linkStyle 3,4 stroke:#66bb6a,stroke-width:2px
    linkStyle 5,6 stroke:#ef5350,stroke-width:2px
    linkStyle 7 stroke:#ef5350,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 8,9 stroke:#ba68c8,stroke-width:2px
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
    classDef sec fill:#3d1214,stroke:#ef5350,stroke-width:2px,color:#ffebee,rx:10,ry:10;
    classDef db fill:#2d1a3d,stroke:#ba68c8,stroke-width:2px,color:#f3e5f5;
    classDef desc fill:#0d1117,stroke:#30363d,stroke-width:1px,color:#c9d1d9,rx:6,ry:6;

    subgraph Leyenda["📋 Leyenda Explícita del Diagrama C&C (Iteración 4)"]
        direction TB

        subgraph Componentes["🧱 Componentes"]
            direction TB
            C1["🏛️ <b>Monolito Modular</b><br/>Frontera del artefacto ejecutable único"]:::container
            C2["💻 <b>Clientes Externos</b><br/>Navegador web y app móvil que envían el Bearer JWT"]:::client
            C3["🛡️ <b>Componentes de Seguridad</b><br/>JwtAuthFilter (valida el token) y TokenService (emite y revoca)"]:::sec
            C4["🧩 <b>Módulos Internos</b><br/>Controladores API, Autenticación e Itinerarios"]:::module
            C5[("🗄️ <b>Almacenes de Datos</b><br/>Redis (refresh tokens y denylist) y OLTP principal")]:::db
            C6["📦 <b>Capa de Entrada (caja punteada)</b><br/>Agrupa el filtro JWT y los controladores"]:::desc
            C1 ~~~ C2 ~~~ C3 ~~~ C4 ~~~ C5 ~~~ C6
        end

        subgraph Lineas["🔗 Conexiones (Líneas)"]
            direction TB
            A1["Cliente"]:::client -->|"HTTPS / REST + Bearer JWT"| B1["JwtAuthFilter"]:::sec
            A2["JwtAuthFilter"]:::sec -->|"usuario_id del claim sub"| B2["Controladores"]:::module
            A3["Controladores"]:::module -->|"Llamada interna"| B3["Módulo"]:::module
            A4["AuthModule"]:::module -->|"Emisión de tokens"| B4["TokenService"]:::sec
            A5["TokenService"]:::sec -->|"RESP"| B5[("Redis")]:::db
            A6["JwtAuthFilter"]:::sec -.->|"Consulta de tokens cerrados"| B6[("Redis")]:::db
            A7["Módulo"]:::module -->|"auth_schema / consultas con usuario_id"| B7[("OLTP")]:::db
        end
    end

    style Leyenda fill:#0d1117,stroke:#58a6ff,stroke-width:1.5px,color:#58a6ff
    style Componentes fill:#161b22,stroke:#ffb74d,stroke-width:1px,stroke-dasharray:6 4,color:#ffcc80
    style Lineas fill:#161b22,stroke:#4fc3f7,stroke-width:1px,stroke-dasharray:6 4,color:#81d4fa

    linkStyle 5 stroke:#4fc3f7,stroke-width:2px
    linkStyle 6 stroke:#ef5350,stroke-width:2px
    linkStyle 7 stroke:#66bb6a,stroke-width:2px
    linkStyle 8 stroke:#ef5350,stroke-width:2px
    linkStyle 9 stroke:#ef5350,stroke-width:2px
    linkStyle 10 stroke:#ef5350,stroke-width:2px,stroke-dasharray:5 4
    linkStyle 11 stroke:#ba68c8,stroke-width:2px
```



---

### 2. Diagrama de Secuencia UML (Vista Dinámica): Ciclo de Sesión y Validación de Token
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
    participant Auth as 🔐 AuthModule
    participant Token as 🔑 TokenService
    participant Redis as ⚡ Redis
    participant Core as 🗺️ ItineraryModule
    participant DB as 🗄️ DB_OLTP

    rect rgba(79, 195, 247, 0.12)
        Note over Client, DB: 🔓 Flujo 1: Inicio de Sesión (US-01, US-02)
        Client->>Auth: POST /auth/login
        Auth->>DB: Verificar credenciales
        Auth->>Token: Emitir tokens
        Token->>Redis: Guardar hash del refresh token con TTL
        Token-->>Client: Access JWT (15 min) y refresh token
    end

    rect rgba(102, 187, 106, 0.12)
        Note over Client, DB: 🛡️ Flujo 2: Solicitud Autenticada y Aislada (QAS-15, US-03)
        Client->>Filter: GET /trips con Bearer JWT
        Filter->>Filter: Validar firma y vigencia en memoria
        Filter->>Redis: GET auth:jti:<jti> (denylist)
        alt ✅ Token válido y no revocado
            Filter->>Core: Consultar viajes del usuario_id del token
            Core->>DB: SELECT filtrado por usuario_id
            Core-->>Client: HTTP 200 OK con los viajes propios
        else ❌ Token inválido, vencido o revocado
            Filter-->>Client: HTTP 401 Unauthorized
        else ⚠️ Denylist no disponible
            Filter-->>Client: HTTP 503 revocation_unavailable (fail-closed)
        end
    end

    rect rgba(255, 183, 77, 0.14)
        Note over Client, Redis: 🔄 Flujo 3: Renovación y Cierre de Sesión
        Client->>Auth: POST /auth/refresh
        Auth->>Token: Validar y rotar refresh token
        Token->>Redis: Reemplazar hash del refresh token
        Token-->>Client: Nuevo access JWT y nuevo refresh token
        Client->>Auth: POST /auth/logout
        Token->>Redis: Borrar refresh token y registrar jti cerrado
    end
```

---

##  ADR-4: 
*  ADR-4.1: Autenticación Stateless con JWT de Vida Corta y Refresh Token en Redis
*  ADR-4.2: Gobernanza de Contratos de API Spec-Driven con OpenAPI v3 y AsyncAPI v2
https://github.com/chiaraestebangomez/Entrega_Final/wiki/ADR-%E2%80%90-Iteracion-4/

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban 

| Driver | Estado | Análisis de Cobertura en Iteración 4 |
| :--- | :--- | :--- |
| **US-01..03** | Completo | Resuelto mediante `AuthModule`, `TokenService` y consultas filtradas por `usuario_id`. |
| **QA-15** | Completo | Validación local de firma/vigencia más consulta a la denylist de `jti` en Redis por solicitud (503 si no está disponible); sin estado de sesión local. Objetivo ≤50 ms no medido. |
| **CON-06** | Completo | Contratos OpenAPI v3 de `/auth/*`, `/trips/*` y `/reservations/*`, y AsyncAPI de ingesta: las pruebas verifican que ambos YAML parsean y que OpenAPI coincide con las rutas del router; no se comparan respuestas ni esquemas. |
| **CON-03** | Completo | Reutiliza Redis y el monolito existentes, sin servicios nuevos. |
| **CON-02** | Completo | Un mismo JWT y los mismos endpoints REST para ambos clientes. |