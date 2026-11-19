# Trotamundos — Arquitectura del Sistema

Bienvenido a la documentación de arquitectura de **Trotamundos**, la plataforma de gestión de itinerarios de viajes y analítica para agencias. Este espacio centraliza el diseño arquitectónico del sistema basado en el método **ADD**.

---

## Drivers

Accedé a la documentación detallada de los factores que guían las decisiones de diseño del sistema:

* **[Escenarios de Calidad (QAS)](https://github.com/chiaraestebangomez/Entrega_Final/wiki/QA)**: Definición de los requerimientos no funcionales clave del sistema. Escenarios detallados en formato estímulo-respuesta (QA-01 a QA-23).
* **[Restricciones](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Restricciones)**: Limitaciones técnicas y de negocio
* **[User Stories (US)](https://github.com/chiaraestebangomez/Entrega_Final/wiki/User-Stories)**: Requerimientos funcionales primarios de la plataforma.
* **[Árbol de Utilidad](https://github.com/chiaraestebangomez/Entrega_Final/wiki/%C3%81rbol-de-Utilidad)**: Árbol de utilidad

---

## Iteraciones de Diseño (Método ADD)

El diseño de la arquitectura se documenta de forma incremental siguiendo las iteraciones del Método ADD:

| Iteración | Alcance y Objetivo | Estado | Documento |
| :---: | :--- | :---: | :---: |
| **Iteración 1** | Estructura arquitectónica general, estilo base y delimitación del sistema. | 🟢 Completado | [Ver Iteración 1](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-1) |
| **Iteración 2** | Módulos internos, ingesta asincrónica, adaptadores de terceros y aislamiento OLAP. | 🟢 Completado | [Ver Iteración 2](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-2) |
| **Iteración 3** | Redundancia de infraestructura, alta disponibilidad y conmutación (*failover*). | 🟢 Completado | [Ver Iteración 3](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-3) |
| **Iteración 4** | Despliegue, pipeline CI/CD e infraestructura como código (IaC). | 🟢 Completado | [Ver Iteración 4](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-4) |
| **Iteración 5** | Sistema de Recomendación. | 🟢 Completado | [Ver Iteración 5](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-5) |

---
