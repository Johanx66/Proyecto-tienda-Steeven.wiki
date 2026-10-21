## Herramientas y Stack Tecnológico

### Lenguajes de Programación
* **HTML5:**
  * **Descripción:** Lenguaje de marcado estándar para estructurar el contenido web.
  * **Justificación:** Permite construir la estructura base de las vistas del sistema (catálogo de productos, formularios de checkout, vistas del vendedor y paneles de administración).
* **CSS3:**
  * **Descripción:** Lenguaje de hojas de estilo utilizado para el diseño, formato y adaptabilidad visual.
  * **Justificación:** Garantiza una interfaz de usuario atractiva, limpia y con diseño adaptativo (*Responsive Design*) para dispositivos móviles y de escritorio.
* **JavaScript (ES6+):**
  * **Descripción:** Lenguaje de programación interpretado e interactivo del lado del cliente y servidor.
  * **Justificación:** Indispensable para manejar la asincronía (peticiones HTTP/Webhooks), manipular el DOM, procesar estados en tiempo real y conectar la lógica web con el bot de voz.

---

### Frameworks y Librerías
* **React.js:**
  * **Descripción:** Librería de JavaScript basada en componentes para la construcción de interfaces de usuario dinámicas.
  * **Justificación:** Facilita la reutilización de código mediante componentes (tarjetas de productos, modales de llamada en curso, tablas de auditoría) y optimiza el rendimiento mediante el uso del Virtual DOM.
* **Bootstrap 5:**
  * **Descripción:** Framework de diseño CSS con componentes de interfaz predefinidos y sistema de retícula (*grid system*).
  * **Justificación:** Acelera el desarrollo del frontend garantizando componentes responsivos (modales, alertas de estado de llamada, tablas de datos) de forma ágil y estilizada.

---

### Plataforma, Backend y Base de Datos
* **Node.js + Express.js:**
  * **Descripción:** Entorno de ejecución de JavaScript en el servidor junto con un framework web ligero para construir APIs RESTful.
  * **Justificación:** Su arquitectura orientada a eventos y no bloqueante (E/S asíncrona) es ideal para recibir eventos en tiempo real (*Webhooks*) procedentes de las llamadas del bot sin ralentizar las compras de los usuarios.
* **PostgreSQL:**
  * **Descripción:** Sistema de gestión de bases de datos relacional de código abierto y alto rendimiento.
  * **Justificación:** Ofrece un control estricto de integridad referencial (clave para el modelo de Pedidos, DetallePedido, Vendedores y Productos) y garantiza la persistencia segura de las transacciones e historiales de llamadas.

---

### Integraciones y Servicios de Telefonía (Voice Bot)
* **Twilio Voice API:**
  * **Descripción:** Plataforma de comunicaciones en la nube (CPaaS) para realizar llamadas telefónicas programáticas.
  * **Justificación:** Es el motor del bot de voz. Permite disparar llamadas salientes automáticas al crearse una orden, reproducir mensajes de voz (TTS) y capturar la interacción por teclado telefónico (DTMF: presionar 1 para autorizar, 2 para cancelar) enviando las respuestas a nuestra aplicación web mediante *Webhooks*.
* **Ngrok:**
  * **Descripción:** Herramienta de túneles seguros que expone un servidor local a internet.
  * **Justificación:** Imprescindible durante la etapa de desarrollo local para recibir e interpretar de inmediato los *Webhooks* enviados por Twilio cuando el usuario interactúa con la llamada telefónica.

---

### Herramientas de Desarrollo y Colaboración
* **Git + GitHub (Plan gratuito):**
  * **Descripción:** Sistema de control de versiones distribuido y plataforma de alojamiento de repositorios en la nube.
  * **Justificación:** Facilita la colaboración del equipo, el control del historial de cambios, la gestión de ramas y la documentación centralizada mediante la Wiki del proyecto.
* **Postman:**
  * **Descripción:** Plataforma para el diseño, prueba y documentación de APIs RESTful.
  * **Justificación:** Permite simular y validar las peticiones HTTP del servidor, los *endpoints* de actualización de compras y la recepción de payloads de la API del bot antes de integrarlos con la interfaz web.
* **Visual Studio Code:**
  * **Descripción:** Editor de código fuente ligero, extensible y de código abierto.
  * **Justificación:** Entorno de desarrollo unificado que cuenta con extensiones especializadas para JavaScript, React, Git, formato de código y depuración.