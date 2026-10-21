## Herramientas y Stack Tecnológico

### Lenguajes de Programación
* **HTML5:**
  * **Descripción:** Lenguaje de marcado estándar para estructurar el contenido web.
  * **Justificación:** Permite construir la estructura base de las vistas del sistema (catálogo de productos, formularios de checkout, panel de pedidos y paneles de administración).
* **CSS3:**
  * **Descripción:** Lenguaje de hojas de estilo utilizado para el diseño, formato y adaptabilidad visual.
  * **Justificación:** Garantiza una interfaz de usuario atractiva, limpia y con diseño adaptativo (*Responsive Design*) para dispositivos móviles y de escritorio.
* **JavaScript (ES6+):**
  * **Descripción:** Lenguaje de programación interpretado e interactivo del lado del cliente y servidor.
  * **Justificación:** Indispensable para manejar la asincronía (peticiones HTTP), manipular el DOM, procesar estados en tiempo real y conectar la lógica web con el envío de correos de confirmación.

---

### Frameworks y Librerías
* **React.js:**
  * **Descripción:** Librería de JavaScript basada en componentes para la construcción de interfaces de usuario dinámicas.
  * **Justificación:** Facilita la reutilización de código mediante componentes (tarjetas de productos, modal de confirmación en curso, tablas de pedidos) y optimiza el rendimiento mediante el uso del Virtual DOM.
* **Bootstrap 5 + React Bootstrap:**
  * **Descripción:** Framework de diseño CSS con componentes de interfaz predefinidos y sistema de retícula (*grid system*).
  * **Justificación:** Acelera el desarrollo del frontend garantizando componentes responsivos (modales, alertas de estado, tablas de datos) de forma ágil y estilizada.
* **React Router:** Enrutamiento del lado del cliente (SPA).
* **React Hook Form + Zod:** Gestión y validación de formularios del lado del cliente.
* **Axios:** Cliente HTTP con interceptores para adjuntar el token JWT.

---

### Plataforma, Backend y Base de Datos
* **Node.js + Express.js:**
  * **Descripción:** Entorno de ejecución de JavaScript en el servidor junto con un framework web ligero para construir APIs RESTful.
  * **Justificación:** Su arquitectura orientada a eventos y no bloqueante (E/S asíncrona) es ideal para atender las peticiones de compra y disparar el envío de correos sin ralentizar la experiencia del usuario.
* **PostgreSQL:**
  * **Descripción:** Sistema de gestión de bases de datos relacional de código abierto y alto rendimiento.
  * **Justificación:** Ofrece un control estricto de integridad referencial (Pedidos, DetallePedido, Productos, Verificación de Pedido) y garantiza la persistencia segura de las transacciones.
* **Docker + Docker Compose:**
  * **Descripción:** Plataforma de contenedores para empaquetar y orquestar los servicios.
  * **Justificación:** Levanta de forma reproducible PostgreSQL, el backend y el frontend (build + Nginx) con un solo comando.

---

### Confirmación por Correo (SMTP)
* **Nodemailer:**
  * **Descripción:** Librería de Node.js para el envío de correos electrónicos a través de SMTP.
  * **Justificación:** Es el motor del sistema de confirmación. Genera y envía el correo con el enlace único que permite al cliente autorizar su pedido o reportar un fraude.
* **SMTP (Gmail / proveedor):**
  * **Descripción:** Protocolo estándar para el envío de correo electrónico.
  * **Justificación:** Canal de entrega del enlace de confirmación. En desarrollo se usa un modo *mock* (`MAIL_MOCK=true`) que imprime los enlaces en consola sin credenciales reales.

---

### Seguridad y Autenticación
* **JWT (jsonwebtoken):** Autenticación sin estado mediante tokens firmados.
* **bcryptjs:** Hashing de contraseñas con salt para evitar su almacenamiento en texto plano.
* **express-validator:** Validación y saneamiento de las entradas de la API.

---

### Herramientas de Desarrollo y Colaboración
* **Git + GitHub (Plan gratuito):**
  * **Descripción:** Sistema de control de versiones distribuido y plataforma de alojamiento de repositorios en la nube.
  * **Justificación:** Facilita la colaboración del equipo, el control del historial de cambios, la gestión de ramas y la documentación centralizada mediante la Wiki del proyecto.
* **GitHub Actions (CI):**
  * **Descripción:** Plataforma de integración continua integrada en GitHub.
  * **Justificación:** Ejecuta automáticamente lint, verificación de formato y build en cada *push* o *Pull Request*, asegurando la calidad del código.
* **ESLint + Prettier:**
  * **Descripción:** Linter y formateador de código para JavaScript/React.
  * **Justificación:** Establecen un estilo de código uniforme y detectan errores comunes antes de la revisión.
* **Postman:**
  * **Descripción:** Plataforma para el diseño, prueba y documentación de APIs RESTful.
  * **Justificación:** Permite simular y validar las peticiones HTTP del servidor y los *endpoints* de compra y confirmación antes de integrarlos con la interfaz web.
* **Visual Studio Code:**
  * **Descripción:** Editor de código fuente ligero, extensible y de código abierto.
  * **Justificación:** Entorno de desarrollo unificado que cuenta con extensiones especializadas para JavaScript, React, Git, formato de código y depuración.
