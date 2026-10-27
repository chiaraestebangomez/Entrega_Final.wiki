## Paso 2: Establecer el Objetivo de la Iteración Seleccionando Impulsores

- **Objetivo de la Iteración 3:** Diseñar la infraestructura física/virtual y las estrategias de almacenamiento de datos para garantizar la disponibilidad continua del servicio, la conmutación automática ante fallas de servidores y la capacidad de responder eficientemente a picos masivos de usuarios.
- **Drivers elegidos:**
  - **Escenarios de Atributos de Calidad Primarios:** QA-03, QA-05, QA-06, QA-08.
  - **Restricciones Técnicas:** CON-01.

---

## Paso 3: Elegir el Elemento del Sistema a Refinar

- **Elementos Seleccionados:** La infraestructura de despliegue, los nodos de aplicación, la capa de borde (CDN/ALB) y el clúster de base de datos PostgreSQL.

---

## Paso 4: Elegir Conceptos de Diseño — Evaluación de Alternativas

### Tabla 3.4.1: Evaluación de Conceptos de Infraestructura y Datos

| Concepto / Táctica Evaluada | Descripción Estructural | Ventajas respecto a los Drivers | Desventajas respecto a los Drivers|
| :--- | :--- | :--- | :--- |
| **Opción A: Redundancia Pasiva Warm Spare (Patroni) + CDN Cloudflare + Hash Sharding por `usuario_id` (SELECCIONADO)** | Topología distribuida con nodos backend *stateless* detrás de un balanceador de carga (ALB), caché de activos en la capa de borde (CDN Cloudflare), clúster PostgreSQL con conmutación automática por Patroni Orchestrator y particionado horizontal por `usuario_id`. | ✓ **Conmutación en Tiempo (QA-06):** Failover automático en $\le 30\text{ s}$ con $\text{RPO}=0$ mediante replicación semi-síncrona.<br/>✓ **Uptime Global (QA-05):** Disponibilidad del $99.9\%$ sin punto único de falla.<br/>✓ **Rendimiento Móvil (QA-03):** FCP $\le 1.4\text{ s}$ gracias al almacenamiento en caché en la capa de borde.<br/>✓ **Escalabilidad de Cuentas (CON-01, QA-08):** Distribución uniforme de escrituras para $15\text{M}$ de cuentas. | Costo de infraestructura por servidores en *standby* y complejidad en la ejecución de consultas globales que no incluyan la clave de particionado (*shard key*). |
| **Opción B: Redundancia Activa Multimaestro sobre Servidor Único sin CDN (RECHAZADO)** | Clúster de base de datos con múltiples nodos de escritura activos simultáneos sin capa de distribución en el borde. | - Aprovechamiento al $100\%$ de la capacidad de cómputo de todos los nodos en todo momento. | **Riesgo de Corrupción de Datos:** Alta complejidad y colisiones en transacciones concurrentes de itinerarios. Incapaz de cumplir **QA-03** al servir activos estáticos directamente desde el origen. |
| **Opción C: Escalado Vertical (Scale-Up) de Servidor Único sin Replicación (RECHAZADO)** | Incremento de CPU y Memoria en un único servidor de base de datos y aplicación sin nodos de respaldo. | - Simplicidad total de administración sin entornos distribuidos. | **Violación estricta de QA-05 y QA-06:** Cualquier fallo de hardware provoca caídas prolongadas (*Downtime*) y pérdida irrecuperable de datos. |

**Justificación de la Selección:**  
Se prioriza y selecciona la **Opción A**. La redundancia pasiva guiada por Patroni permite lograr la conmutación automática en menos de $30\text{ segundos}$ sin arriesgar la integridad de los datos transaccionales (**QA-06**), asegurando el $99.9\%$ de uptime anual (**QA-05**). La colocación de un CDN en la capa de borde asegura que la carga inicial en dispositivos móviles no supere los $1.4\text{ segundos}$ (**QA-03**), mientras que el Hash Sharding por `usuario_id` distribuye equilibradamente la carga de escrituras para los $15\text{ millones}$ de cuentas (**CON-01**, **QA-08**).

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
https://drive.google.com/file/d/1rXvhxNuKypnLvgKZ9cOY4Vq5nA7f4X4i/view?usp=drive_link

---

### 2. Diagrama de Secuencia UML (Vista Dinámica): Conmutación Automática por Falla (Failover & Replicación)
https://drive.google.com/file/d/1svfYWOFd7MIRDs0pAiLtakeEhCzmWiP0/view?usp=drive_link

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