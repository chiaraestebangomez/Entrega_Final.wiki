#  ADR-01: Selección del Estilo Arquitectónico Base (Monolito Modular)

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 1

> **Nota de numeración histórica:** en este ADR, `CON-02` significa "acceso multiplataforma" y `CON-03` "restricción presupuestaria/tiempo". En el Paso 1 de la Iteración 1 (fuente de verdad) `CON-02` es **heterogeneidad de fuentes**, `CON-03` es **compatibilidad con interfaces externas** y la simplicidad se deriva de `CON-03`/`CON-01`. Del mismo modo, `QAS-xx` equivale a `QA-xx`. Se conserva la redacción original por trazabilidad, pero la numeración de `Home.md` y `Restricciones.md` prevalece.
> **Nota de implementación:** la ingesta asíncrona se materializó con un **outbox persistente** en PostgreSQL (`itinerary.ingestion_events`), no con colas en memoria; los esquemas funcionales son `auth`, `itinerary` y `analytics`; además existen `platform` (control de migraciones) y `recommendation` (Iteración 5). El balanceador de carga es diseño objetivo de la Iteración 3, no parte del prototipo.

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
Para el diseño inicial (*Greenfield*) de la plataforma **Trotamundos**, se requiere definir la estructura arquitectónica de nivel superior que organice los subdominios funcionales del sistema (Cuentas `US-01..03`, Ingesta `US-04..06`, Integración con Proveedores `US-11/12`, Itinerarios `US-16/17` y Analítica `US-30/31`). 

El sistema debe ofrecer servicio tanto para navegadores **Web** como para **aplicaciones móviles nativas** (`CON-02`), bajo una restricción presupuestaria y de tiempo propia de una startup que exige minimizar la complejidad técnica y operativa inicial para acelerar la entrega del prototipo (`CON-03`), manteniendo la capacidad de evolucionar hacia los escenarios de rendimiento, resiliencia y alta disponibilidad (`QAS-01`, `QAS-02`, `QAS-04`, `QAS-05`).

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Restricción Presupuestaria y de Tiempo (`CON-03`)**: Favorecer baja complejidad operativa y desarrollo rápido del prototipo.
* **Acceso Multiplataforma (`CON-02`)**: Interfaz unificada para clientes Web y Móviles.
* **Mantenibilidad y Modificabilidad**: Organizar el código en límites de subdominio claros y desacoplados.
* **Evolucionabilidad Futura**: Permitir la migración progresiva a arquitecturas distribuidas si la escala lo exige sin reescribir el sistema.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Monolito Modular (SELECCIONADO)**
Sistema empaquetado y desplegado como un **único ejecutable o contenedor**, pero organizado internamente en capas estipuladas y módulos fuertemente encapsulados y desacoplados por subdominio (`AuthModule`, `ItineraryModule`, `WorkerIngestion`, `AdaptersProvider`, `AnalyticsModule`).
* **Ventajas (Pros)**:
  *  **Máxima velocidad de desarrollo y despliegue inicial**: Minimiza la complejidad técnica y evita la sobrecarga de infraestructura distribuida (`CON-03`).
  *  **Mantenibilidad y modularidad**: Aislamiento claro de código entre subdominios.
  *  **Base de código unificada**: Facilidad para realizar pruebas globales e integración continua.
  *  **Evolucionabilidad**: Permite extraer módulos específicos a microservicios independientes en el futuro mediante el patrón Higuera Estranguladora (*Strangler Fig*).
* **Desventajas (Contras)**:
  *  **Escalamiento Global**: Para escalar un componente individual se debe replicar toda la unidad ejecutable.
  *  Requiere estricta disciplina en el código para no violar los límites entre módulos.

#### **Opción B: Microservicios con Arquitectura Orientada a Eventos / EDA (RECHAZADO)**
Descomposición prematura en múltiples servicios autónomos con bases de datos independientes por servicio, comunicados de forma asincrónica mediante un bus de eventos (ej. Kafka).
* **Ventajas (Pros)**:
  * • Escalabilidad elástica e independiente por servicio ante picos de carga.
  * • Aislamiento total de fallas entre servicios en tiempo de ejecución (`QAS-04`, `QAS-05`).
* **Desventajas (Contras)**:
  *  **Alta complejidad técnica y operativa**: Requiere orquestadores, trazabilidad distribuida y gestión de consistencia eventual (`CON-03`).
  *  En etapas iniciales de un proyecto, reduce drásticamente la productividad del equipo sin ofrecer retorno de inversión inmediato.

#### **Opción C: Arquitectura Orientada a Servicios / SOA Tradicional con ESB (RECHAZADO)**
Servicios corporativos desacoplados cuyas interacciones y transformaciones de datos son orquestadas centralmente por un Bus de Servicios Empresariales (ESB).
* **Ventajas (Pros)**:
  * • Simplifica la transformación y ruteo de formatos heterogéneos de correos y proveedores externos.
  * • Gobierno centralizado de integraciones.
* **Desventajas (Contras)**:
  *  El ESB representa un **punto único de falla** y un cuello de botella que perjudica la disponibilidad (`QAS-05`).
  *  Alto acoplamiento en el bus de integración y elevada complejidad de mantenimiento.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Monolito Modular**.

En las etapas iniciales de un sistema (*Greenfield*), la sobrecarga de infraestructura de los microservicios reduce la productividad del equipo sin ofrecer un retorno de inversión inmediato. El Monolito Modular permite acotar el alcance, desarrollar rápidamente el prototipo y cumplir con los escenarios de calidad aplicando tácticas internas de desacoplamiento (ingesta asincrónica para `QAS-01`, aislamiento de datos analíticos para `QAS-04` y patrón *Circuit Breaker* en adaptadores para `QAS-07`), manteniendo además la puerta abierta a una transición suave mediante el patrón *Strangler Fig* si el volumen de tráfico futuro lo justifica.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Mantiene costos operativos mínimos y alta velocidad de iteración en la fase inicial del proyecto (`CON-03`).
* **Consecuencia Positiva**: Las llamadas entre módulos se ejecutan en memoria local, evitando la latencia de red de las arquitecturas distribuidas (`QAS-02`).
* **Consecuencia Negativa (Riesgo de Acoplamiento)**: Riesgo de degradación de las fronteras entre módulos por malas prácticas de desarrollo.
  * *Mitigación*: Se establece la segregación lógica de esquemas de base de datos independientes por módulo (`auth`, `itinerary`, `analytics` en la migración real, más `platform` y `recommendation`; `auth_schema`/`itinerary_schema` en la redacción original) y se evitan los *JOINs* SQL cruzados entre esquemas; queda una subconsulta puntual de `itinerary.trip_shares` a `auth.users` para resolver al invitado.
* **Consecuencia Negativa (Escalado de Unidad Completa)**: Replicación de todo el contenedor al escalar.
  * *Mitigación*: Se diseñará el monolito con nodos sin estado (*stateless*) detrás de un balanceador de carga para permitir escalado horizontal simple.