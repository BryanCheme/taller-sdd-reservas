# HU-02 · Cancelar una reserva

**Como** estudiante **quiero** cancelar una reserva que hice **para** liberar el laboratorio y que deje de contar para mi límite de reservas.

## Criterios de aceptación

- **CA-06 · Cancelación a tiempo.** Dado una reserva existente de un estudiante, cuando el estudiante solicita cancelarla con al menos 1 hora de anticipación antes del inicio (incluyendo exactamente 1 hora antes), entonces la reserva se cancela, el laboratorio queda libre en ese horario y la reserva deja de contar para el límite de reservas del estudiante.
- **CA-07 · Cancelación tardía.** Dado una reserva existente de un estudiante, cuando el estudiante solicita cancelarla con menos de 1 hora de anticipación antes del inicio, entonces el sistema la rechaza con el mensaje «Solo se puede cancelar con al menos 1 hora de anticipación.».
- **CA-08 · Cancelar la reserva de otro estudiante.** Dado una reserva existente hecha por un estudiante, cuando otro estudiante intenta cancelarla, entonces el sistema la rechaza con el mensaje «Solo quien hizo la reserva puede cancelarla».
- **CA-09 · Reserva inexistente.** Dado que no existe una reserva con el identificador indicado, cuando un estudiante intenta cancelarla, entonces el sistema la rechaza con el mensaje «La reserva no existe.».

## Fuera de alcance

- Cancelación de reservas de otros estudiantes.
- Cancelación de reservas con menos de 1 hora de anticipación.
