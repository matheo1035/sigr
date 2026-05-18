\# Módulo de Reservas



\## Descripción

Permite a los clientes reservar mesas con anticipación,

especificando fecha, hora y número de personas.



\## Funcionalidades

\- Crear reserva con datos del cliente

\- Consultar disponibilidad por fecha y hora

\- Modificar o cancelar una reserva existente

\- Listado de reservas del día para el administrador



\## Estados de la reserva

1\. CONFIRMADA  → reserva activa y vigente

2\. PENDIENTE   → en espera de confirmación

3\. CANCELADA   → anulada por cliente o administrador



\## Rutas previstas

\- GET    /reservas

\- GET    /reservas/disponibilidad

\- POST   /reservas

\- PUT    /reservas/:id

\- DELETE /reservas/:id

