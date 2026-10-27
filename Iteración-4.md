## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Drivers 

- **Objetivo de la Iteración 4:** Diseñar la autenticación del `AuthModule` y la capa de entrada para validar credenciales y tokens de forma rápida y stateless, garantizar que cada viajero acceda solo a su propia información, y formalizar los contratos de la API (Spec-Driven), con soluciones simples y consistentes con el monolito modular y la infraestructura de las iteraciones anteriores.
- **Drivers Seleccionados:**
  - **Requerimientos Funcionales Primarios:** `US-01..03`.
  - **Escenarios de Atributos de Calidad Primarios:** `QA-15`.
  - **Restricciones Técnicas:** `CON-06`, `CON-03`, `CON-02`.
  - **Atributos a preservar:** `QA-02` y `QA-08`.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar

- **Elementos Seleccionados:** `AuthModule`, la capa de entrada `API Controllers` (Iteración 1) y el `Redis Session Cluster` (Iteración 3).

---

## Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas

### Tabla 4.4.1: Evaluación de Estrategias de Autenticación

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers |
| :--- | :--- | :--- | :--- |
| **Opción A: JWT de vida corta validado localmente + Refresh Token en Redis (SELECCIONADO)** | `AuthModule` emite un JWT firmado (RS256) de 15 min con `sub = usuario_id`. El `JwtAuthFilter` de los API Controllers lo valida con la clave pública en memoria. El refresh token (opaco, guardado como hash en Redis) renueva la sesión y se borra en el logout. | **✓ Validación en QA-15:** verificación en memoria, muy por debajo de 50 ms.<br>**✓ Nodos stateless (QA-08):** no hay consulta a BD ni Redis por solicitud.<br>**✓ Web y Móvil (CON-02):** el mismo token sirve a ambos clientes.<br>**✓ Aislamiento (US-03):** el `usuario_id` sale solo del token validado.<br>**✓ Simplicidad (CON-03):** reutiliza el Redis de la Iteración 3. | La revocación de un token de acceso ya emitido demora hasta su expiración (15 min). Requiere gestionar la clave de firma. |
| **Opción B: Sesión opaca consultada en Redis en cada solicitud (RECHAZADO)** | El cliente envía un ID de sesión que el backend resuelve en Redis. | - Revocación inmediata de sesiones. | Agrega un viaje de red a Redis por solicitud y pone a Redis en la ruta crítica, afectando QA-02 y la disponibilidad. |
| **Opción C: Proveedor de identidad externo para todo el ciclo de sesión (RECHAZADO)** | Registro y login delegados a un servicio externo (ej. Auth0, Cognito). | - Menos código propio de autenticación. | Costo por usuario con 15 M de cuentas y dependencia crítica de un tercero, contra CON-03. |

**Justificación de la Selección:** Se prioriza y selecciona la **Opción A**. La validación local del JWT cumple `QA-15` sin sumar infraestructura y mantiene los nodos stateless (`QA-08`), mientras que Redis queda reservado a refresh y logout, resolviendo la convivencia JWT/Redis de la Iteración 3. Los 50 ms aplican a la validación del token en cada solicitud; el inicio de sesión incluye un hash de contraseña deliberadamente más lento y no forma parte de esa medida. El aislamiento se logra tomando el `usuario_id` únicamente del token y agregándolo a toda consulta en la capa de repositorio, coherente con el sharding por `usuario_id` de la Iteración 3. Como táctica complementaria para `CON-06`, los contratos OpenAPI v3 (y AsyncAPI v2 para los eventos de ingesta de la Iteración 2) se escriben antes del código y se validan automáticamente en las pruebas del repositorio.

---

## Paso 5: Instanciar Elementos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Interfaces & Conexión  |
| :--- | :--- | :--- | :--- |
| **Módulo de Autenticación** | Módulo Lógico | Registro, inicio y cierre de sesión, renovación de tokens y hash de contraseñas. | Interfaz interna `IAuthService`. REST `/auth/register`, `/auth/login`, `/auth/refresh`, `/auth/logout` (OpenAPI v3). |
| **Servicio de Tokens** | Componente Interno | Emisión de JWT (RS256, 15 min), generación y rotación de refresh tokens. | Interna a `AuthModule`. Protocolo RESP hacia Redis. |
| **Filtro JWT** | Capa de Entrada  | Validación de firma, vigencia y claims en memoria. Inyecta el `usuario_id` en la solicitud y rechaza con 401 los tokens inválidos. | Se ejecuta en los `API Controllers` antes de cada módulo. |
| **Almacén de Refresh Tokens** | Memoria Distribuida | Hash del refresh token con TTL y lista de tokens cerrados (`jti`) hasta su expiración. | Protocolo RESP (Puerto 6379), Redis de la Iteración 3. |
| **Repositorios de Datos** | Acceso a Datos | Toda consulta de itinerarios y reservas incluye el `usuario_id` del token. Usuarios en `auth_schema`. | Conexión JDBC / PostgreSQL. |
| **Contratos de API** | Especificación | `openapi.yaml` de `/auth/*` y de los endpoints de itinerarios, y AsyncAPI de los eventos de ingesta. Validados en las pruebas. | Archivos versionados en el repositorio (OpenAPI v3 / AsyncAPI v2). |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones 

### 1. Diagrama de Componentes y Conectores (C&C View) — Autenticación en el Monolito
https://drive.google.com/file/d/1dUw1Waic4Qb5m7TzPdOi27JPzV0fkWYO/view?usp=drive_link

---

### 2. Diagrama de Secuencia UML (Vista Dinámica): Ciclo de Sesión y Validación de Token
https://drive.google.com/file/d/1fSmozdweYbx5JUthu0GKj0h-Eu6P9MCg/view?usp=drive_link

---

## Paso 7: Evaluar el Diseño y Analizar el Tablero Design Kanban 

| Driver | Estado | Análisis de Cobertura en Iteración 4 |
| :--- | :--- | :--- |
| **US-01..03 (Cuentas)** | Completo | Resuelto mediante `AuthModule`, `TokenService` y consultas filtradas por `usuario_id`. |
| **QA-15 (JWT ≤ 50 ms / Aislamiento)** | Completo | Validación local en `JwtAuthFilter`, sin consultas externas por solicitud. |
| **CON-06 (Spec-Driven)** | Completo | Contratos OpenAPI v3 de `/auth/*` e itinerarios y AsyncAPI de ingesta, validados en las pruebas. |
| **CON-03 (Baja complejidad operativa)** | Completo | Reutiliza Redis y el monolito existentes, sin servicios nuevos. |
| **CON-02 (Web y Móvil)** | Completo | Un mismo JWT y los mismos endpoints REST para ambos clientes. |