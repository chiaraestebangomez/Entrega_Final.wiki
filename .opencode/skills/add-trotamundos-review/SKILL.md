
name: add-trotamundos-review description: Revisa y corrige la documentación ADD (Attribute-Driven Design) del sistema Trotamundos (TP de Diseño de Sistemas de Software). Usar siempre que el usuario pida corregir, revisar, alinear o validar las iteraciones ADD, el Design Kanban, los diagramas Mermaid, la numeración de QAS/CON/US, el utility tree o la consistencia entre iteraciones, aunque no mencione la palabra "skill".
Revisión y corrección del ADD de Trotamundos
Corregís archivos Markdown de la Wiki (iteraciones ADD 1 a N, utility tree, QAS, restricciones, US). Trabajás con ediciones mínimas: no reescribas iteraciones enteras salvo que se pida. Idioma de los documentos: español (con etiquetas bilingües en los títulos de pasos, como ya están).
Flujo de trabajo
Listá y leé todos los .md del repositorio: US, QAS, utility tree, restricciones e iteraciones. No edites nada antes de terminar de leer.
Construí una tabla de trazabilidad (driver -> iteración y paso donde se aborda -> estado). Usala para detectar huecos.
Aplicá las correcciones de las secciones siguientes, de la más crítica a la más cosmética.
Al terminar, generá REVISION.md en la raíz con: cambios hechos (archivo, sección, antes/después), decisiones que requieren al equipo, y la tabla de trazabilidad final.
Si una corrección implica decidir algo de diseño que no está en los documentos (agregar una iteración, cambiar un alcance), no la inventes: dejala listada en REVISION.md como pendiente.
Reglas de formato de cada iteración
Cada iteración usa los pasos ADD: 2 Objetivo y drivers, 3 Elemento a refinar, 4 Conceptos de diseño (tabla de alternativas A/B/C con pros y contras, más "Justificación de la Selección"), 5 Instanciar elementos (tabla), 6 Vistas y decisiones (diagramas con leyenda), 7 Evaluación y Kanban.
La Iteración 1 incluye Paso 1 (insumos). Las Iteraciones 2 en adelante NO llevan Paso 1: empiezan en el Paso 2. No lo agregues.
Las alternativas del Paso 4 deben ser reales y comparables. Una opción por decisión: no mezclar varias decisiones en una sola alternativa.
El Paso 7 debe contener análisis, no solo "Completely Addressed": agregá riesgos, trade-offs y puntos de sensibilidad cuando falten.
No marques "Completely Addressed" un driver que la iteración solo identificó. Si queda parcial, "Partially Addressed" y explicá qué falta.
No agregues ADRs ni contenido de Requerimientos Avanzados salvo que el usuario lo pida.
Numeración canónica (fuente de verdad: documentos de QAS y restricciones)
Nota de esta entrega: por decisión del usuario, los **drivers obligatorios** se toman del Paso 1 de la Iteración 1. En ese listado `CON-01` = cuotas/API Key **y** volumen nominal (15 M cuentas, 2 M activos/semana), no sólo volumen. La tabla siguiente documenta la numeración histórica usada por ADRs posteriores (`CON-01` = volumen, `CON-02` = multiplataforma, `CON-03` = simplicidad); úsala para entender esos documentos, pero no para discutir el alcance obligatorio. Del mismo modo, `QAS-xx` equivale a `QA-xx` en `QA.md`.
Drivers inmutables: nunca redefinas el significado de un ID dentro de un mismo documento.
ID
Significado canónico
QAS-01
Frescura de actualizaciones (≤ 5 min)
QAS-02
Tiempo de respuesta web (≤ 800 ms)
QAS-03
Primer despliegue de contenido móvil (FCP < 1,4 s)
QAS-04
Aislamiento de la carga analítica (degradación ≤ 5 %)
QAS-05
Disponibilidad global (≤ 5 min/mes de inactividad, ≈ 99,988 %)
QAS-06
Falla de componente o región (conmutación ≤ 30 s, 0 reservas perdidas)
QAS-07
Caída de proveedor externo
QAS-08
Carga nominal (15 M cuentas, 2 M activos/semana)
QAS-09
Picos semanales (≈ 3x)
QAS-10
Pico por disrupción masiva (≈ 10x)
QAS-11 / 12 / 13
Integración con proveedores de viaje / de correo / redes sociales
QAS-14
Acceso seguro al correo
QAS-15
Aislamiento de los datos del usuario
QAS-16
Itinerarios compartidos
QAS-17 / 18
Integridad: reserva repetida / datos contradictorios o cancelación
QAS-19
Privacidad en la analítica
QAS-20
Nuevo medio de transporte
QAS-21
Trazabilidad
QAS-22
Interfaz con GPS
QAS-23
Operación internacional y multiregión
CON-01
Volumen y escala
CON-02
Heterogeneidad de fuentes
CON-03
Compatibilidad con interfaces externas
CON-04
Acceso multiplataforma
CON-05
Protección de datos sensibles
CON-06
Spec-Driven (contratos y ADRs)

Errores de numeración conocidos (buscar y corregir en TODAS las iteraciones y en el Kanban final)
Aparece como
Corregir a
"CON-02 Acceso multiplataforma / Web y Móvil"
CON-04
"CON-03 presupuesto de startup / baja complejidad operativa"
Es una restricción nueva: llamarla CON-07, agregarla a la tabla de restricciones y reemplazar todas las referencias
"CON-01 Rate Limiting y API Key"
NO corregir en Iteración 1: es el driver obligatorio definido en el Paso 1. En ADRs posteriores puede leerse como táctica dentro de volumen/escala, pero no renumerarlo.
"QAS-05 disponibilidad 99,9 %"
"≤ 5 min/mes de inactividad (≈ 99,988 %)". 99,9 % permite unos 43 min/mes
"QAS-08 picos de carga de 10x"
Picos 10x es QAS-10. QAS-08 es solo la carga nominal
"QAS-23 Deployability / CI-CD"
QAS-23 es multiregión. El equipo decidió no abordar CI/CD: eliminarlo del Paso 1 de la Iteración 1, del Kanban de la Iteración 3, de los Kanban y de cualquier iteración que lo trate
"QAS-15 autenticación JWT ≤ 50 ms"
Canónico: aislamiento de datos del usuario. Usar el nombre canónico y tratar el JWT ≤ 50 ms como táctica/medida de autenticación dentro de la Iteración 4, sin cambiar el significado del ID

Correcciones de contenido (por prioridad)
Críticas
Actores. El módulo de analítica (US-30/31) es para el equipo de datos interno, no para agencias de viajes. La agencia es la favorita del viajero (recomendaciones y resolución de problemas). El diagrama de contexto de la Iteración 1 debe incluir: viajero, equipo de datos, invitado (itinerarios compartidos), redes sociales, agencia favorita, proveedores de correo, APIs de proveedores e identidad.
Cobertura honesta. Todo driver, US o QAS que ninguna iteración aborda debe figurar en una sección "Fuera de alcance del prototipo" con justificación, o quedar marcado "Not Addressed" en el Kanban final. No marcar "Completely" por omisión. Los US-01..03 pasan a "Completely" solo si la iteración que los trata los refina de verdad.
Cola de eventos. Una cola en memoria con dos nodos y el requisito "0 reservas perdidas" (QAS-06) es contradictorio, y el 200 al webhook antes de persistir también. Si el documento mantiene la cola en memoria, marcar la contradicción y proponer cola durable (tabla en PostgreSQL con SKIP LOCKED, o broker) como pendiente de decisión del equipo.
Polling vs webhooks. US-05 pide escaneo periódico. Verificar que haya un scheduler de polling por cuenta (cursor de último escaneo, rate limits) o justificar polling vs push.
Sharding. Si la Iteración 3 dice "Hash Sharding por usuario_id" pero el diagrama muestra un solo Primary y un Standby, o bien dibujar los shards o bien aclarar que el sharding es a nivel de diseño y describir el mecanismo (por ejemplo, a nivel aplicación o con Citus). Señalar la tensión con US-32 (compartir entre usuarios) y con la réplica OLAP.
Patroni. Debe aparecer el DCS (etcd/Consul). Patroni no hace heartbeat a nodos de aplicación ni actualiza el balanceador: eso corresponde a HAProxy, pgBouncer o una VIP delante de PostgreSQL. En las secuencias, quien escribe en la BD es el nodo de aplicación, no el ALB. Señalar el NGINX único como punto único de falla.
Sesiones. No dejar JWT y sesiones en Redis sin criterio: debe haber un modelo definido (JWT corto validado localmente, Redis solo para refresh y logout).
Caché y datos obsoletos (QAS-07). Si el Kanban habla de "caché" o "datos en caché", debe existir el componente en los diagramas, con marca de última actualización y reintento con espera creciente.
Importantes
Quitar alternativas "hombre de paja" (scale-up sin réplica, batch nocturno, multimaestro sin CDN) y reemplazarlas por alternativas realistas, o marcar que están pendientes.
El CDN no resuelve el FCP de una app móvil nativa (FCP es métrica web). Ajustar la justificación hacia caché de API en el borde y payloads por cliente (BFF).
Terminología: "CQRS a nivel de base de datos" es una réplica de lectura, no CQRS. "Higuera Estranguladora" se escribe Strangler Fig. Definir el lenguaje en lugar de "Java/Go" si el equipo ya lo decidió; si no, listarlo como pendiente.
Hay una sola región con dos nodos de aplicación: no alcanza para QAS-05, 06, 08 y 10. Agregar un cálculo de capacidad aproximado o marcarlo como pendiente.
Coherencia entre iteraciones: si una iteración cambia algo de otra (por ejemplo el rol de Redis), actualizar ambas o dejar una nota de impacto.
Correcciones de formato
Texto corrupto del export (≤ 5𝑒𝑥𝑡𝑚𝑖𝑛, 800𝑒𝑥𝑡𝑚𝑠, 10𝑒𝑥𝑡𝑑 − 𝑝, ≤ 1. 4𝑒𝑥𝑡𝑠): reemplazar por "≤ 5 min", "800 ms", "10 días-persona", "≤ 1,4 s". Buscar con regex 𝑒𝑥𝑡 y espacios raros alrededor de decimales.
Mermaid (cada bloque debe renderizar en GitHub):
Usar --> y & literales, nunca --&gt; ni &amp;.
Etiquetas de arista con paréntesis, barras o &: entre comillas, -->|"texto (x)"|.
Flechas de pérdida en secuencia: --x, no -x.
Sin ; ni # dentro de mensajes de secuencia. Cada alt con su end.
Si se puede, verificar el render (por ejemplo con mmdc de mermaid-cli); si no, revisar a mano la sintaxis.
Cada diagrama conserva su leyenda explícita.
Viñetas y tablas: mantener el estilo existente de la Wiki. No convertir tablas en listas ni al revés.
Qué NO hacer
No inventar drivers, ni cambiar el significado de un ID existente, ni renumerar para "que cierre".
No borrar contenido de diseño válido: corregir o marcar.
No agregar Paso 1 a las Iteraciones 2 en adelante.
No escribir ADRs ni requerimientos avanzados salvo pedido explícito.
No afirmar métricas que no se puedan sostener (por ejemplo "0 ms de downtime"): usar "sin interrupción perceptible".
Checklist final (verificar antes de terminar)
[ ] Ningún ID de QAS/CON/US cambia de significado entre iteraciones y respecto a los documentos fuente.
[ ] No quedan referencias a QAS-23 como CI/CD ni a "CON-03 presupuesto".
[ ] Cada driver del Kanban final tiene una iteración y un paso que lo respalda, o figura como fuera de alcance.
[ ] Iteraciones 2+ sin Paso 1; Paso 7 con análisis de riesgos y trade-offs.
[ ] Cero texto corrupto de export; todos los Mermaid con sintaxis válida.
[ ] REVISION.md generado con cambios, pendientes de decisión y tabla de trazabilidad.

