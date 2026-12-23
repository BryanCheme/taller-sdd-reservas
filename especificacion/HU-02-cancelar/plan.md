# Plan técnico: HU-02 Cancelar reserva

## Ubicación y firma del método
- Clase: `ServicioReservas` (paquete `reservas`)
- Método: `public void cancelar(int idReserva, String estudiante, LocalDateTime ahora)`
- Parámetro de tiempo: la hora actual (`ahora`) se recibe como parámetro, sin usar `LocalDateTime.now()`.

## Comportamiento y excepciones
- **Cancelación a tiempo (CA-06):** busca la reserva por `idReserva`, valida que pertenezca a `estudiante` y que falte al menos 1 hora para el inicio (incluyendo exactamente 1 hora antes). Si cumple, elimina la reserva para liberar el laboratorio y descontarla del límite del estudiante.
- **Cancelación tardía (CA-07):** lanza `IllegalArgumentException("Solo se puede cancelar con al menos 1 hora de anticipación.")`.
- **Reserva de otro estudiante (CA-08):** lanza `IllegalArgumentException("Solo quien hizo la reserva puede cancelarla")`.
- **Reserva inexistente (CA-09):** lanza `IllegalArgumentException("La reserva no existe.")`.

## Pruebas
- Clase de pruebas: `src/test/java/reservas/CancelarTest.java` (Java 21, JUnit 4), con al menos una prueba por criterio marcada en la primera línea con `// Verifica: CA-xx`.
```[cite: 17, 21, 29, 30, 31, 41]

---

### 2. `especificacion/HU-02-cancelar/tareas.md`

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
