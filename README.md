\# SIGR — Sistema Integral de Gestión de Restaurante



Aplicación web para la gestión operativa de restaurantes.

Cubre pedidos, reservas, menú digital, caja y reportes.



\## Módulos

\- Autenticación de usuarios (cliente, mesero, administrador)

\- Menú digital con CRUD de platos y categorías

\- Registro y seguimiento de pedidos en tiempo real

\- Reservas por fecha y hora

\- Cierre de caja y reportes de ventas



\## Requisitos previos

\- Node.js v18 o superior

\- Base de datos PostgreSQL

\- npm v9 o superior



\## Instalación

1\. Clonar el repositorio

&#x20;  git clone https://github.com/matheo1035/sigr

2\. Instalar dependencias

&#x20;  npm install

3\. Configurar variables de entorno

&#x20;  cp .env.example .env

4\. Ejecutar el servidor

&#x20;  npm start



\## Estructura del proyecto

sigr/

├── src/

│   ├── auth/

│   ├── menu/

│   ├── pedidos/

│   ├── reservas/

│   ├── caja/

│   └── reportes/

└── docs/

