# ADR-01: Selección del Estilo Arquitectónico Base (Monolito Modular)

* **Estatus:** Aceptado (Accepted)   
* **Iteración:** 2
---

## 1. Contexto de la Decisión

Para el inicio del diseño arquitectónico (*Greenfield*) del sistema Trotamundos, se debe establecer la estructura arquitectónica de nivel superior que soporte los requerimientos funcionales primarios de gestión de cuentas y acceso (`US-01` a `US-03`).

El sistema debe ofrecer servicio tanto para navegadores Web como para aplicaciones móviles nativas (`CON-02`), soportando un crecimiento proyectado de 15 millones de cuentas de usuario y 2 millones de usuarios activos semanales (`QA-08`). Dado que se trata de un proyecto de startup en etapa inicial, existe una restricción presupuestaria y operativa estricta (`CON-03`) que exige maximizar la velocidad de desarrollo del prototipo y minimizar la complejidad de infraestructura inicial.

---

## 2. Opciones Consideradas

1. **Opción A: Monolito Modular [SELECCIONADO]**  
   Sistema empaquetado y desplegado como una única unidad ejecutable, pero organizado internamente en módulos fuertemente encapsulados y desacoplados por subdominio funcional (`AuthModule`, `ItineraryModule`, `AnalyticsModule`, etc.).

2. **Opción B: Microservicios con Arquitectura Orientada a Eventos (EDA) [RECHAZADO]**  
   Descomposición prematura en múltiples servicios autónomos desplegados independientemente con bases de datos separadas por microservicio.

3. **Opción C: Arquitectura Orientada a Servicios (SOA / Serverless) [RECHAZADO]**  
   Distribución de la lógica en funciones administradas (FaaS) o servicios orquestados por un bus centralizado.

---

## 3. Decisión Tomada

Se selecciona la **Opción A: Monolito Modular**.

### Justificación
En las etapas iniciales de una startup, la sobrecarga operativa y de red que introducen los microservicios reduce drásticamente la productividad del equipo sin ofrecer un retorno de inversión inmediato. El Monolito Modular permite:

* Desarrollar rápidamente la aplicación garantizando baja complejidad operativa (`CON-03`).
* Mantener una estricta cohesión y aislamiento entre módulos a nivel de código y datos.
* Habilitar la posibilidad de migrar módulos específicos a microservicios independientes en el futuro mediante el patrón *Strangler Fig* (Higuera Estranguladora) si la escala de tráfico o de equipo lo justifica.

---

## 4. Consecuencias

### Consecuencias Positivas
* **Alta Velocidad de Desarrollo y Despliegue:** Un único artefacto desplegable simplifica el entorno de ejecución, las pruebas de integración y el pipeline de entrega.
* **Bajo Costo Operativo:** Cumple con la restricción presupuestaria (`CON-03`) al evitar la necesidad de orquestadores complejos o trazabilidad distribuida en la primera etapa.
* **Evolucionabilidad:** Facilita la refactorización interna y establece fronteras claras para futuras extracciones de módulos.

### Consecuencias Negativas y Estrategias de Mitigación
* **Escalado Global de la Unidad:** Para escalar cualquier módulo en particular, se debe replicar la unidad ejecutable completa.
  * **Mitigación:** Se diseñará el monolito con nodos sin estado detrás de un balanceador de carga para permitir un auto-escalado horizontal simple y económico.
* **Riesgo de Acoplamiento Indebido:** Posible degradación del código si no se respetan las fronteras entre módulos.
  * **Mitigación:** Se establecerá un aislamiento de datos por esquemas independientes en la base de datos y se prohibirán los `JOIN`s cruzados entre módulos.