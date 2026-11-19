# Trotamundos — Arquitectura del Sistema

Bienvenido a la documentación de arquitectura de **Trotamundos**, la plataforma de gestión de itinerarios de viajes y analítica para agencias. Este espacio centraliza el diseño arquitectónico del sistema basado en el método **ADD**.

---

## Drivers

Accedé a la documentación detallada de los factores que guían las decisiones de diseño del sistema:

* **[Escenarios de Calidad (QA)](https://github.com/chiaraestebangomez/Entrega_Final/wiki/QA)**: Definición de los requerimientos no funcionales clave del sistema. Escenarios detallados en formato estímulo-respuesta (QA-01 a QA-25).
* **[Restricciones](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Restricciones)**: Limitaciones técnicas y de negocio
* **[User Stories (US)](https://github.com/chiaraestebangomez/Entrega_Final/wiki/User-Stories)**: Requerimientos funcionales primarios de la plataforma.
* **[Árbol de Utilidad](https://github.com/chiaraestebangomez/Entrega_Final/wiki/%C3%81rbol-de-Utilidad)**: Árbol de utilidad

---

## Iteraciones de Diseño (Método ADD)

El diseño de la arquitectura se documenta de forma incremental siguiendo las iteraciones del Método ADD:

> **Cómo leer el estado:** las cinco iteraciones están **decididas y documentadas** (diseño completado). La columna "Prototipo" indica cuánto de esa decisión está realmente implementado y verificado en el entregable; "objetivo" significa decisión de arquitectura futura, no funcionalidad disponible hoy.

| Iteración | Alcance y Objetivo | Diseño | Prototipo | Documento |
| :---: | :--- | :---: | :---: | :---: |
| **Iteración 1** | Estructura arquitectónica general, estilo base y delimitación del sistema. | 🟢 Completado | 🟢 Implementado (monolito modular, outbox, esquemas separados); SLA y HA quedan como objetivo. | [Ver Iteración 1](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-1) |
| **Iteración 2** | Módulos internos, ingesta asincrónica, adaptadores de terceros y aislamiento OLAP. | 🟢 Completado | 🟡 Parcial: adaptadores mock, breaker y outbox reales; sin réplica OLAP física ni llamadas externas. | [Ver Iteración 2](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-2) |
| **Iteración 3** | Redundancia de infraestructura, alta disponibilidad y conmutación (*failover*). | 🟢 Completado | 🔴 Objetivo: no hay Patroni, ALB, CDN, standby, réplica ni auto-scaling en el compose. | [Ver Iteración 3](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-3) |
| **Iteración 4** | Autenticación JWT, denylist de revocación, aislamiento por usuario y contratos Spec-Driven (OpenAPI/AsyncAPI). | 🟢 Completado | 🟢 Implementado (JWT RS256, denylist `jti`, refresh rotation, RBAC, specs con test de paridad); OAuth externo sigue siendo objetivo. | [Ver Iteración 4](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-4) |
| **Iteración 5** | Sistema de Recomendación. | 🟢 Completado | 🟡 Parcial: señales seudonimizadas, caché Redis, feedback y sharing en código; el batch entrena un modelo heurístico de afinidades (no un modelo de ML externo), sin métricas de calidad medidas. | [Ver Iteración 5](https://github.com/chiaraestebangomez/Entrega_Final/wiki/Iteraci%C3%B3n-5) |

---

## Nota de alcance de drivers

Los **drivers obligatorios** son los insumos del **Paso 1 de la Iteración 1**: `CON-01` (cuotas/API Key **y** volumen nominal de 15 M cuentas / 2 M usuarios activos semanales), `CON-02` (heterogeneidad de fuentes), `CON-03` (compatibilidad con interfaces externas), `CON-06` (Spec-Driven), los US y los QA listados allí. Las iteraciones 2 a 5 **refinan esos mismos drivers**; no introducen drivers nuevos excluyentes. La numeración `CON-02` = multiplataforma y `CON-03` = simplicidad que aparece en ADRs posteriores es una **numeración histórica**; se mantiene el significado del Paso 1 como fuente de verdad.

Los escenarios se identifican con el prefijo `QA` en `QA.md` (`QA-01` a `QA-25`). Donde el material de trabajo usa `QAS-xx`, debe leerse como el mismo `QA-xx`.

Por eso, `CON-04` (acceso multiplataforma/BFF) y `CON-05` (OAuth/OIDC) se tratan como **refinamientos de acceso y privacidad**, no como requisitos excluyentes del prototipo: el backend expone una única REST/HTTPS consumida por la SPA embebida, con adaptadores mock para correo y proveedores. De la Iteración 3, **Patroni + DCS, ALB/NGINX, CDN, réplica standby con RPO=0, clúster Redis, auto-scaling 10× y sharding múltiple son topología objetivo de producción**; el `docker-compose.yml` del prototipo levanta un solo Postgres, un solo Redis y una sola instancia de la API, sin replicación, balanceador ni CDN. `DATABASE_SHARDS`/`PoolFor` admiten varios shards pero ningún repositorio los usa. De la Iteración 2, la **réplica OLAP física con replicación < 1 s también es objetivo**: en el prototipo `OLAP_DATABASE_URL` apunta al mismo Postgres y el aislamiento es un pool de solo lectura.

---
