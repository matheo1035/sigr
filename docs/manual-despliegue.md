\# Manual de Despliegue — SIGR



\## Entorno requerido

\- Sistema operativo: Windows 10/11 o Linux Ubuntu 22.04

\- Node.js v18 o superior

\- PostgreSQL 14 o superior

\- Puerto disponible: 3000



\## Pasos de despliegue



\### 1. Clonar el repositorio

git clone https://github.com/matheo1035/sigr

cd sigr



\### 2. Instalar dependencias

npm install



\### 3. Configurar variables de entorno

Crear archivo .env con los siguientes valores:

DB\_HOST=localhost

DB\_PORT=5432

DB\_NAME=sigr\_db

DB\_USER=postgres

DB\_PASS=tu\_contraseña

PORT=3000



\### 4. Crear la base de datos

Ejecutar el script de estructura:

psql -U postgres -f docs/estructura-base-datos.md



\### 5. Iniciar el servidor

npm start



El sistema estará disponible en: http://localhost:3000



\## Verificación

\- Acceder a http://localhost:3000/auth/login

\- Ingresar con usuario administrador por defecto

\- Confirmar que el menú y módulos cargan correctamente



\## Notas

\- En producción usar HTTPS

\- Configurar respaldos automáticos de la base de datos

\- Revisar permisos de roles antes del primer uso

