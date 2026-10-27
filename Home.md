# 🗺️ Trotamundos — Arquitectura del Sistema

Bienvenido a la documentación de arquitectura de **Trotamundos**, la plataforma de gestión de itinerarios de viajes y analítica para agencias. Este espacio centraliza el diseño arquitectónico del sistema basado en el método **ADD 3.0 (Attribute-Driven Design)**.

---

## 🛠️ Iteraciones de Diseño (Método ADD)

El diseño de la arquitectura se documenta de forma incremental siguiendo las iteraciones del Método ADD:

| Iteración | Alcance y Objetivo | Estado | Documento |
| :---: | :--- | :---: | :---: |
| **Iteración 1** | Estructura arquitectónica general, estilo base y delimitación del sistema. | 🟢 Completado | [Ver Iteración 1](./iteracion_1_add.md) |
| **Iteración 2** | Módulos internos, ingesta asincrónica, adaptadores de terceros y aislamiento OLAP. | 🟢 Completado | [Ver Iteración 2](./iteracion_2_add.md) |
| **Iteración 3** | Redundancia de infraestructura, alta disponibilidad y conmutación (*failover*). | 🟡 En Planeación | *Próximamente* |
| **Iteración 4** | Despliegue, pipeline CI/CD e infraestructura como código (IaC). | ⚪ Pendiente | *Próximamente* |

---

## 📑 Registros de Decisiones Arquitectónicas (ADRs)

Historial de decisiones clave adoptadas según el formato **MADR**:

* 📄 **[ADR-01: Selección del Estilo Monolítico Modular](./adr_01_monolito_modular.md)**  
  *Justificación de la elección de un monolito modular frente a microservicios y SOA para la fase inicial (greenfield).*
* 📄 **[ADR-02: Ingesta Asincrónica, Adaptadores con Circuit Breaker y Réplica OLAP](./adr_02_decisiones_modulos_internos.md)**  
  *Diseño detallado de la comunicación entre módulos internos, resiliencia ante terceros y segregación de bases de datos.*

---

## 🎨 Diagramas de Arquitectura (C&C)

> *Nota: Los diagramas Mermaid de componentes y conectores se mantienen centralizados en su propia sección para facilitar su mantenimiento.*

* 📊 **[Diagrama C&C — Iteración 1](./diagramas/cc_iteracion_1.md)**: Vista macro del monolito y frontera del sistema.
* 📊 **[Diagrama C&C — Iteración 2](./diagramas/cc_iteracion_2.md)**: Estructura interna de módulos, colas y réplica de base de datos.

---

