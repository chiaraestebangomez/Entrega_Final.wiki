# Registro de Decisión Arquitectónica (ADR-01)
### Formato MADR (Markdown Architectural Decision Records)

---

## Título
**ADR-01: Selección del Estilo Monolítico Modular frente a Microservicios y SOA**

## Estatus
**Aceptado**

---

## Contexto
Trotamundos es un sistema desde cero (*greenfield*) que debe acotar el alcance y maximizar la velocidad de desarrollo del prototipo, soportando ingesta asincrónica de correos (QAS-01) y evitando que la analítica degrade la experiencia del usuario (QAS-03).

---

## Decisión
Se adopta el estilo **Monolítico Modular**. 

Toda la aplicación se empaqueta en una única unidad ejecutable, pero con estricto encapsulamiento interno por módulos de dominio. Se utilizan hilos de ejecución secundarios para la ingesta asincrónica y una réplica o esquema separado para las consultas de analítica.

---

## Consecuencias

### Positivas
* Desarrollo, pruebas y despliegues simples y rápidos.
* Alta mantenibilidad del código.
* Posibilidad de migrar módulos a microservicios a futuro mediante el patrón Higuera Estranguladora (*Strangler Fig*).

### Negativas / Riesgos
* El escalado ante picos de carga requiere replicar la instancia del monolito completa.
* Exige rigor técnico en revisiones de código para prevenir acoplamientos no deseados entre módulos.