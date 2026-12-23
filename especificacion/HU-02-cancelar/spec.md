# HU-02 · Cancelar reserva

Como estudiante, quiero cancelar una reserva que hice para liberar el laboratorio y que deje de contar para mi límite de reservas.

## Criterios de aceptación

### CA-06 · Cancelación a tiempo
Dado una reserva existente de un estudiante, cuando el estudiante solicita cancelarla con al menos 1 hora de anticipación antes del inicio (incluyendo exactamente 1 hora antes), entonces el sistema cancela la reserva, el laboratorio queda libre en ese horario y la reserva deja de contar para el límite de reservas del estudiante.

### CA-07 · Cancelación tardía
Dado una reserva existente de un estudiante, cuando el estudiante solicita cancelarla con menos de 1 hora de anticipación antes del inicio, entonces el sistema la rechaza con el mensaje "Solo se puede cancelar con al menos 1 hora de anticipación.".

### CA-08 · Cancelar la reserva de otro estudiante
Dado una reserva existente hecha por un estudiante, cuando otro estudiante distinto intenta cancelarla, entonces el sistema la rechaza con el mensaje "Solo quien hizo la reserva puede cancelarla".

### CA-09 · Reserva inexistente
Dado que no existe una reserva con el identificador indicado, cuando un estudiante intenta cancelarla, entonces el sistema la rechaza con el mensaje "La reserva no existe.".
```[cite: 41, 44]

### 2. `especificacion/HU-02-cancelar/tareas.md`
Reemplaza todo el contenido actual (sin dejar ninguna línea de la plantilla original):

```markdown
# Tareas: HU-02 Cancelar reserva

## Pruebas
- [ ] Escribir prueba para cancelación a tiempo en CancelarTest.java (CA-06)
- [ ] Escribir prueba para cancelación tardía en CancelarTest.java (CA-07)
- [ ] Escribir prueba para cancelar la reserva de otro estudiante en CancelarTest.java (CA-08)
- [ ] Escribir prueba para reserva inexistente en CancelarTest.java (CA-09)

## Implementación
- [ ] Implementar cancelar(int idReserva, String estudiante, LocalDateTime ahora) en ServicioReservas.java cubriendo CA-06, CA-07, CA-08 y CA-09
- [ ] Verificar que todas las pruebas pasen y que la especificación viva muestre 9 de 9 criterios cumplidos
```[cite: 29, 30, 33]

### Qué deberías ver en Actions tras hacer commit
* **1. Analizar especificación:** en **verde**.
* **HU-02-cancelar:** `spec.md` completo, `plan.md` completo, `tareas.md` completo, **Criterios: 4** (CA-06 a CA-09)[cite: 29, 44].
* **2. Pruebas y trazabilidad:** en **rojo** (es lo esperado hasta la Misión 4).
* **3. Publicar especificación viva:** en verde mostrando **5 de 9** criterios cumplidos[cite: 29].
