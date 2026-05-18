\# Módulo de Pedidos



\## Descripción

Registra y hace seguimiento en tiempo real de los pedidos

realizados por los clientes en el restaurante.



\## Funcionalidades

\- Crear nuevo pedido asociado a una mesa

\- Agregar o quitar platos de un pedido activo

\- Cambiar estado del pedido: pendiente, en preparación, entregado

\- Historial de pedidos por fecha



\## Estados del pedido

1\. PENDIENTE   → recién registrado

2\. EN\_COCINA   → enviado a preparación

3\. ENTREGADO   → servido al cliente

4\. CANCELADO   → anulado antes de prepararse



\## Rutas previstas

\- GET    /pedidos

\- POST   /pedidos

\- PUT    /pedidos/:id/estado

\- DELETE /pedidos/:id

