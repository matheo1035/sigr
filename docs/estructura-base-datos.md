\# Estructura de Base de Datos — SIGR



\## Motor: PostgreSQL



\---



\## Tabla: usuarios

| Campo       | Tipo         | Descripción              |

|-------------|--------------|--------------------------|

| id          | SERIAL PK    | Identificador único      |

| nombre      | VARCHAR(100) | Nombre completo          |

| correo      | VARCHAR(100) | Correo único del usuario |

| contraseña  | VARCHAR(255) | Hash de la contraseña    |

| rol         | ENUM         | cliente, mesero, admin   |

| creado\_en   | TIMESTAMP    | Fecha de registro        |



\---



\## Tabla: platos

| Campo        | Tipo         | Descripción              |

|--------------|--------------|--------------------------|

| id           | SERIAL PK    | Identificador único      |

| nombre       | VARCHAR(100) | Nombre del plato         |

| descripcion  | TEXT         | Descripción del plato    |

| precio       | DECIMAL(8,2) | Precio unitario          |

| categoria    | VARCHAR(50)  | Categoría del plato      |

| disponible   | BOOLEAN      | Disponibilidad actual    |



\---



\## Tabla: pedidos

| Campo        | Tipo         | Descripción              |

|--------------|--------------|--------------------------|

| id           | SERIAL PK    | Identificador único      |

| mesa         | INTEGER      | Número de mesa           |

| usuario\_id   | INTEGER FK   | Mesero que tomó el pedido|

| estado       | ENUM         | pendiente/en\_cocina/entregado |

| total        | DECIMAL(8,2) | Total del pedido         |

| creado\_en    | TIMESTAMP    | Fecha y hora del pedido  |



\---



\## Tabla: reservas

| Campo        | Tipo         | Descripción              |

|--------------|--------------|--------------------------|

| id           | SERIAL PK    | Identificador único      |

| cliente      | VARCHAR(100) | Nombre del cliente       |

| fecha        | DATE         | Fecha de la reserva      |

| hora         | TIME         | Hora de la reserva       |

| personas     | INTEGER      | Número de personas       |

| estado       | ENUM         | confirmada/pendiente/cancelada |

