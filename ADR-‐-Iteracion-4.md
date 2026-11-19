# ADR-4

---

#  ADR-4.1: Autenticación Stateless con JWT de Vida Corta y Refresh Token en Redis

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 4 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
El módulo de autenticación (`AuthModule`) y los controladores de la capa de entrada (`API Controllers`) deben gestionar el ciclo de vida de sesión de los viajeros (`US-01..03`), garantizando que cada solicitud HTTP verifique la identidad del usuario y aplique el aislamiento estricto de datos por `usuario_id`.

Esta solución de seguridad debe cumplir con restricciones técnicas y atributos de calidad fundamentales:
1. **Rendimiento de Seguridad (`QA-15`)**: Objetivo de $\le 50\text{ ms}$ para la validación de credenciales y tokens de acceso (no medido en el prototipo: hay pruebas funcionales, sin benchmarks de latencia).
2. **Acceso Multiplataforma (`CON-02`)**: Un esquema de autenticación único y transparente tanto para clientes web como para la aplicación móvil nativa.
3. **Simplicidad Operativa (`CON-03`)**: Mantener baja la complejidad operativa de la startup, reutilizando la infraestructura Redis establecida en la Iteración 3.
4. **Preservar Nodos Stateless (`QA-08`)**: Evitar que la capa de cómputo mantenga estado local de sesión o realice consultas a base de datos en cada petición HTTP.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Verificación de Token Ultra-Rápida (`QA-15`)**: Validación de firma y vigencia en memoria local, con objetivo $\le 50\text{ ms}$ no medido.
* **Aislamiento de Cuentas (`US-03`)**: Extracción segura del `usuario_id` del token para inyectarlo en las consultas de repositorio.
* **Nodos Backend Sin Estado (`QA-08`)**: Cero consultas a base de datos relacional en la ruta crítica de autorización.
* **Reutilización de Infraestructura (`CON-03`)**: Gestión de tokens de actualización (*Refresh Tokens*) sobre el clúster Redis existente.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: JWT de Vida Corta Validado Localmente + Refresh Token en Redis (SELECCIONADO)**
El `AuthModule` emite un token JWT firmado asimétricamente (RS256) de vida corta (15 min) que contiene el `usuario_id` y un `jti`. El filtro `JwtAuthFilter` valida la firma con la clave pública en memoria sin tocar la BD y consulta en Redis la denylist de `jti` (fail-closed: `503 revocation_unavailable`). Un token de actualización opaco (*Refresh Token*), guardado como hash con TTL en Redis y rotado atómicamente, permite renovar la sesión y se invalida al cerrar sesión.
* **Ventajas (Pros)**:
  *  **Validación en `QA-15`**: Verificación de firma en memoria; el objetivo $< 5\text{ ms}$ / $50\text{ ms}$ no está certificado por benchmarks en el prototipo.
  *  **Nodos Stateless (`QA-08`)**: Sin estado de sesión local ni lecturas a PostgreSQL en la ruta crítica; sí se consulta la denylist de `jti` en Redis en cada solicitud autenticada.
  *  **Multiplataforma (`CON-02`)**: El encabezado `Authorization: Bearer <token>` sirve de forma idéntica para clientes Web y Móviles.
  *  **Aislamiento Estricto (`US-03`)**: El `usuario_id` proviene exclusivamente del token verificado por el backend.
* **Desventajas (Contras)**:
  *  La denylist (*JTI Blacklist*) en Redis permite la revocación inmediata, pero añade un viaje a Redis por solicitud y convierte esa dependencia en fail-closed: si Redis falla, las rutas autenticadas devuelven `503 revocation_unavailable`.

#### **Opción B: Sesión Opaca Consultada en Redis por Solicitud (RECHAZADO)**
El cliente envía un identificador de sesión opaco que el backend debe resolver mediante una consulta síncrona al clúster Redis en cada petición HTTP entrante.
* **Ventajas (Pros)**:
  * • Permite la revocación inmediata de cualquier sesión activa en tiempo real.
* **Desventajas (Contras)**:
  *  Agrega un viaje de red síncrono a Redis por cada petición, afectando la latencia web (`QA-02`) y convirtiendo a Redis en un punto único de falla para la autorización.

#### **Opción C: Proveedor de Identidad Externo SaaS (RECHAZADO)**
Delegar el registro, inicio de sesión y emisión de tokens a un servicio gestionado de terceros (ej. Auth0, AWS Cognito).
* **Ventajas (Pros)**:
  * • Reduce la cantidad de código propio a escribir para la gestión de usuarios.
* **Desventajas (Contras)**:
  *  **Violación de `CON-03`**: Costo operativo y por usuario prohibitivo para la escala proyectada de 15M de cuentas, además de introducir dependencia crítica de un tercero.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: JWT de Vida Corta Validado Localmente + Refresh Token en Redis**.

La validación asimétrica local del token JWT en la capa de entrada (`JwtAuthFilter`) resuelve la firma en memoria sin saturar la base de datos transaccional (`QA-08`), con el objetivo `QA-15` de $\le 50\text{ ms}$ todavía no medido. Redis participa además en la validación: cada solicitud consulta `auth:jti:<jti>`; la rotación del *Refresh Token* y el cierre de sesión (`/auth/logout`) también lo usan. El diseño es *fail-closed* para no aceptar tokens revocados, asumiendo explícitamente la dependencia de Redis (`CON-03`).

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Validación de permisos multiplataforma sin sobrecarga de base relacional en la ruta crítica (`QA-15`, `CON-02`); se añade un `GET` a Redis por solicitud, asumido explícitamente por el diseño *fail-closed*.
* **Consecuencia Negativa (Ventana de Expiración del Token)**: Un token comprometido podría utilizarse hasta que venza su ventana de 15 minutos.
  * *Mitigación*: Se configura una vida útil corta (15 min) para el JWT de acceso y se registra el identificador único del token (`jti`) en Redis ante un cierre de sesión voluntario (*Logout Blacklist*).

---

#  ADR-4.2: Gobernanza de Contratos de API Spec-Driven con OpenAPI v3 y AsyncAPI v2

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 4 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
Debido a la existencia de múltiples clientes (Navegador Web y Aplicación Móvil) y la interacción con servicios externos e ingesta asincrónica de eventos, se requiere formalizar el gobierno de las interfaces de comunicación del sistema.

Se debe cumplir con la restricción técnica **`CON-06`**: Adoptar un enfoque orientado a especificaciones (*Spec-Driven*), formalizando de manera estricta los contratos de las APIs HTTP/REST mediante **OpenAPI v3** y los eventos asincrónicos mediante **AsyncAPI v2**.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Gobernanza Spec-Driven (`CON-06`)**: Redacción formal previa de esquemas JSON/YAML de API.
* **Consistencia Multiplataforma (`CON-02`)**: Garantizar que el backend y los clientes Web/Móvil compartan contratos idénticos e inalterables.
* **Desarrollo Desacoplado**: Permitir que los equipos de frontend y móvil trabajen en paralelo utilizando servidores de simulación (*Mocks*) basados en la especificación.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Contratos OpenAPI v3 y AsyncAPI v2 Redactados Previamente con Validación Automática (SELECCIONADO)**
Especificación previa de contratos OpenAPI v3 para los endpoints REST (`/auth/*`, `/trips/*`, `/reservations/*`) y AsyncAPI v2 para los eventos de ingesta de la Iteración 2. Los archivos de especificación se versionan en el repositorio y se validan automáticamente en las pruebas: ambos YAML parsean y las rutas declaradas en `openapi.yaml` coinciden con las registradas en `router.go`.
* **Ventajas (Pros)**:
  *  **Cumplimiento de `CON-06`**: Enfoque *Spec-Driven* real donde el contrato rige la implementación y no al revés.
  *  **Consistencia Multiplataforma (`CON-02`)**: Evita desalineaciones en los nombres de atributos o tipos de datos entre Web, Android e iOS.
  *  **Pruebas Automatizadas**: Permite detectar automáticamente desacoples de rutas al ejecutar la suite de pruebas del repositorio (`make test`); no hay configuración de CI en el prototipo.
* **Desventajas (Contras)**:
  *  Requiere la disciplina de redactar y actualizar los archivos de especificación YAML antes de escribir las tipos y controladores Go.

#### **Opción B: Documentación Code-First Generada desde el Código (RECHAZADO)**
Implementar primero los controladores y modelos de la aplicación y extraer la especificación OpenAPI de forma reactiva mediante anotaciones en el código fuente compilado (ej. Springdoc / Swagger Annotations).
* **Ventajas (Pros)**:
  * • Menor esfuerzo inicial de diseño formal previo a la fase de programación.
* **Desventajas (Contras)**:
  *  **Violación Estricta de `CON-06`**: Rompe el enfoque *Spec-Driven*, propiciando cambios unilaterales en la API que rompen las aplicaciones móviles instaladas en los teléfonos de los usuarios.

#### **Opción C: Documentación Manual No Vinculante en Texto o Wiki (RECHAZADO)**
Mantenimiento informal de los endpoints y estructuras JSON en documentos de texto externos o tablas de Wiki sin vinculación con el código.
* **Ventajas (Pros)**:
  * • Cero configuración de herramientas de validación o esquemas YAML formales.
* **Desventajas (Contras)**:
  *  Documentación propensa a desactualizarse rápidamente, sin posibilidad de ejecutar validaciones automáticas durante las pruebas del repositorio.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Contratos OpenAPI v3 y AsyncAPI v2 Redactados Previamente con Validación Automática**.

Adoptar la redacción previa de especificaciones OpenAPI v3 y AsyncAPI v2 satisface la restricción `CON-06`. Este enfoque favorece la paridad de contratos entre los clientes Web y Móvil (`CON-02`). En el prototipo la validación automatizada se limita al parseo de ambos YAML y a la paridad OpenAPI ↔ router; no se comparan respuestas reales ni esquemas, y AsyncAPI no se contrasta con los eventos del outbox.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Alineación total de interfaces entre equipos, habilitando el desarrollo desacoplado mediante *Mocks* y asegurando la estabilidad de la API (`CON-02`, `CON-06`).
* **Consecuencia Negativa (Sobrecarga de Mantenimiento)**: Posible desfase si un desarrollador modifica un controlador sin actualizar la especificación YAML.
  * *Mitigación*: Se incluyen pruebas automatizadas que verifican que ambos YAML parsean y que las rutas de `openapi.yaml` coinciden con `router.go` (y viceversa); una discrepancia hace fallar la suite de pruebas, no la compilación.
