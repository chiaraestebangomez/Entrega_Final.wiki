## ADR-5.1 · Estrategia híbrida de generación y refinamiento de recomendaciones

- **Estado:** Aceptado

- **Contexto:**

  El sistema debe incorporar recomendaciones personalizadas basadas en el historial y las preferencias del viajero, garantizando un tiempo de respuesta de hasta 800 ms (`QA-24`), sin degradar el rendimiento de las operaciones existentes (`QA-02`). Además, debe permitir que el viajero indique interés, descarte recomendaciones o ajuste parámetros, incorporando ese feedback al proceso de mejora del modelo (`QA-25`).

  Se requiere mantener la solución dentro del monolito modular y reutilizar la infraestructura existente, evitando agregar complejidad operativa (`CON-03`).

- **Decisión:**

  Se adopta una estrategia híbrida dentro del `RecommendationModule`, compuesta por:

  - **Modelo global por lotes:** se entrena periódicamente sobre `DB_OLAP`, utilizando datos anonimizados.
  - **Pool de candidatos y snapshot:** se publican en Redis para evitar cálculos costosos durante las solicitudes.
  - **Re-ranking por solicitud:** `RecommendationService` prioriza los candidatos utilizando el historial y las preferencias del usuario autenticado.
  - **Feedback en dos velocidades:**
    - Inmediata: los ajustes y descartes actualizan la lista de recomendaciones del viajero.
    - Diferida: las señales anonimizadas se incorporan al siguiente entrenamiento del modelo.

  Si Redis o el motor de recomendación no están disponibles, el módulo responde sin recomendaciones, manteniendo operativo el resto del panel.

- **Alternativas consideradas:**

  - **Opción A:** Modelo global por lotes + re-ranking por solicitud + feedback en dos velocidades. Seleccionada.
  - **Opción B:** Microservicio independiente de ML con almacenamiento de características e inferencia en línea. Rechazada por introducir infraestructura adicional y aumentar la complejidad operativa.
  - **Opción C:** Cálculo sincrónico por solicitud sobre OLTP y entrenamiento con historiales identificados. Rechazada por comprometer el rendimiento y la privacidad.

- **Consecuencias:**

  - Se cumple el objetivo de respuesta de `QA-24` mediante lecturas desde Redis y re-ranking liviano.
  - Se preserva el aislamiento de la carga analítica (`QA-04`).
  - Se protege la privacidad mediante el entrenamiento con datos anonimizados (`QA-19`).
  - Se incorpora el esquema *human-in-the-loop* de `QA-25`.
  - Se reutilizan Redis y `DB_OLAP`, sin incorporar infraestructura nueva.
  - La precisión y frescura del modelo dependen de la periodicidad del entrenamiento por lotes.

---

## ADR-5.2 · Motor propio de recomendaciones basado en la agencia favorita

- **Estado:** Aceptado

- **Contexto:**

  El sistema debe generar recomendaciones personalizadas de alojamiento, transporte y rutas, respetando la agencia favorita seleccionada por el viajero (`US-23..27`). Cada recomendación debe identificar la agencia que la propone y permitir que el viajero pueda interactuar con ella mediante solicitudes de información o contacto (`US-28`, `US-29`).

  La solución debe mantener la independencia del núcleo del sistema respecto de las agencias externas y reutilizar los mecanismos de integración existentes (`QA-07`, `QA-20`).

- **Decisión:**

  Se implementa un motor propio de recomendaciones dentro de `RecommendationModule`, que filtra y prioriza los candidatos según el catálogo de la agencia favorita del viajero.

  La integración se realiza mediante una nueva interfaz `IAgencyAdapter`, incorporada a `AdaptersProvider` (Iteración 2).

  El adaptador es responsable de:

  - Consultar el catálogo de la agencia favorita.
  - Obtener alternativas de alojamiento, transporte y rutas.
  - Identificar la agencia de origen de cada recomendación.
  - Enviar solicitudes de información o contacto a la agencia.
  - Reutilizar el Circuit Breaker y el último catálogo disponible en caché ante fallas externas.

  El cambio de agencia favorita modifica el filtro de recomendaciones, sin requerir un nuevo entrenamiento del modelo.

- **Alternativas consideradas:**

  - **Opción A:** Motor propio que filtra y prioriza el catálogo de la agencia favorita mediante `IAgencyAdapter`. Seleccionada.
  - **Opción B:** Recomendaciones provistas íntegramente por la agencia. Rechazada porque elimina la capacidad de análisis del historial y el refinamiento mediante feedback.
  - **Opción C:** Motor propio que recomienda sobre todos los proveedores, sin considerar la agencia favorita. Rechazada porque contradice los requerimientos de selección de agencia y trazabilidad del origen de las recomendaciones.

- **Consecuencias:**

  - Se cumplen los requerimientos `US-23..29`.
  - Cada recomendación identifica la agencia que la propone.
  - El viajero puede cambiar su agencia favorita sin reentrenar el modelo.
  - Se reutiliza la infraestructura de adaptadores y Circuit Breaker de la Iteración 2.
  - Se facilita la incorporación de nuevas agencias mediante la interfaz `IAgencyAdapter`.
  - La calidad y variedad de las recomendaciones quedan condicionadas por el catálogo disponible de la agencia favorita.
  - Ante fallas de una agencia, se puede recurrir al último catálogo almacenado en caché.