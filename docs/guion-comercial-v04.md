# Cosenza — Guion comercial V0.4

Demo no oficial, con datos ficticios. Sin autenticación, cobros reales ni conexión a base de datos. No ingresar datos de clientes.

## Antes de la reunión
- Abrir /preview-v04/ en Safari; seleccionar Admin > Gestión > Restablecer datos.
- Confirmar que Daniel tiene mensualidad pendiente, una reserva y 17/20 sesiones.
- Confirmar que Lucía aparece como candidata a cinturón.

## Recorrido (15 minutos)
1. (0–2) Explicar el problema: administración de mensualidades, asistencia y seguimiento deportivo en un solo lugar.
2. (2–5) Alumno: consultar cinturón, reservar/cancelar una clase, mostrar historial, simular rechazo y aprobación de pago Q550.
3. (5–8) Profesor: abrir clase del martes, marcar presentes y agregar a Daniel si no está reservado; finalizar; comprobar una sesión acreditada. Mostrar candidatos a cinturón y ausencias; autorizar ascenso de Lucía solo si sigue elegible.
4. (8–12) Admin: comprobar ingreso de Q550, consultar pendientes, gráfico de ingresos (histórico ficticio), ocupación reservada, crear alumno, editar horario y mostrar nuevas disciplinas.
5. (12–15) Preguntar por operación real, cobros, responsables de asistencia, reglas de graduación y qué métricas necesitan. Proponer piloto sujeto a alcance y cotización.

## Condiciones comerciales
No afirmar ahorros o retornos no medidos. No ofrecer cobros reales ni almacenamiento de datos hasta implementar autenticación, permisos, backend y pasarela. No incluir cobro de examen. Las reglas de stripes, capacidad y fechas son provisionales. Los precios de membresía de la academia no son el precio del software.

## QA
V0.3: 12/12 pruebas reportadas por el propietario del producto en iPhone.
V0.4: sintaxis JS de ambos scripts válida; 12 pruebas de lógica y generación de vistas con DOM/almacenamiento simulados: 50 alumnos únicos, 45 activos, render de pantallas por rol, pago idempotente, historial de graduaciones, asistencia idempotente, alta de alumno, conservación de importe pagado al cambiar plan, alta de instructor, límite de capacidad, analítica y reset. Pendiente QA Safari/iOS real y Android.