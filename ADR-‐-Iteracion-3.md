

# ADR-3

> **Nota de alcance:** las tres decisiones de este ADR describen la **topología objetivo de producción**, no el prototipo entregado. El `docker-compose.yml` levanta un único Postgres, un único Redis y una única instancia de la API: no hay Patroni, DCS, standby, réplica semi-síncrona, CDN, balanceador, auto-scaling ni sharding efectivo (`PoolFor` existe pero ningún repositorio lo usa). Las cifras (≤ 30 s, RPO=0, 99,988 %, FCP ≤ 1,4 s, 15 M cuentas, picos 10×) son objetivos de diseño, no mediciones. Además, `CON-01` en el Paso 1 de la Iteración 1 significa cuotas/API key y volumen (15 M cuentas / 2 M usuarios activos semanales); el sharding es una forma propuesta de atender ese volumen, no la definición de la restricción.

---

#  ADR-3.1: Conmutación Automática por Falla y Alta Disponibilidad con Patroni Orchestrator

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 3 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
Para garantizar la continuidad operativa de la plataforma de itinerarios y reservas, se requiere definir la topología y estrategia de resiliencia del clúster de base de datos principal (`DB_OLTP`).

El sistema debe cumplir con dos requisitos de disponibilidad y resiliencia sumamente exigentes:
1. **Alta Disponibilidad Global (`QA-05`)**: Garantizar un tiempo de actividad continuo sin puntos únicos de falla.
2. **Conmutación por Falla en Tiempo Mínimo (`QA-06`)**: Ante un fallo del servidor principal de base de datos, el sistema debe realizar una conmutación automática (*Failover*) en $\le 30\text{ segundos}$ con un objetivo de punto de recuperación $\text{RPO} = 0$ (cero reservas confirmadas perdidas).

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Conmutación Automática por Falla (`QA-06`)**: *Failover* en $\le 30\text{ s}$ con $\text{RPO}=0$ mediante replicación semi-síncrona.
* **Alta Disponibilidad Global (`QA-05`)**:  $\le 5\text{ min/mes}$ de inactividad no planificada, eliminando puntos únicos de falla en la capa de datos.
* **Integridad Transaccional**: Garantizar que ninguna confirmación de viaje se pierda durante la transición de nodos.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Redundancia Pasiva Warm Spare con Patroni (SELECCIONADO)**
Clúster de PostgreSQL en configuración primario/secundario con replicación *streaming* semi-síncrona ($\text{RPO}=0$), monitoreado y gestionado por el orquestador de alta disponibilidad **Patroni**.
* **Ventajas (Pros)**:
  *  **Conmutación en Tiempo (`QA-06`)**: Patroni detecta la caída del primario y promociona el nodo *Standby* a nuevo *Master* en $\le 30\text{ s}$.
  *  **Integridad Total ($\text{RPO}=0$)**: La replicación semi-síncrona garantiza que las transacciones confirmadas estén guardadas en el secundario antes de responder `200 OK`.
  *  **Disponibilidad ≤ 5 min/mes (≈ 99.988%) (QA-05) : Elimina el nodo único de falla en la capa de almacenamiento transaccional.
* **Desventajas (Contras)**:
  *  Costo adicional de infraestructura por mantener servidores de reserva (*Warm Spare*) inactivos para procesamiento directo de escrituras principales.

#### **Opción B: Redundancia Activa Multimaestro Sin Orquestación (RECHAZADO)**
Clúster de base de datos con múltiples nodos de escritura activos ejecutándose simultáneamente sin orquestación centralizada.
* **Ventajas (Pros)**:
  * • Aprovechamiento al $100\%$ de la capacidad de cómputo de todos los nodos del clúster de datos en todo momento.
* **Desventajas (Contras)**:
  *  **Riesgo de Corrupción de Datos**: Alta complejidad operativa y presencia de colisiones o conflictos en transacciones concurrentes sobre los mismos itinerarios.

#### **Opción C: Servidor Único Sin Replicación (RECHAZADO)**
Servidor de base de datos único de gran capacidad (*Scale-Up*) sin nodos de respaldo ni mecanismo de replicación.
* **Ventajas (Pros)**:
  * • Simplicidad total de administración sin entornos distribuidos ni sincronizaciones de red.
* **Desventajas (Contras)**:
  *  **Violación Estricta de `QA-05` y `QA-06`**: Cualquier fallo de hardware provoca caídas prolongadas (*Downtime*) y pérdida irrecuperable de transacciones confirmadas.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Redundancia Pasiva Warm Spare con Patroni**.

La combinación de replicación semi-síncrona nativa de PostgreSQL supervisada por **Patroni** (con DCS etcd/Consul) es la arquitectura elegida para aspirar a conmutar el rol de primario en menos de 30 segundos (`QA-06`) sin arriesgar la integridad transaccional ($\text{RPO}=0$). El nuevo endpoint de BD se publica en el DCS y lo aplica un proxy de conexiones (HAProxy/pgBouncer/VIP), no Patroni ni el balanceador HTTP; con eso se aspira al acuerdo de ≤ 5 min/mes de inactividad no planificada (≈ 99,988 % de disponibilidad, `QA-05`). **Nada de esto está desplegado ni medido en el prototipo.**


---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Mantenimiento de la continuidad del negocio y protección completa de las reservas ante fallos catastróficos de hardware (`QA-05`, `QA-06`).
* **Consecuencia Negativa (Recursos Inactivos en Standby)**: El nodo secundario consume recursos a la espera de un evento de conmutación.
  * *Mitigación*: Se habilita el nodo *Standby* para la atención de consultas de lectura que no requieran consistencia estricta en tiempo real.

---

#  ADR-3.2: Distribución en la Capa de Borde con CDN Cloudflare para Rendimiento Móvil

* **Estatus**: **Aceptado (Accepted)**
* **Origen de Decisión**: Iteración 3 

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
La plataforma Trotamundos es accedida masivamente desde dispositivos móviles y navegadores web (`CON-02`), requiriendo la entrega eficiente de recursos estáticos (imágenes de destinos, scripts, componentes de interfaz y mapas).

Se debe cumplir con el escenario de rendimiento móvil **`QA-03`**: El tiempo de carga inicial (*First Contentful Paint* - FCP) en aplicaciones móviles sobre redes celulares debe ser de como máximo $\le 1.4\text{ segundos}$.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Rendimiento Móvil (`QA-03`)**: Carga inicial *First Contentful Paint* (FCP) $\le 1.4\text{ s}$.
* **Reducción de Latencia de Red**: Servir contenido estático desde nodos geográficamente cercanos al usuario final (*Edge Tier*).
* **Protección del Servidor de Origen**: Descargar las peticiones estáticas de la infraestructura backend principal.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Capa de Borde con CDN Cloudflare (SELECCIONADO)**
Almacenamiento en caché de activos estáticos, optimización de imágenes y terminación TLS en la red de borde (*Edge Layer*) mediante la CDN de Cloudflare.
* **Ventajas (Pros)**:
  *  **Rendimiento Móvil (`QA-03`)**: FCP $\le 1.4\text{ s}$ gracias a la cercanía geográfica de los nodos *Edge* y al almacenamiento en caché.
  *  **Descongestionamiento del Origen**: Absorbe hasta el $80\%$ del tráfico de activos estáticos, protegiendo los servidores de aplicación.
* **Desventajas (Contras)**:
  *  Costo del servicio de CDN y necesidad de configurar reglas claras de purga e invalidación de caché.

#### **Opción B: Servidor de Origen Directo sin CDN (RECHAZADO)**
Entrega de todos los recursos estáticos y dinámicos directamente desde los servidores de aplicación de origen ubicados tras el balanceador de carga (`ALB`).
* **Ventajas (Pros)**:
  * • Arquitectura más simple sin capas intermedias de red ni proveedores externos de CDN.
* **Desventajas (Contras)**:
  *  **Incapaz de cumplir `QA-03`**: Servir recursos gráficos y estáticos desde una única región de origen genera alta latencia de red en clientes móviles ($FCP > 1.4\text{ s}$).

#### **Opción C: Descarga Local de Activos en Dispositivo Móvil (RECHAZADO)**
Incluir todos los componentes visuales, iconos e imágenes dentro del paquete instalador de la aplicación móvil.
* **Ventajas (Pros)**:
  * • Elimina las peticiones de red para cargar la interfaz gráfica básica.
* **Desventajas (Contras)**:
  *  Incrementa drásticamente el tamaño del ejecutable instalador de la app y dificulta la actualización dinámica de imágenes promocionales o componentes visuales.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Capa de Borde con CDN Cloudflare**.

Utilizar una red de distribución de contenido (CDN) en la capa de borde es la estrategia elegida para intentar cumplir $FCP \le 1.4\text{ s}$ en el cliente web/móvil (`QA-03`), resolviendo TLS en el borde y entregando activos desde el nodo *Edge* más cercano. **El prototipo no despliega CDN ni *cache busting* por hash**: sirve la SPA embebida con `Cache-Control: no-cache`, y el FCP no está medido.

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Experiencia de usuario móvil fluida y acelerada, reduciendo significativamente el consumo de ancho de banda en la infraestructura central (`QA-03`).
* **Consecuencia Negativa (Inconsistencia de Caché)**: Posible despliegue de activos desactualizados si la invalidación no se sincroniza correctamente.
  * *Mitigación*: Implementación de nombres de archivo con hash de contenido (*Cache Busting* / Versionado de archivos estáticos) para forzar la actualización inmediata en la CDN ante nuevos despliegues.

---

#  ADR-3.3: Escalabilidad Horizontal y Hash Sharding en PostgreSQL por `usuario_id`

* **Estatus**: **Aceptado (Accepted)**
* **Fecha**: 2026-10-28
* **Decisores**: Equipo de Arquitectura de Software
* **Origen de Decisión**: Iteración 3 — Paso 4 (Tabla 3.4.1c: Evaluación de Alternativas para Escalabilidad de Almacenamiento y Cuentas)

---

### 1. Contexto y Planteamiento del Problema (*Context & Problem Statement*)
El sistema está proyectado para dar soporte a un volumen de **15 millones de cuentas de usuario** y absorber picos de tráfico de hasta **$10\text{x}$** en temporadas de alta demanda de viajes.

Se deben cumplir dos requerimientos clave de escalabilidad y diseño:
1. **Restricción de Particionado (`CON-01`)**: Uso de la técnica de fragmentación por hash (*Hash Sharding*) en PostgreSQL sobre la clave `usuario_id`.
2. **Escalabilidad de Carga (`QA-08`)**: Capacidad de escalar de forma elástica tanto el almacenamiento como la capa de cómputo ante picos de demanda masivos.

---

### 2. Impulsores de la Decisión (*Decision Drivers*)
* **Cumplimiento de Restricción (`CON-01`)**: Particionado por hash en PostgreSQL usando `usuario_id`.
* **Escalabilidad para 15M de Cuentas (`QA-08`)**: Distribución equilibrada de escrituras, lecturas e índices entre nodos de datos.
* **Cómputo Backend Sin Estado**: Nodos de aplicación *Stateless* apoyados en Redis para permitir auto-escalado horizontal.

---

### 3. Opciones Consideradas (*Considered Options*)

#### **Opción A: Hash Sharding por `usuario_id` + Nodos Backend Stateless (SELECCIONADO)**
Distribución horizontal de las tablas principales de la base de datos PostgreSQL mediante *Hash Sharding* utilizando la clave `usuario_id`, complementado con nodos backend sin estado (*Stateless*) que almacenan sesiones en Redis.
* **Ventajas (Pros)**:
  *  **Escalabilidad de Cuentas (`CON-01`, `QA-08`)**: Distribución uniforme de escrituras para los 15M de usuarios, evitando cuellos de botella en un solo disco.
  *  **Soporte a Picos de $10\text{x}$ (`QA-08`)**: Permite multiplicar las instancias backend sin estado detrás del balanceador `ALB` de forma elástica.
* **Desventajas (Contras)**:
  *  Mayor complejidad técnica al ejecutar consultas globales o reportes cruzados que no incluyan la clave de partición (`usuario_id`).

#### **Opción B: Escalado Vertical (Scale-Up) de Servidor Único de Base de Datos (RECHAZADO)**
Aumentar indefinidamente los recursos de hardware (CPU, RAM, almacenamiento NVMe) en un único servidor monolítico de base de datos.
* **Ventajas (Pros)**:
  * • Operación sencilla que no requiere diseñar esquemas de particionado ni resolver consultas distribuidas.
* **Desventajas (Contras)**:
  *  **Inviable para `CON-01` y `QA-08`**: Alcanza un techo físico de hardware y genera contención de I/O insostenible ante picos de tráfico de $10\text{x}$.

#### **Opción C: Particionado Vertical por Tablas o Módulos (RECHAZADO)**
Separar la base de datos asignando tablas completas o módulos enteros a servidores de datos independientes (ej. Tabla `usuarios` en un nodo, `itinerarios` en otro).
* **Ventajas (Pros)**:
  * • Aisla módulos lógicos en nodos de almacenamiento dedicados.
* **Desventajas (Contras)**:
  *  Genera desbalance severo de carga, ya que el módulo de itinerarios concentra la abrumadora mayoría de operaciones respecto a otros módulos.

---

### 4. Resultado y Justificación de la Decisión (*Decision Outcome & Rationale*)

Se selecciona la **Opción A: Hash Sharding por `usuario_id` + Nodos Backend Stateless**.

El particionado horizontal por hash en `usuario_id` es la estrategia propuesta para atender el volumen de 15 M cuentas de `CON-01` y distribuir escrituras e índices (`QA-08`), combinada con nodos backend *stateless* que delegan refresh tokens, denylist JWT y rate limiting al Redis compartido. **En el prototipo sólo existe la función `Shards.PoolFor(userID)` y la configuración `DATABASE_SHARDS`; ningún repositorio enruta por usuario, no hay múltiples shards ni réplicas de la API, y los picos 10× no están medidos.**

---

### 5. Consecuencias y Mitigaciones (*Consequences & Mitigations*)

* **Consecuencia Positiva**: Capacidad de almacenamiento y procesamiento elástica y casi ilimitada orientada al identificador del viajero (`CON-01`, `QA-08`).
* **Consecuencia Negativa (Consultas Cross-Shard)**: Las consultas analíticas que no filtren por `usuario_id` requieren escanear todos los *shards*.
  * *Mitigación (diseño)*: Todas las consultas analíticas globales agregadas se redirigirían a la réplica de lectura dedicada `DB_OLAP` (CQRS) diseñada en la Iteración 2. **En el prototipo `OLAP_DATABASE_URL` apunta al mismo Postgres (shard 0 por defecto) y el aislamiento es sólo un pool de solo lectura, no una réplica física.**