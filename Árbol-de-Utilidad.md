Este documento contiene el Árbol de Utilidad para el sistema **Trotamundos**, elaborado bajo los lineamientos del método **ATAM (Architecture Tradeoff Analysis Method)**. Su propósito es definir y priorizar los *Architectural Drivers* para guiar las iteraciones de diseño con **ADD**.

---

> **Escala de Priorización SEI:** `(Importancia para el Negocio, Dificultad Técnica según el Arquitecto)`  
> * **H** = High / Alto | **M** = Medium / Medio | **L** = Low / Bajo

```text
Utility
├── Performance
│   ├── Latencia de Sincronización y Actualización
│   │   └── QA-01: Proveedor externo genera cambio/cancelación o correo de reserva; sistema detecta cambio, actualiza la reserva y la muestra en el itinerario visible en ≤ 5 min. (H, M)
│   ├── Tiempo de Respuesta Web
│   │   └── QA-02: Viajero en navegador consulta su panel o detalle de viaje; backend de itinerarios devuelve la información en ≤ 800 ms. (H, M)
│   ├── Carga Inicial Móvil
│   │   └── QA-03: Viajero en la app móvil abre la app o panel de viajes; la app muestra el primer contenido útil (First Contentful Paint) en < 1.4 s. (M, M)
│   └── Aislamiento de Carga Analítica
│       └── QA-04: Equipo de datos ejecuta consulta analítica pesada sobre datos de viajes; repositorio analítico separado corre la consulta con degradación de QAS-01 y QAS-02 ≤ 5 %. (M, M)
|    └── Tiempo de Respuesta de Recomendaciones
│       └── QA-24: Viajero abre la sección de recomendaciones; el módulo de recomendación devuelve sugerencias personalizadas y etiquetadas  por agencia en ≤ 800 ms, sin degradar QAS-02. (M, M)

│
├── Disponibilidad
│   ├── Continuidad de Servicio Global
│   │   └── QA-05: Viajero en cualquier región del mundo intenta acceder al sistema; el sistema atiende la solicitud sin interrupción con ≤ 5 min/mes de inactividad no planificada. (H, H)
│   ├── Conmutación por Falla de Infraestructura
│   │   └── QA-06: Ocurre falla de infraestructura (nodo, zona o región); backend, BD y balanceador redirigen el tráfico a réplicas sanas sin intervención manual en ≤ 30 s y 0 reservas confirmadas perdidas. (H, H)
│   └── Resiliencia ante Fallas de Proveedores
│       └── QA-07: Proveedor externo o de correo deja de responder o responde con errores; conectores de integración aíslan la falla, muestran últimos datos conocidos, reintentan con espera creciente y retoman sincronización en ≤ 5 min tras su recuperación. (H, M)
│
├── Escalabilidad
│   ├── Carga Nominal y Pasiva Masiva
│   │   └── QA-08: 2 M de usuarios activos por semana (sobre 15 M de cuentas) consultan viajes y el sistema sondea correo; el sistema procesa todas las solicitudes con ≤ 0.1 % de fallos por capacidad y uso de recursos ≤ 70 % en picos. (H, H)
│   ├── Picos de Uso Programados
│   │   └── QA-09: Usuarios activos de dom-lun y jue-vie elevan solicitudes a ≈ 3x el promedio; el sistema escala capacidad de forma anticipada antes de la ventana manteniendo ≤ 0.1 % de solicitudes fallidas. (M, M)
│   └── Absorción de Disrupción Masiva
│       └── QA-10: Miles de viajeros afectados elevan tráfico/actualizaciones hasta ≈ 10x el promedio; el sistema escala automáticamente en ≤ 5 min y prioriza lecturas manteniendo QAS-01 (5 min) y QAS-02 (800 ms). (H, H)
│
├── Interoperabilidad
│   ├── Integración con Proveedores de Viaje
│   │   └── QA-11: Trotamundos consulta detalles o recibe actualización/cancelación por API estándar; el sistema interpreta el mensaje y lo convierte al modelo interno (100 % de mensajes válidos interpretados). (H, M)
│   ├── Integración Modular de Correo
│   │   └── QA-12: Trotamundos solicita correos nuevos de usuario autorizado; conector de correo lee correos mediante protocolo estándar permitiendo agregar un nuevo proveedor sin modificar el procesamiento de reservas. (H, M)
│   └── Exportación a Redes Sociales
│       └── QA-13: Viajero elige compartir itinerario en red social; módulo de compartición publica resumen por API de la red con 100 % de publicaciones sin localizadores ni datos personales. (M, L)
│
├── Seguridad
│   ├── Gestión Transparente y Cifrado de Credenciales
│   │   └── QA-14: Se otorga, usa o intenta usar acceso al correo del viajero; almacén de credenciales y conectores exigen consentimiento explícito, no guardan contraseñas y cifran tokens, garantizando 0 accesos no autorizados y revocación en ≤ 1 min. (H, H)
│   ├── Control de Acceso y Aislamiento entre Cuentas
│   │   └── QA-15: Usuario autenticado o atacante intenta consultar o modificar reservas/viajes de otro usuario; capa de acceso a datos y APIs bloquea y audita el 100 % de los accesos no autorizados. (H, M)
│   ├── Control de Acceso Granular en Itinerarios
│   │   └── QA-16: Persona no designada intenta abrir un itinerario compartido; módulo de compartición deniega el 100 % de accesos no designados con revocación efectiva en ≤ 1 min. (M, L)
│   ├── Deduplicación e Integridad Multi-Canal
│   │   └── QA-17: Llega una reserva que ya existe por una vía distinta; servicio de reservas la identifica por proveedor, localizador y fechas y la unifica en un solo registro con ≥ 99.9 % de repetidas unificadas y 0 duplicados visibles. (H, H)
│   ├── Prevalencia y Resolución de Conflictos
│   │   └── QA-18: Proveedor externo informa datos distintos o cancelación; servicio de reservas hace prevalecer el dato del proveedor, avisa qué cambió y conserva el 100 % de las cancelaciones en ≤ 5 min. (H, M)
│   └── Anonimización e Higiene de Datos Analíticos
│       └── QA-19: Equipo de datos accede a datos de viajes para análisis; repositorio analítico entrega solo datos anonimizados garantizando 0 datos personales identificables (PII). (H, M)
│
├── Modificabilidad 
│   ├── Extensibilidad Decoplada del Dominio
│   │   └── QA-20: Equipo de desarrollo/negocio solicita soportar nuevo medio de transporte; modelo de reservas y conectores agregan el nuevo tipo vía interfaz estándar con 0 modificaciones al núcleo y esfuerzo ≤ 10 días-persona. (M, L)
│   └── Trazabilidad de Decisiones de Diseño
│       └── QA-21: Evaluador o desarrollador revisa/modifica una decisión de diseño; rastrea el 100 % de las decisiones arquitectónicas desde su ADR vinculado hasta el componente y contrato que la implementan. (M, L)
    └── Localización y Despliegue Multi-Región
        └── QA-22: Equipo de operaciones habilita el servicio en una nueva región o idioma; despliega la región con sus datos e incorpora el idioma con 0 cambios en la lógica de negocio en ≤ 1 sprint. (M, M)


│
└── Usabilidad
    ├── Contextualización por Servicios de Ubicación
    │   └── QA-23: Viajero en la app móvil abre viaje en curso con GPS activo; app ofrece info contextual en ≤ 2 s tras obtener la ubicación, manteniendo el 100 % de las demás funciones disponibles si el usuario no otorga permiso. (L, L)
    └── Refinamiento Continuo por Feedback
        └── QA-25: Viajero marca interés, descarta o ajusta parámetros; el módulo actualiza la lista en ≤ 1 s y aporta la señal anonimizada al siguiente entrenamiento. (M, M)

