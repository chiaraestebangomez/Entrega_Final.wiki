# Iteración 2 del Método ADD (Attribute-Driven Design)

## Diseño de los Módulos Internos, Ingesta Asincrónica, Adaptadores y Aislamiento Analítico

> **Marco Metodológico:** ADD 3.0 (Attribute-Driven Design).  
> **Nota de Proceso:** De acuerdo con la especificación del método ADD 3.0 para iteraciones subsecuentes a la Iteración 1, se omite el Paso 1 (*Review Inputs*), comenzando directamente en el Paso 2, ya que los insumos y el backlog inicial fueron consolidados previamente.

---

## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Impulsores (Drivers)

### Objetivo de la Iteración
> Diseñar las estructuras y módulos internos del backend de Trotamundos para soportar las funcionalidades primarias de gestión de itinerarios, ingesta de reservas e integración con proveedores, garantizando la ingesta asincrónica en $5\text{ min}$, el tiempo de respuesta web en $800\text{ ms}$, la resiliencia aislada ante fallas de APIs de terceros, la modificabilidad para nuevos transportes ($10\text{ días-persona}$) y la protección del motor transaccional frente a la carga analítica (degradación $\le 5\%$).

### Impulsores Seleccionados (Drivers)

#### Funcionalidades Primarias
* **US-04 a US-06:** Ingesta e importación automática de reservas desde correos electrónicos.
* **US-11 / US-12:** Sincronización e integración con proveedores externos (aerolíneas, hoteles, transporte).
* **US-16 / US-17:** Consulta, creación y actualización del itinerario unificado del viajero.
* **US-30 / US-31:** Consulta de métricas y reportes de viajes por parte de agencias.

#### Atributos de Calidad Primarios
* **QAS-01 (Performance / Ingesta):** Detección y actualización de reservas en itinerarios en $\le 5\text{ min}$.
* **QAS-02 (Performance / Latencia Web):** Respuesta del panel de itinerarios del viajero en navegador web en $\le 800\text{ ms}$.
* **QAS-04 (Performance / Aislamiento Analítico):** Consultas analíticas pesadas con degradación del motor transaccional (OLTP) $\le 5\%$.
* **QAS-07 (Availability / Resiliencia a Terceros):** Aislamiento de caídas o errores de proveedores externos, mostrando últimos datos conocidos y retomas sin interrumpir el servicio.
* **QAS-20 (Modifiability / Extensibilidad):** Soportar un nuevo medio de transporte vía interfaz estándar con $0$ cambios en el núcleo y esfuerzo $\le 10\text{ días-persona}$.

---

## Paso 3: Elegir los Elementos del Sistema a Refinar

A partir de la arquitectura base establecida en la Iteración 1 (Monolito Modular), se seleccionan los siguientes elementos internos del backend para su descomposición y refinamiento:

1. **Módulo Central de Itinerarios (`ItineraryModuleOLTP` Core)**
2. **Trabajador de Ingesta Asincrónica (`WorkerIngestion`)**
3. **Módulo Administrador de Adaptadores (`AdaptersProviderManager`)**
4. **Módulo de Analítica y Reportería (`AnalyticsModuleOLAP`)**

---

## Paso 4: Elegir Conceptos de Diseño — Análisis de Pros, Contras y Trade-offs

### Tabla 4.1: Evaluación de Conceptos de Diseño, Tácticas y Patrones

| Ámbito / Impulsores | Conceptos / Patrón / Táctica Evaluada | Pros (Ventajas) | Contras (Desventajas) | Impulsores Impactados |
| :--- | :--- | :--- | :--- | :--- |
| **Ingesta & Latencia Web** | **Opción Elegida:** Procesamiento Asincrónico con Cola de Eventos (*Message Queue*) + Táctica *Manage Event Rate* | **✓ Performance Web (QAS-02):** Respuesta HTTP $< 800\text{ ms}$ al desacoplar la recepción del correo/webhook del hilo principal web.<br>**✓ Ingesta Concurrente (QAS-01):** Los Workers procesan mensajes en segundo plano dentro de la ventana de $5\text{ min}$. | ❌ Introduce consistencia eventual temporal ($5\text{ min}$) entre la recepción del mail y su visibilidad en la interfaz.<br>❌ Requiere administrar colas de mensajes y manejar fallas de procesamiento (*Dead Letter Queue*). | **QAS-01** (Ingesta)<br>**QAS-02** (Web) |
| | *Opción Rechazada:* Procesamiento Sincrónico (*Request-Response* directo) | **✓** Simplicidad de implementación inicial sin middleware adicional.<br>**✓** Consistencia inmediata de datos en pantalla. | ❌ Inviable para QAS-02: bloquea el hilo HTTP por varios segundos esperando respuesta de servidores IMAP/APIs externas.<br>❌ Riesgo de caídas en cascada si un tercero responde lento o no está disponible. | **Violación grave** de QAS-02 y QAS-07 |
| **Resiliencia & Extensibilidad** | **Opción Elegida:** Patrón Adaptador (*Adapter/Plugin*) + Tácticas *Circuit Breaker* y *Retry* con *Exponential Backoff* | **✓ Modificabilidad (QAS-20):** Sumar un nuevo transporte se limita a implementar la interfaz `ITransportAdapter` en $10\text{ d-p}$ sin alterar el core.<br>**✓ Disponibilidad (QAS-07):** El *Circuit Breaker* corta solicitudes salientes a APIs caídas, sirviendo datos en caché (*stale data*) sin degradar el servidor. | ❌ Exige definir y mantener contratos estrictos de interfaz (*Spec-driven contracts*).<br>❌ Sobrecarga de código al gestionar estados del cortocircuito (*Closed*, *Open*, *Half-Open*). | **QAS-20** (Modifiability)<br>**QAS-07** (Availability) |
| | *Opción Rechazada:* Integración Rígida (Llamadas directas a APIs externas sin capa intermedia) | **✓** Rapidez de codificación inicial.<br>**✓** Sin capas intermedias de abstracción ni traducción. | ❌ Cualquier cambio en la API externa rompe el código del negocio.<br>❌ Agregar un medio de transporte requiere semanas de refactorización ($> 10\text{ d-p}$).<br>❌ Una caída del proveedor agota los hilos de red y tira el servidor. | **Violación** de QAS-20 y QAS-07 |
| **Aislamiento Analítico** | **Opción Elegida:** Separación de Repositorios (CQRS / Read Replica) + Táctica *Maintain Multiple Copies of Data* | **✓ Protección Transaccional (QAS-04):** Redirige consultas SQL pesadas de agencias a la réplica `DB_OLAP`, garantizando una degradación del motor OLTP $\le 5\%$.<br>**✓** Permite diseñar esquemas desnormalizados optimizados para reportes. | ❌ Replicación asíncrona introduce un ligero desfase de actualización en milisegundos entre OLTP y OLAP.<br>❌ Incrementa los costos de infraestructura de almacenamiento. | **QAS-04** (Aislamiento) |
| | *Opción Rechazada:* Consultas Analíticas sobre la BD Transaccional Principal (`DB_OLTP`) | **✓** Cero costo adicional de almacenamiento.<br>**✓** Consistencia inmediata sin desfase de replicación. | ❌ Los bloqueos de tablas y consumo de CPU/IO por reportes masivos degradan el rendimiento de los viajeros activos por encima del $5\%$. | **Violación** de QAS-04 |

---

### Tabla 4.2: Matriz de Trade-offs y Decisiones Arquitectónicas Finales

| Área de Decisión | Decisión Arquitectónica Adoptada | Atributos Beneficiados (+) | Atributos/Factores Sacrificados (-) | Estrategia de Mitigación del Trade-off |
| :--- | :--- | :--- | :--- | :--- |
| **1. Arquitectura de Ingesta de Reservas** | Procesamiento Asincrónico por Colas detrás del API Gateway | **+ Performance Web (QAS-02):** Latencia HTTP $< 800\text{ ms}$.<br>**+ Performance Ingesta (QAS-01):** Procesamiento garantizado en $5\text{ min}$. | **- Consistencia Inmediata:** La información de la reserva no aparece en pantalla de forma instantánea. | La interfaz web muestra un estado "Procesando reserva" y utiliza notificaciones asíncronas o polling optimizado para actualizar el itinerario cuando el worker finaliza. |
| **2. Integración con Proveedores** | Patrón Adaptador + *Circuit Breaker* + *Retry* | **+ Modificabilidad (QAS-20):** Incorporación de nuevos transportes en $10\text{ d-p}$.<br>**+ Resiliencia (QAS-07):** Aislamiento total ante caídas de terceros. | **- Complejidad de Código:** Mayor número de clases, interfaces y gestión de estados de circuito (*Closed/Open*). | Utilizar librerías maduras de resiliencia (ej. Resilience4j) e interfaces fuertelmente tipadas en la capa de integración. |
| **3. Procesamiento de Reportes** | Réplica de Lectura Dedicada (`DB_OLAP`) vía Replicación Asíncrona | **+ Aislamiento Transaccional (QAS-04):** Degradación OLTP $\le 5\%$.<br>**+ Performance Analítica:** Consultas de agregación optimizadas. | **- Costo & Desfase:** Duplicación de almacenamiento y latencia de replicación ($< 1\text{ s}$). | La replicación asíncrona nativa de PostgreSQL garantiza latencias de replicación $< 1\text{ segundo}$, imperceptibles para reportes analíticos de agencias. |

---

## Paso 5: Instanciar Elementos Arquitectónicos, Asignar Responsabilidades y Definir Interfaces

| Elemento Instanciado | Tipo / Capa | Responsabilidades Asignadas | Tácticas e Interfaces Expuestas |
| :--- | :--- | :--- | :--- |
| **`Controllers`** *(de It. 1)* | Límite / Gateway | Enrutamiento de peticiones HTTP, validación de API Key y *Rate Limiting*. | REST / HTTPS (OpenAPI v3). |
| **`ItineraryModule`** | Módulo Core (OLTP) | Gestión del ciclo de vida de itinerarios (crear, modificar, consultar) y persistencia transaccional. | Transacciones ACID. Interfaz interna Java/REST hacia controladores. |
| **`WorkerIngestion`** | Worker Asíncrono | Escucha de Webhooks/IMAP de correos, parseo de reservas y encolado en segundo plano. | *Manage Event Rate*, suscripción asíncrona a Cola de Mensajes interna. |
| **`AdaptersProviderManager`** | Capa de Integración | Aislamiento y traducción de protocolos de proveedores de transporte/hoteles. | Patrón *Adapter*, *Circuit Breaker*, *Retry with Exponential Backoff* (`ITransportAdapter`). |
| **`AnalyticsModule`** | Módulo OLAP | Procesamiento y generación de reportes consolidados para agencias sobre réplica dedicada. | *Maintain Multiple Copies of Data*, interfaz JDBC de solo lectura sobre `DB_OLAP`. |
| **`DB_OLTP` & `DB_OLAP`** | Almacenamiento | `DB_OLTP` (Base de datos principal transaccional) y `DB_OLAP` (Réplica de lectura desnormalizada). | Replicación asíncrona de BD, aislamiento de transacciones. |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones de Diseño

### 1. Diagrama de Componentes y Conectores (C&C) — Iteración 2
*(El diagrama conceptual de componentes y conectores se gestiona en un artefacto externo independiente).*

#### Leyenda Explícita del Diagrama C&C
* **Componentes Ejecutables / Módulos:** Bloques principales del sistema (`Controllers`, `ItineraryModule`, `WorkerIngestion`, etc.).
* **Almacenes de Datos:** Instancias de persistencia (`DB_OLTP`, `DB_OLAP`).
* **Invocaciones Síncronas Directas:** Comunicación directa vía HTTPS / REST o llamadas internas de métodos.
* **Flujos Asincrónicos / Replicación:** Procesos en segundo plano vía colas, webhooks o replicación de base de datos.

### 2. Registro de Decisión Arquitectónica
*(Consulte el documento independiente `adr_02_decisiones_modulos_internos.md` para ver el detalle completo en formato MADR).*

---

## Paso 7: Analizar el Diseño Actual y Revisar el Tablero Design Kanban

### Cobertura Acumulada de Impulsores

| ID Impulsor | Descripción / Categoría | Estado de Cobertura | Justificación del Análisis |
| :---: | :--- | :---: | :--- |
| **US-01..03** | Requerimiento Funcional | **Completely Addressed** | Resuelto en Iteración 1 (Autenticación y Cuentas). |
| **US-04..06** | Requerimiento Funcional | **Completely Addressed** | Resuelto mediante `WorkerIngestion` asincrónico. |
| **US-11/12** | Requerimiento Funcional | **Completely Addressed** | Resuelto vía `AdaptersProviderManager`. |
| **US-16/17** | Requerimiento Funcional | **Completely Addressed** | Resuelto mediante el módulo core `ItineraryModule`. |
| **CON-01** | Restricción | **Completely Addressed** | Resuelto en Iteración 1 (API Key & *Rate Limiting*). |
| **QAS-01** | Performance (Ingesta) | **Completely Addressed** | Ingesta asincrónica procesada en cola en $\le 5\text{ min}$. |
| **QAS-02** | Performance (Web) | **Completely Addressed** | Lecturas locales optimizadas que responden en $< 800\text{ ms}$. |
| **QAS-04** | Performance (Analítica) | **Completely Addressed** | Réplica de lectura `DB_OLAP` aislada (degradación $\le 5\%$). |
| **QAS-07** | Availability (Terceros) | **Completely Addressed** | *Circuit Breaker* y *Retry* que aíslan fallas externas. |
| **QAS-20** | Modifiability (Transportes) | **Completely Addressed** | Patrón *Adapter* con contrato `ITransportAdapter` ($10\text{ d-p}$). |
| **QAS-03 / QAS-05** | Availability (Failover / Uptime) | **Partially Addressed** | Se definió la estructura base; la infraestructura redundante se abordará en la Iteración 3. |
| **QAS-06** | Availability (Infraestructura) | **Partially Addressed** | Reservado para la configuración de conmutación en la Iteración 3. |
| **QAS-23** | Deployability / CI-CD | **Not Yet Addressed** | Reservado para la automatización de despliegue en la Iteración 4. |

---

## Hoja de Ruta para las Iteraciones Restantes (Plan de 4 Iteraciones)

1. **Iteración 1 (Completada):** Estructura base del sistema (Monolito Modular, API Gateway, Autenticación y Cuentas).
2. **Iteración 2 (Completada - Actual):** Estructuras internas para la funcionalidad primaria, ingesta asincrónica, adaptadores de integración y aislamiento analítico.
3. **Iteración 3 (Siguiente):** *Reliability, Availability & Scalability* — Configuración de redundancia de infraestructura, conmutación automática (*failover* en $30\text{ s}$) y escalado del almacenamiento.
4. **Iteración 4 (Final):** *Development & Operations (Deployability)* — Pipeline de CI/CD, contenerización y scripts de infraestructura como código.