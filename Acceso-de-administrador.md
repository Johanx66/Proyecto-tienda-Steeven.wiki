# Acceso de cliente y administrador

## Cliente de demostración local

En una base nueva que carga `backend/database/seed.sql`:

- Correo: `cliente@demo.local`
- Contraseña: `ClienteDemo2026!`
- Acceso: `/login`

Esta cuenta solo tiene rol `CLIENTE` y es para desarrollo local. No reutilices su contraseña en producción.

## Administrador/vendedor

- Correo inicial: `admin@tiendafrescos.local`
- Acceso: `/admin/login`
- Contraseña: el comando de inicialización genera una clave aleatoria y la muestra una única vez. Guárdala en un gestor de contraseñas.

Desde la raíz del proyecto, configura `.env` y ejecuta:

```bash
cp .env.example .env
docker compose up --build
docker compose exec backend npm run admin:create
```

También se puede definir `ADMIN_PASSWORD` en el `.env` con una clave propia de al menos 16 caracteres. El administrador debe iniciar sesión desde `/admin/login`; el acceso de cliente no admite cuentas con rol `ADMIN`. El panel y las rutas de edición de productos se protegen también en el backend.

Consulta la guía completa de instalación en el [README](https://github.com/Johanx66/Proyecto-tienda-Steeven#puesta-en-marcha).
