# Acceso de cliente y administrador

## Cliente de demostración local

En una base local, carga el usuario de prueba bajo pedido:

```bash
docker compose exec -T postgres psql -U postgres -d tienda_frescos -f /seed_demo_client.sql
```

- Correo: `cliente@demo.local`
- Contraseña: `ClienteDemo2026!`
- Acceso: `/login`

Esta cuenta solo tiene rol `CLIENTE`, no se crea automáticamente y es para desarrollo local. Omite el comando en producción.

## Pestañas de acceso

Desde la pantalla de inicio de sesión puedes elegir entre las pestañas **Cliente** y **Administrador / vendedor**. Ambas muestran formularios separados; el backend valida el rol para cada acceso.

## Administrador/vendedor

- Correo inicial: `admin@tiendafrescos.local`
- Acceso: `/admin/login`
- Contraseña: el comando de inicialización genera una clave aleatoria y la muestra una única vez. Guárdala en un gestor de contraseñas.

Configura `.env`, inicia el stack y ejecuta:

```bash
cp .env.example .env
docker compose up --build
docker compose exec backend npm run admin:create
```

También se puede definir `ADMIN_PASSWORD` en `.env` con una clave propia de al menos 16 caracteres. El administrador debe iniciar sesión desde `/admin/login`; el acceso de cliente no admite cuentas con rol `ADMIN`. El panel y las rutas de edición de productos se protegen también en el backend.

Consulta la guía completa de instalación en el [README](https://github.com/Johanx66/Proyecto-tienda-Steeven#puesta-en-marcha).
