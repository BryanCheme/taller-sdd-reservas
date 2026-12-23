# HU-02 · Cancelar reserva

## Historia de usuario
Como estudiante, quiero cancelar una reserva que hice para liberar el laboratorio y que deje de contar para mi límite de reservas.

## Criterios de aceptación

### CA-06 · Cancelación a tiempo.
- **Dado** una reserva existente de un estudiante,
- **cuando** el estudiante solicita cancelarla con al menos 1 hora de anticipación antes del inicio (incluyendo exactamente 1 hora antes),
- **entonces** el sistema cancela la reserva, el laboratorio queda libre en ese horario y la reserva deja de contar para el límite de reservas del estudiante.

### CA-07 · Cancelación tardía.
- **Dado** una reserva existente de un estudiante,
- **cuando** el estudiante solicita cancelarla con menos de 1 hora de anticipación antes del inicio,
- **entonces** el sistema la rechaza con el mensaje «Solo se puede cancelar con al menos 1 hora de anticipación.».

### CA-08 · Cancelar la reserva de otro estudiante.
- **Dado** una reserva existente hecha por un estudiante,
- **cuando** otro estudiante distinto intenta cancelarla,
- **entonces** el sistema la rechaza con el mensaje «Solo quien hizo la reserva puede cancelarla».

### CA-09 · Reserva inexistente.
- **Dado** que no existe una reserva con el identificador indicado,
- **cuando** un estudiante intenta cancelarla,
- **entonces** el sistema la rechaza con el mensaje «La reserva no existe.».
```[cite: 41, 43]

*(Nota: si en `HU-01-reservar/spec.md` los criterios no llevan `###` y van en negrita `**CA-01 · Título.**`, usa ese mismo estilo manteniendo exactamente `CA-xx · Título.`)*

---

### 2. Correcciones en `HU-02-cancelar/tareas.md`
El error sigue marcando las **líneas 6 y 8** como `falta completar`[cite: 43]. Eso ocurre porque todavía quedó algún texto de plantilla (por ejemplo `...`, `[completar]` o un campo vacío) en esas dos líneas, o no se guardó el cambio anterior.

Abre `especificacion/HU-02-cancelar/tareas.md` en GitHub, revisa qué hay exactamente en las **líneas 6 y 8** y reemplázalo con las tareas reales (o reemplaza todo el archivo por el bloque que te pasé antes, asegurándote de no dejar ninguna línea con marcadores de plantilla y de mencionar **CA-06, CA-07, CA-08 y CA-09**):

```markdown
# Tareas: HU-02 Cancelar reserva

## Pruebas (primero)
- [ ] Escribir prueba para cancelación a tiempo en `CancelarTest.java` (`// Verifica: CA-06`)
- [ ] Escribir prueba para cancelación tardía en `CancelarTest.java` (`// Verifica: CA-07`)
- [ ] Escribir prueba para cancelar la reserva de otro estudiante en `CancelarTest.java` (`// Verifica: CA-08`)
- [ ] Escribir prueba para reserva inexistente en `CancelarTest.java` (`// Verifica: CA-09`)

## Implementación
- [ ] Implementar `cancelar(int idReserva, String estudiante, LocalDateTime ahora)` en `ServicioReservas.java` cubriendo CA-06, CA-07, CA-08 y CA-09
- [ ] Verificar que todas las pruebas pasen y que la especificación viva muestre 9 de 9 criterios cumplidos
