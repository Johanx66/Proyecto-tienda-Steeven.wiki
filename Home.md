## Contexto del Trabajo

### Problemática y Relevancia
El crecimiento del e-commerce ha disparado los fraudes por suplantación de identidad y uso de tarjetas robadas. Los métodos tradicionales como códigos por SMS son vulnerables a hackeos y filtraciones, lo que genera pérdidas económicas para los comercios por devoluciones y desconfianza en los compradores.

### Solución Propuesta
Se desarrollará una plataforma web e-commerce **monomarca** (un solo vendedor) con un sistema de confirmación de pedidos por **correo electrónico**. Al completar una compra, el sistema envía automáticamente un correo al cliente con un **enlace único** con dos acciones: **autorizar** el pedido o **reportar una compra no autorizada (fraude)**. El estado del pedido se actualiza según la acción elegida.

### Público Objetivo
* **Compradores:** Usuarios que buscan protección contra cargos no autorizados en sus tarjetas.
* **Administradores:** Personal encargado de monitorear el sistema, gestionar pedidos y revisar alertas de seguridad.

### Funcionalidades Clave
* **Correo de Confirmación Automática:** Envío de un correo con enlace único al generarse una compra, con expiración configurable del token.
* **Confirmación por Enlace:** El cliente autoriza el pedido o reporta fraude con un clic desde su correo; el sistema actualiza el estado y el stock en tiempo real.
* **Control de Despacho:** Bloqueo de envíos hasta que el pedido pase la validación (estado `CONFIRMADO`).
* **Panel de Pedidos y Alertas:** Gestión de pedidos por estado, despacho y registro de alertas de seguridad por fraude.

## Grupo de trabajo
|Miembro | Código | Rol | Tareas|
|--------|--------|------|-------|
|Johan Enrique Soto Martinez|2220241128  |Lo hace todo|Hacer todo|
