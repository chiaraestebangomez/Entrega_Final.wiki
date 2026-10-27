# Iteración 1 del Método ADD (Attribute-Driven Design)

---

## Paso 1: Revisión de Insumos de Entrada

En este paso de preparación se consolida y revisa el inventario de insumos (*Design Backlog*) inicial, categorizando los requerimientos funcionales primarios y los escenarios de atributos de calidad.

### 1. Propósito del Diseño
> **Objetivo Greenfield:** Diseño inicial de la arquitectura de referencia para un sistema desde cero correspondiente a la plataforma **Trotamundos**, con foco en acotar el alcance y asegurar la viabilidad técnica del prototipo dentro del cronograma.

### 2. Requerimientos Funcionales Primarios
* **US-01 a US-03:** Registro, inicio de sesión y aislamiento seguro de cuentas de viajeros.
* **US-04 a US-06:** Ingesta e importación automática de reservas desde correo electrónico mediante procesamiento asincrónico.
* **US-11 / US-12:** Sincronización e integración con APIs externas de proveedores (aerolíneas, hoteles, agencias).
* **US-16 / US-17:** Gestión y visualización del itinerario consolidado de viajes.
* **US-30 / US-31:** Módulo de reportes y analítica de reservas para agencias de viajes.

### 3. Escenarios de Atributos de Calidad Primarios (QAS)
* **QAS-01 (A, A) — Frescura e Ingesta:** Las reservas recibidas por correo deben reflejarse en el itinerario del usuario en un tiempo $\le 5$ minutos.
* **QAS-03 (A, A) — Aislamiento Analítico:** Las consultas analíticas masivas de agencias se ejecutan sin degradar el tiempo de respuesta del entorno transaccional ($< 500\text{ ms}$).
* **QAS-04 (A, A) — Resiliencia a Terceros:** Ante fallas o latencia en las APIs de proveedores externos, el sistema continúa operando de forma degradada sin bloquear el núcleo.
* **QAS-05 (A, A) — Alta Disponibilidad:** Acuerdo de nivel de servicio (SLA) global con inactividad no planificada $\le 5$ minutos por mes ($\sim 99.988\%$ de disponibilidad).
* **QAS-08 (A, A) — Seguridad y Delegación:** Lectura de correos de confirmación mediante OAuth 2.0 / OpenID Connect sin almacenar contraseñas ni el contenido íntegro del correo.

---

## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Impulsores (Drivers)

### Objetivo de la Iteración
Establecer la **Estructura Arquitectónica General** (Estilo Arquitectónico y Arquitectura de Referencia) para Trotamundos, seleccionando una alternativa que satisfaga los requerimientos clave garantizando la máxima productividad de desarrollo, simplicidad de implementación y facilidad de gestión.

### Impulsores Seleccionados (Drivers)
* **Atributos de Calidad Críticos:** QAS-01 (Frescura e ingesta $\le 5\text{ min}$), QAS-03 (Aislamiento analítico vs. transaccional), QAS-04 (Resiliencia a terceros) y QAS-05 (Alta disponibilidad).
* **Requerimientos Funcionales Primarios:** Ingesta automática de correos (US-04 a US-06), integraciones con proveedores (US-11/US-12), gestión de itinerarios (US-16/US-17) y analítica para agencias (US-30/US-31).

---

## Paso 3: Elegir Uno o Más Elementos del Sistema para Refinar

Al tratarse de la primera iteración en un sistema construido desde cero (*greenfield*), el elemento seleccionado para descomponer y refinar es el **Sistema Trotamundos en su totalidad** (representado por su diagrama de contexto).

---

## Paso 4: Elegir Uno o Más Conceptos de Diseño que Satisfagan los Impulsores

Para definir la estructura general del sistema, se evalúan tres estilos arquitectónicos analizando sus pros y contras frente a los impulsores seleccionados:

| Estilo Arquitectónico Evaluado | Descripción Estructural | Ventajas (Pros) respecto a los Impulsores | Desventajas (Contras) respecto a los Impulsores |
| :--- | :--- | :--- | :--- |
| **Opción A: Monolito Modular** *(SELECCIONADO)* | Sistema empaquetado y desplegado como un único ejecutable o contenedor, pero organizado internamente en capas estipuladas y módulos fuertemente encapsulados por subdominio. | **✓ Máxima velocidad de desarrollo y despliegue inicial:** minimiza la complejidad técnica y evita la sobrecarga de infraestructura distribuida.<br>**✓ Mantenibilidad y modularidad:** aislamiento claro de código entre Cuentas, Ingesta e Itinerarios.<br>**✓ Base de código unificada:** facilidades para pruebas globales e integración continua.<br>**✓ Evolucionabilidad:** permite migrar módulos específicos a microservicios a futuro mediante el patrón Higuera Estranguladora (*Strangler Fig*) si la escala lo exige. | ❌ **Escalamiento global:** para escalar un componente se replica toda la unidad ejecutable.<br>❌ Requiere estricta disciplina en el código para no violar los límites entre módulos. |
| **Opción B: Microservicios con Arquitectura Orientada a Eventos (EDA)** | Descomposición en múltiples servicios autónomos con bases de datos independientes, comunicados de forma asincrónica mediante un bus de eventos (ej. Kafka). | **✓ Escalabilidad elástica e independiente** por microservicio ante picos de carga.<br>**✓ Aislamiento total de fallas** entre servicios en tiempo de ejecución (QAS-04, QAS-05). | ❌ **Alta complejidad técnica y operativa:** requiere orquestadores, trazabilidad distribuida y gestión de consistencia eventual.<br>❌ En proyectos con baja complejidad inicial, reduce drásticamente la productividad del equipo. |
| **Opción C: Arquitectura Orientada a Servicios (SOA Tradicional con ESB)** | Servicios corporativos desacoplados cuyas interacciones y transformaciones de datos son orquestadas centralmente por un Bus de Servicios Empresariales (ESB). | **✓ Simplifica la transformación y ruteo** de formatos heterogéneos de correos y proveedores externos.<br>**✓ Gobierno centralizado** de integraciones. | ❌ **El ESB representa un punto único de falla** y un cuello de botella que perjudica la disponibilidad (QAS-05).<br>❌ Alto acoplamiento en el bus de integración y elevada complejidad de mantenimiento. |

### Justificación de la Selección
Se prioriza y selecciona la **Opción A: Monolito Modular**. En las etapas iniciales de un sistema, la sobrecarga de infraestructura de los microservicios reduce la productividad del equipo sin ofrecer un retorno de inversión inmediato. El Monolito Modular permite acotar el alcance, desarrollar rápidamente el prototipo y cumplir con los escenarios de calidad aplicando las siguientes tácticas internas:

* **Ingesta Asincrónica (QAS-01):** Procesamiento en segundo plano (*Background Workers* / Cola de Tareas en Memoria) dentro del mismo ejecutable.
* **Aislamiento Analítico (QAS-03):** Segregación lógica de datos (CQRS a nivel de base de datos), ejecutando las consultas analíticas pesadas sobre una réplica de lectura o esquema separado.
* **Resiliencia a Terceros (QAS-04):** Implementación del patrón Corta-circuitos (*Circuit Breaker*) y reintentos en memoria dentro del módulo de adaptadores externos.

---

## Paso 5: Instanciar Elementos Arquitectónicos, Asignar Responsabilidades y Definir Interfaces

Se instancian los módulos y capas internas del Monolito Modular, asignando responsabilidades con alta cohesión y bajo acoplamiento:

| Elemento Instanciado | Capa / Tipo de Elemento | Responsabilidades Asignadas | Tácticas e Interfaces |
| :--- | :--- | :--- | :--- |
| **Clientes Web y Móviles** | Cliente Externo | Interfaces de usuario para navegadores Web y aplicaciones móviles nativas. | REST / HTTPS (OpenAPI v3) hacia el backend. |
| **Controladores API / Capa de Controladores** | Capa de Presentación | Punto de entrada único de la aplicación. Autentica tokens JWT, aplica límite de tasa de solicitudes (*Rate Limiting*) y rutea solicitudes a los módulos de dominio. | **Tácticas:** Validación de Entradas, Restricción de Acceso.<br>Expone API REST / JSON. |
| **Módulo de Autenticación y Cuentas** | Módulo de Dominio | Registro de viajeros, autenticación, gestión de perfiles y aislamiento de datos de usuario (US-01/02/03). | Servicios de aplicación locales; invoca persistencia ACID. |
| **Trabajador de Ingesta de Correos** | Procesador Asincrónico | Conexión OAuth 2.0 a casillas de correo (QAS-08), lectura y procesamiento de correos de confirmación en hilos secundarios. | **Tácticas:** Procesamiento Asincrónico, Cola de Tareas en Memoria (QAS-01). |
| **Adaptadores de Integración con Proveedores** | Módulo de Adaptadores | Adaptación de contratos y consumo de APIs de proveedores externos (aerolíneas, hoteles). | **Tácticas:** Corta-circuitos (*Circuit Breaker*), Tiempos de Espera (*Timeouts*) y Reintentos (QAS-04). |
| **Módulo Central de Itinerarios (OLTP)** | Módulo de Dominio | Consolidación del itinerario, validación de reglas de negocio y procesamiento de modificaciones manuales de viajes. | Transacciones relacionales sobre la base de datos principal. |
| **Módulo de Analítica (OLAP)** | Módulo de Dominio | Generación de reportes de comportamiento de viaje e informes para agencias (US-30/31). | **Tácticas:** Aislamiento de Carga de Trabajo (ejecuta consultas sobre réplica de lectura) (QAS-03). |
| **Base de Datos Relacional (OLTP/OLAP)** | Infraestructura de Datos | Almacenamiento relacional persistente organizado en esquemas separados para procesamiento transaccional (OLTP) y analítica (OLAP). | Conexión JDBC / ORM con aislamiento de transacciones. |

---

## Paso 6: Bosquejar Vistas y Registrar Decisiones de Diseño

### 1. Diagrama de Componentes y Conectores (C&C) — Monolito Modular
<img width="2612" height="1106" alt="mermaid-drawing (5)" src="https://github.com/user-attachments/assets/85cc8922-9e97-4490-8e6e-f1f5e955ef9a" />


### 2. Registro de Decisión Arquitectónica
*(Consulte el documento independiente `adr_01_monolito_modular.md` para ver el detalle completo en formato MADR).*

---

## Paso 7: Analizar el Diseño Actual y Revisar el Objetivo de la Iteración

Se evalúa la cobertura de los impulsores (*drivers*) al finalizar la iteración y se actualiza el estado del Tablero Kanban de Diseño:

| ID de Impulsor | Descripción | Estado de Cobertura | Justificación del Análisis |
| :---: | :--- | :---: | :--- |
| **QAS-01** | Ingesta asincrónica $\le 5\text{ min}$ | **Completamente Abordado** | Se resuelve mediante trabajadores en segundo plano (*Background Workers*) en hilos secundarios dentro del monolito. |
| **QAS-03** | Aislamiento analítico | **Parcialmente Abordado** | El módulo de analítica consulta un esquema o réplica separada; se detallará el modelo de datos en iteraciones posteriores. |
| **QAS-04** | Resiliencia a proveedores | **Parcialmente Abordado** | Se aísla el módulo de adaptadores con tácticas de corta-circuitos (*Circuit Breaker*); resta detallar los parámetros de reintentos. |
| **QAS-05** | Alta disponibilidad | **Parcialmente Abordado** | Se establece la estructura base del monolito; se abordará el despliegue redundante en iteraciones posteriores. |