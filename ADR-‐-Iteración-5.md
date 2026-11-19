# ADR-5

---

# ADR-5.1: Motor de Recomendación Híbrido con Modelo Global por Lotes, Re-ranking por Solicitud y Feedback en Dos Velocidades

- **Estatus**: **Aceptado (Accepted)**
- **Origen de Decisión**: Iteración 5

> **Nota de numeración:** en este ADR `CON-03` se usa con su sentido **histórico** de simplicidad operativa; el `CON-03` canónico del Paso 1 es compatibilidad con interfaces externas. Ver `Home.md` y `Restricciones.md`.

---

### 1\. Contexto y Planteamiento del Problema (_Context & Problem Statement_)

El nuevo módulo de recomendación (`RecommendationModule`) debe generar recomendaciones personalizadas de alojamiento, transporte y rutas a partir del historial y las preferencias del viajero (`US-23..28`, `US-37`). Además, debe permitir que el viajero manifieste interés, descarte propuestas o ajuste parámetros para refinar progresivamente los resultados mediante un esquema _human-in-the-loop_.

La solución debe integrarse dentro del monolito modular existente, reutilizando la infraestructura de las iteraciones anteriores y cumpliendo los siguientes atributos de calidad:

1. **Tiempo de Respuesta (****`QA-24`****)**: La sección de recomendaciones debe responder en un tiempo $\le 800\text{ ms}$.
2. **Aislamiento Analítico (****`QA-04`****)**: El procesamiento y entrenamiento analítico no debe degradar el rendimiento de las operaciones transaccionales existentes.
3. **Privacidad de los Datos (****`QA-19`****)**: El entrenamiento del modelo global debe utilizar exclusivamente señales seudonimizadas (bucket hash estable del `user_id`, sin salt), sin trasladar identificadores directos a `analytics.reservation_facts`.
4. **Incorporación del Feedback (****`QA-25`****)**: Las interacciones del viajero deben actualizar la lista de recomendaciones en $\le 1\text{ s}$ y las señales deben incorporarse al modelo en $\le 24\text{ h}$.
5. **Disponibilidad del Panel (****`QA-02`****)**: Objetivo: si el motor o la caché fallan, responder sin recomendaciones sin afectar el resto del panel. En el prototipo el `Service` de recomendación degrada a lista vacía ante un fallo de caché, pero el proceso exige Redis para arrancar y las rutas autenticadas responden `503 revocation_unavailable` si la denylist falla.
6. **Simplicidad Operativa (****`CON-03`****)**: Evitar la incorporación de infraestructura o servicios independientes, reutilizando Redis y la réplica analítica existentes.

---

### 2\. Impulsores de la Decisión (_Decision Drivers_)

- **Rendimiento de Recomendaciones (****`QA-24`****)**: Obtener resultados personalizados en $\le 800\text{ ms}$, evitando consultas analíticas pesadas durante cada solicitud.
- **Refinamiento Inmediato (****`QA-25`****)**: Reflejar los cambios realizados por el viajero en la lista de recomendaciones en $\le 1\text{ s}$.
- **Aislamiento de Cargas (****`QA-04`****)**: Ejecutar el entrenamiento sobre `DB_OLAP`, evitando competir con las operaciones transaccionales de `DB_OLTP`.
- **Privacidad Analítica (****`QA-19`****)**: Entrenar el modelo global exclusivamente con señales seudonimizadas.
- **Disponibilidad y Resiliencia (****`QA-02`****)**: Objetivo de diseño; en el prototipo Redis es obligatorio para arrancar y para la denylist (`503` si falla).
- **Reutilización de Infraestructura (****`CON-03`****)**: Aprovechar Redis, `DB_OLAP` y los nodos stateless existentes.

---

### 3\. Opciones Consideradas (_Considered Options_)

#### **Opción A: Modelo Global por Lotes + Re-ranking por Solicitud + Feedback en Dos Velocidades (SELECCIONADO)**

Un job programado (`RecommendationBatchJob`) entrena un modelo heurístico de afinidades utilizando señales seudonimizadas provenientes de `DB_OLAP`. El resultado del entrenamiento, junto con un pool de candidatos, se publica en Redis como un _snapshot_ reutilizable.

Cuando el viajero solicita recomendaciones, `RecommendationService` consulta el snapshot y realiza un re-ranking liviano utilizando las preferencias y el historial del usuario autenticado (`usuario_id`). Los resultados se almacenan en Redis mediante una estrategia _cache-aside_ con TTL.

El feedback funciona en dos velocidades: los ajustes y descartes se reflejan inmediatamente mediante la actualización del ranking y la invalidación de la caché del usuario; las señales seudonimizadas se replican hacia `DB_OLAP` y se incorporan al siguiente entrenamiento del modelo global.

- **Ventajas (Pros)**:
  - **Rendimiento (****`QA-24`****)**: La lectura del snapshot desde Redis y el re-ranking liviano evitan cálculos costosos en la ruta crítica de las solicitudes.
  - **Aislamiento Analítico (****`QA-04`****)**: El entrenamiento se ejecuta sobre `DB_OLAP`, sin competir directamente con las operaciones transaccionales.
  - **Privacidad (****`QA-19`****)**: El modelo global se entrena con señales seudonimizadas. Los datos personales se consultan únicamente para el usuario autenticado.
  - **Human-in-the-loop (****`QA-25`****)**: El feedback actualiza inmediatamente las recomendaciones y contribuye al siguiente entrenamiento del modelo.
  - **Disponibilidad (****`QA-02`****)**: Objetivo de diseño: ante una falla del motor o de Redis el módulo puede responder sin recomendaciones; en el prototipo la caída de Redis afecta también a la autorización (`503`).
  - **Simplicidad Operativa (****`CON-03`****)**: Reutiliza Redis y la réplica analítica existente, sin introducir microservicios ni infraestructura adicional.
  - **Escalabilidad (****`QA-08`****)**: El snapshot del modelo es compartido y reconstruible, manteniendo los nodos de aplicación stateless.
- **Desventajas (Contras)**:
  - El modelo global no alcanza la precisión de un modelo entrenado individualmente para cada viajero.
  - La actualización de las afinidades globales depende de la frecuencia del job programado.
  - El job requiere un mecanismo de exclusión mutua mediante un lock distribuido en Redis para evitar ejecuciones simultáneas en distintos nodos.

#### **Opción B: Microservicio Independiente de Machine Learning con Inferencia en Línea (RECHAZADO)**

Implementar un servicio independiente encargado de almacenar características, entrenar modelos e inferir recomendaciones en tiempo real. El servicio tendría su propia infraestructura y almacenamiento de características.

- **Ventajas (Pros)**:
  - Permite escalar independientemente el componente de recomendación.
  - Ofrece mayor flexibilidad para implementar modelos complejos y entrenamientos incrementales.
  - Aísla físicamente el procesamiento de recomendaciones del monolito.
- **Desventajas (Contras)**:
  - **Violación de****`CON-03`**: Introduce nuevos servicios, infraestructura y costos operativos.
  - **Complejidad de Integración**: Requiere gestionar comunicaciones, disponibilidad y consistencia entre servicios.
  - **Privacidad (****`QA-19`****)**: Aumenta la superficie de exposición al trasladar información de usuarios a otro sistema.

#### **Opción C: Cálculo Sincrónico por Solicitud sobre la Base Transaccional (RECHAZADO)**

Cada solicitud de recomendaciones ejecuta consultas sobre el historial completo del viajero en `DB_OLTP`, calculando y ordenando los resultados en tiempo real. El entrenamiento también utiliza información identificada de los usuarios.

- **Ventajas (Pros)**:
  - Permite generar recomendaciones utilizando información actualizada en cada solicitud.
  - Evita mantener snapshots globales del modelo.
  - Presenta una implementación inicial relativamente directa.
- **Desventajas (Contras)**:
  - **Incumplimiento de****`QA-24`**: Las consultas y cálculos pesados pueden superar el límite de respuesta de $800\text{ ms}$.
  - **Degradación de****`QA-04`**: Incrementa la carga sobre la base transaccional y puede afectar las operaciones existentes.
  - **Privacidad (****`QA-19`****)**: El entrenamiento con información identificada contradice el requisito de anonimización del repositorio analítico.
  - **Disponibilidad (****`QA-02`****)**: Una sobrecarga en el procesamiento de recomendaciones puede afectar otros componentes del panel.

---

### 4\. Resultado y Justificación de la Decisión (_Decision Outcome & Rationale_)

Se selecciona la **Opción A: Modelo Global por Lotes + Re-ranking por Solicitud + Feedback en Dos Velocidades**.

Esta alternativa permite separar el procesamiento analítico costoso de las operaciones de consulta de recomendaciones. El entrenamiento se realiza fuera de la ruta crítica, utilizando la réplica analítica `DB_OLAP` con información anonimizada, mientras que las solicitudes individuales aprovechan snapshots almacenados en Redis y un re-ranking liviano basado en las preferencias e historial del viajero.

El mecanismo de feedback en dos velocidades satisface el enfoque _human-in-the-loop_: los cambios del viajero se reflejan inmediatamente, mientras que las señales anonimizadas contribuyen a mejorar el modelo global en el siguiente ciclo de entrenamiento.

Además, la solución reutiliza la infraestructura existente, evita incorporar nuevos servicios y permite aislar las fallas del recomendador para preservar la disponibilidad del resto del panel (`QA-02`). Por estas razones, representa el mejor equilibrio entre rendimiento, privacidad, disponibilidad y simplicidad operativa.

---

### 5\. Consecuencias y Mitigaciones (_Consequences & Mitigations_)

- **Consecuencia Positiva**: Las recomendaciones se generan mediante operaciones livianas y lecturas de caché, reduciendo el impacto sobre la base transaccional y permitiendo cumplir los objetivos de rendimiento (`QA-24`, `QA-04`).
- **Consecuencia Positiva**: El feedback del viajero se refleja inmediatamente y contribuye al entrenamiento futuro (`QA-25`).
- **Consecuencia Negativa (Frescura del Modelo)**: Las recomendaciones globales pueden no incorporar inmediatamente las últimas señales de todos los viajeros.
  - _Mitigación_: Se mantiene el re-ranking individual por solicitud y se programa el entrenamiento global con una frecuencia máxima de 24 horas.
- **Consecuencia Negativa (Dependencia de Redis)**: Una caída de Redis puede impedir la recuperación del snapshot y de los resultados almacenados.
  - _Mitigación_: El `Service` de recomendación responde sin recomendaciones si falla la caché (verificado con `failingCache`). En el prototipo Redis también es obligatorio para arrancar y para la denylist de `jti`: las rutas autenticadas devuelven `503 revocation_unavailable`, por lo que el resto del panel **no** queda operativo.
- **Consecuencia Negativa (Ejecución Concurrente del Job)**: Varios nodos podrían intentar ejecutar simultáneamente el entrenamiento.
  - _Mitigación_: Se utiliza un lock distribuido en Redis para garantizar una única ejecución del job a la vez.

---

# ADR-5.2: Motor Propio de Recomendaciones con Catálogo de la Agencia Favorita mediante el Patrón Adaptador

- **Estatus**: **Aceptado (Accepted)**
- **Origen de Decisión**: Iteración 5

---

### 1\. Contexto y Planteamiento del Problema (_Context & Problem Statement_)

El sistema debe proporcionar recomendaciones personalizadas de alojamiento, transporte y rutas, respetando la agencia favorita seleccionada por el viajero (`US-23..27`). Cada recomendación debe identificar claramente a la agencia que la propone y permitir que el viajero interactúe posteriormente con ella (`US-28..29`).

El módulo de recomendación debe combinar la capacidad de análisis propia de Trotamundos con los catálogos y servicios ofrecidos por las agencias externas, sin generar un acoplamiento directo entre el núcleo del monolito y cada proveedor.

La solución debe satisfacer los siguientes atributos de calidad y restricciones:

1. **Resiliencia de Integraciones (****`QA-07`****)**: La indisponibilidad de una agencia externa no debe provocar fallas generales en el módulo de recomendación.
2. **Extensibilidad (****`QA-20`****)**: Permitir incorporar nuevas agencias mediante interfaces de integración, sin modificar la lógica central del sistema.
3. **Simplicidad Operativa (****`CON-03`****)**: Reutilizar la infraestructura de adaptadores y mecanismos de resiliencia existentes.
4. **Consistencia Funcional (****`US-23..29`****)**: Respetar la agencia favorita, identificar el origen de cada recomendación y permitir gestionar solicitudes de información y contacto.
5. **Mantenibilidad**: Evitar que el motor de recomendaciones dependa directamente de las particularidades técnicas de cada agencia.

---

### 2\. Impulsores de la Decisión (_Decision Drivers_)

- **Agencia Favorita (****`US-23..27`****)**: Filtrar y priorizar recomendaciones utilizando el catálogo correspondiente a la agencia seleccionada por el viajero.
- **Identificación del Origen (****`US-27`****)**: Cada recomendación debe incluir la agencia que la propone.
- **Interacción con Agencias (****`US-28..29`****)**: Permitir enviar solicitudes de información y contacto a través de la agencia correspondiente.
- **Resiliencia (****`QA-07`****)**: Reutilizar Circuit Breaker y mecanismos de caché para soportar fallas de proveedores externos.
- **Extensibilidad (****`QA-20`****)**: Incorporar nuevas agencias sin modificar el núcleo del sistema.
- **Baja Complejidad Operativa (****`CON-03`****)**: Evitar la incorporación de infraestructura o servicios adicionales.

---

### 3\. Opciones Consideradas (_Considered Options_)

#### **Opción A: Motor Propio que Filtra y Prioriza el Catálogo de la Agencia Favorita mediante IAgencyAdapter (SELECCIONADO)**

El sistema mantiene su propio motor de recomendaciones, encargado de analizar el historial y las preferencias del viajero para generar y ordenar propuestas. Los candidatos se obtienen del catálogo de la agencia favorita, consultada mediante una nueva interfaz `IAgencyAdapter`, incorporada dentro de `AdaptersProvider`.

Cada recomendación incluye la identificación de la agencia que la propone. Las solicitudes de información y contacto también se gestionan mediante el mismo adaptador, reutilizando los mecanismos de Circuit Breaker y caché existentes.

- **Ventajas (Pros)**:
  - **Cumplimiento Funcional (****`US-23..27`****)**: Respeta la agencia favorita y utiliza su catálogo como fuente de propuestas.
  - **Identificación del Origen (****`US-27`****)**: Cada recomendación informa explícitamente qué agencia la propone.
  - **Cambio de Agencia (****`US-25`****)**: Cambiar la agencia favorita modifica el origen de los candidatos sin necesidad de reentrenar el modelo global.
  - **Resiliencia (****`QA-07`****)**: Reutiliza Circuit Breaker y el último catálogo disponible en caché ante fallas de una agencia.
  - **Extensibilidad (****`QA-20`****)**: Permite incorporar nuevas agencias implementando `IAgencyAdapter`, sin modificar el núcleo del sistema.
  - **Interacción (****`US-28..29`****)**: Centraliza las solicitudes de información y contacto mediante el adaptador correspondiente.
  - **Simplicidad (****`CON-03`****)**: Extiende `AdaptersProvider`, evitando introducir nuevos servicios o infraestructura.
- **Desventajas (Contras)**:
  - Depende de que cada agencia proporcione un catálogo consultable mediante una interfaz compatible.
  - La variedad y calidad de las recomendaciones quedan limitadas por la información disponible en el catálogo de la agencia.
  - La integración de una nueva agencia requiere implementar y validar su correspondiente adaptador.

#### **Opción B: Recomendaciones Provistas Íntegramente por la Agencia Externa (RECHAZADO)**

Delegar completamente la generación y priorización de recomendaciones a la agencia favorita. Trotamundos actuaría únicamente como intermediario para mostrar las propuestas recibidas.

- **Ventajas (Pros)**:
  - Reduce la lógica de recomendación que debe implementar y mantener Trotamundos.
  - Aprovecha los algoritmos y criterios de priorización que ya utiliza cada agencia.
  - Simplifica inicialmente la integración del catálogo.
- **Desventajas (Contras)**:
  - **Incumplimiento Funcional (****`US-23..28`****)**: No permite aplicar de forma independiente el análisis del historial y las preferencias del viajero.
  - **Human-in-the-loop (****`QA-25`****)**: Reduce la capacidad de controlar y refinar las recomendaciones mediante el motor propio.
  - **Acoplamiento Externo (****`QA-07`****)**: La calidad y disponibilidad de las recomendaciones dependen completamente de la agencia.
  - **Extensibilidad (****`QA-20`****)**: Los criterios de recomendación quedan condicionados por las capacidades particulares de cada proveedor.

#### **Opción C: Motor Propio Independiente de la Agencia Favorita (RECHAZADO)**

Implementar un motor que genere recomendaciones utilizando todos los proveedores disponibles, sin considerar la agencia favorita del viajero como criterio de selección.

- **Ventajas (Pros)**:
  - Ofrece un universo más amplio de candidatos.
  - Reduce la dependencia del catálogo de una agencia específica.
  - Permite priorizar las propuestas exclusivamente según los criterios internos del motor.
- **Desventajas (Contras)**:
  - **Incumplimiento Funcional (****`US-23..27`****)**: Ignora la agencia favorita seleccionada por el viajero.
  - **Identificación del Origen (****`US-27`****)**: No respeta el criterio de utilizar la agencia favorita como fuente de recomendaciones.
  - **Interacción (****`US-28..29`****)**: Complica la derivación de solicitudes hacia la agencia correspondiente.
  - **Consistencia de Preferencias**: El comportamiento del motor no refleja la selección de agencia realizada por el usuario.

---

### 4\. Resultado y Justificación de la Decisión (_Decision Outcome & Rationale_)

Se selecciona la **Opción A: Motor Propio que Filtra y Prioriza el Catálogo de la Agencia Favorita mediante****`IAgencyAdapter`**.

Esta alternativa combina la capacidad de personalización y análisis del motor propio de Trotamundos con los catálogos y servicios proporcionados por las agencias externas. De esta manera, se satisfacen las historias de usuario relacionadas con la agencia favorita, la recepción de recomendaciones y la posterior interacción con los proveedores (`US-23..29`).

La incorporación de `IAgencyAdapter` dentro de `AdaptersProvider` permite mantener desacoplado el núcleo del sistema respecto de las particularidades de cada agencia. Además, la reutilización del Circuit Breaker y de la caché existente garantiza un comportamiento resiliente ante fallas externas (`QA-07`), mientras que la implementación de nuevos adaptadores permite extender el sistema sin modificar su lógica central (`QA-20`).

Por último, esta solución respeta la decisión arquitectónica de mantener el monolito modular y evita incorporar infraestructura adicional, cumpliendo con la restricción de simplicidad operativa (`CON-03`).

---

### 5\. Consecuencias y Mitigaciones (_Consequences & Mitigations_)

- **Consecuencia Positiva**: El motor mantiene el control sobre la personalización y priorización de las recomendaciones, respetando la agencia favorita del viajero (`US-23..27`).
- **Consecuencia Positiva**: La integración mediante adaptadores permite incorporar nuevas agencias sin modificar el núcleo del sistema (`QA-20`).
- **Consecuencia Positiva**: La reutilización de Circuit Breaker y caché permite mantener la funcionalidad ante fallas de proveedores externos (`QA-07`).
- **Consecuencia Negativa (Dependencia de Catálogos Externos)**: La calidad y variedad de las recomendaciones dependen de los datos proporcionados por cada agencia.
  - _Mitigación_: Se utiliza el último catálogo válido disponible en caché cuando una agencia no responde, identificando internamente su antigüedad para evitar utilizar información obsoleta indefinidamente.
- **Consecuencia Negativa (Diferencias entre Agencias)**: Cada proveedor puede exponer estructuras, formatos y capacidades diferentes.
  - _Mitigación_: `IAgencyAdapter` define un contrato común de integración y normalización de los datos antes de entregarlos al motor de recomendaciones.
- **Consecuencia Negativa (Disponibilidad del Proveedor)**: Una caída prolongada de una agencia puede limitar la generación de nuevas recomendaciones.
  - _Mitigación_: El Circuit Breaker evita solicitudes repetidas a proveedores indisponibles y permite continuar operando con el último catálogo válido disponible.