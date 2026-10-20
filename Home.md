## Contexto del Trabajo

### Problemática y Relevancia
El crecimiento del e-commerce ha disparado los fraudes por suplantación de identidad y uso de tarjetas robadas. Los métodos tradicionales como códigos por SMS o correo son vulnerables a hackeos y filtraciones, lo que genera pérdidas económicas para los comercios por devoluciones y desconfianza en los compradores.

### Solución Propuesta
Se desarrollará una plataforma web e-commerce con un sistema de verificación por llamada telefónica automatizada (Voice 2FA). Al realizar una compra, un bot llama de inmediato al cliente para que autorice o cancele el pedido marcando un número en el teclado de su teléfono antes de procesar el envío.

### Público Objetivo
* **Compradores:** Usuarios que buscan protección contra cargos no autorizados en sus tarjetas.
* **Vendedores:** Comercios que necesitan validar la legitimidad de las compras para evitar pérdidas por fraude.
* **Administradores:** Personal encargado de monitorear el sistema y revisar alertas de seguridad.

### Funcionalidades Clave
* **Llamada Automática de Verificación:** Disparo de llamadas al finalizar el pago, con política de reintentos si no hay respuesta.
* **Confirmación por Teclado:** Procesamiento directo de la respuesta del usuario (presionar **1** para autorizar o **2** para reportar fraude).
* **Control de Despacho:** Bloqueo de envíos hasta que el pedido pase la validación de voz.
* **Panel de Auditoría:** Registro e historial completo de llamadas y alertas de seguridad para la administración.

## Grupo de trabajo
|Miembro | Código | Rol | Tareas|
|--------|--------|------|-------|
|Johan Enrique Soto Martinez|2220241128  |Lo hace todo|Hacer todo|
