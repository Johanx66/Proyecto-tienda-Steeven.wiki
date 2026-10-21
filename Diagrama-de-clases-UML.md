# Diagrama de Clases UML — Proyecto Tienda Steeven

Diagrama de clases del sistema **Tienda Web de Productos Frescos con Confirmación por Correo**.


## 1. Diagrama de clases de Entidades de Dominio (Modelo de Datos)

```mermaid
classDiagram
    class Usuario {
        +int id
        +string nombre
        +string email
        +string telefono
        +string contrasenia
        +string rol
        +string direccion_envio
        +timestamp fecha_creacion
    }

    class Producto {
        +int id
        +string nombre
        +string descripcion
        +decimal precio
        +int stock
        +string imagen_url
        +boolean activo
    }

    class Pedido {
        +int id
        +int usuario_id
        +decimal monto_total
        +string estado
        +timestamp fecha_creacion
    }

    class DetallePedido {
        +int id
        +int pedido_id
        +int producto_id
        +int cantidad
        +decimal precio_unitario
        +decimal subtotal
    }

    class VerificacionPedido {
        +int id
        +int pedido_id
        +string token
        +string estado
        +timestamp expira_en
        +timestamp fecha_creacion
    }

    Usuario "1" --> "0..*" Pedido : realiza
    Pedido "1" --> "1..*" DetallePedido : contiene
    Producto "1" --> "0..*" DetallePedido : referenciado
    Pedido "1" --> "0..*" VerificacionPedido : genera
```

