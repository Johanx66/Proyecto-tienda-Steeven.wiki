# SCM · Tienda Web de Productos Frescos

## IA Generated

**Equipo:** Johan Enrique Soto Martinez · **Versión del documento:** 1.0 · **Actualizado:** 2026-11-22

Este plan de Gestión de Configuración de Software (GCS/SCM) registra la práctica observada en el repositorio y define convenciones para los cambios siguientes. Los valores de esfuerzo y costo que no han sido medidos se indican como no disponibles, no como estimaciones.

## 1. Ítems de configuración

| Ítem | Dónde vive | Cómo se nombra |
|---|---|---|
| Código y verificaciones | `frontend/src/`, `backend/src/`, `backend/database/`, `frontend/` y `backend/` | Componentes React en PascalCase; servicios, modelos, controladores y utilidades del backend en camelCase; migraciones SQL numeradas y descriptivas (`NNN_tema.sql`). Los scripts de CI ejecutan ESLint, Prettier y build del frontend. |
| Backlog e historias | [GitHub Projects](https://github.com/users/Johanx66/projects/4), `docs/github-projects-tasks.md` y Wiki (`Listado-HU`, `HU001`–`HU010`) | Historias existentes usan `HU` con tres dígitos (`HU001`). Las nuevas continúan la secuencia. Las tareas y defectos se registran en Projects o como Issues enlazadas al cambio. |
| Infraestructura como código y despliegue | `docker-compose.yml`, `backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`, `Caddyfile`, `.github/workflows/ci.yml` | Mantener los nombres actuales; nuevas migraciones SQL usan `NNN_descripcion.sql`. El despliegue de producción se ejecuta desde `main` mediante GitHub Actions, S3 y AWS Systems Manager. |
| Solicitudes de cambio | Issues y Pull Requests de GitHub; los registros de control se documentan en esta página de la Wiki | Identificador secuencial `CR-001`, `CR-002`… y título breve. Cada registro enlaza Issue/PR, commit y versión o etiqueta cuando exista. No hay actualmente una carpeta `CR` en el repositorio. |
| Documentación | `README.md`, `CONTRIBUTING.md`, `docs/` y Wiki del proyecto | Markdown con nombres descriptivos; mantener los diagramas, casos de prueba y Wiki al día con los cambios de arquitectura o comportamiento. |

**No se versiona:** `.env` y variantes locales, `node_modules/`, `dist/`, builds, logs, llaves privadas, certificados y respaldos de base de datos; véase `.gitignore`.

**Secretos:** localmente se parte de `.env.example`, `backend/.env.example` o `frontend/.env.example`, que contienen nombres y valores de ejemplo, no credenciales de producción. En EC2 viven en `/home/ubuntu/tienda/.env`, fuera de Git. GitHub Actions usa variables de repositorio para región, rol, bucket e instancia, y OIDC para credenciales AWS temporales. No se deben copiar secretos reales a la Wiki, Issues ni commits.

## 2. Estrategia de ramas

**Estrategia operativa: trunk-based con `main` como tronco de integración y publicación.** Se ajusta al estado observado: el repositorio tiene `main` como única rama remota; hay una persona registrada en el equipo; y CI despliega los cambios de `main` a producción después de pasar las verificaciones. Las ramas de trabajo cortas y los Pull Requests reducen el riesgo de desplegar cambios sin revisión.

**Costo que aceptamos:** `main` puede recibir cambios con mayor frecuencia y un error que pasa CI puede llegar a producción. Se reduce ejecutando lint, formato y build en CI, haciendo cambios pequeños y manteniendo una ruta de reversión. La guía `CONTRIBUTING.md` todavía describe un Git Flow simplificado con `develop`; debe alinearse con esta estrategia antes de usar esa rama como flujo obligatorio.

| Rama | Sale de | Se fusiona en | Nombre |
|---|---|---|---|
| `main` | Línea principal del repositorio | — | `main`; solo cambios listos para integración y producción |
| Rama de trabajo (convención para próximos cambios) | `main` actualizado | `main` mediante Pull Request | `feat/<tema>`, `fix/<tema>` o `docs/<tema>`; corta y eliminada tras integrar |

**Reglas.** Abrir Pull Request hacia `main` y exigir CI verde antes de integrar. `CONTRIBUTING.md` recomienda al menos una aprobación; el equipo tiene un solo miembro registrado, por lo que una aprobación independiente no está disponible actualmente. No se verificó configuración de protección de rama en GitHub; no se afirma que el requisito esté aplicado por la plataforma. Los cambios directos a `main` observados en el historial son una práctica previa y no el flujo recomendado aquí.

**Commits:** prefijos tipo Conventional Commits (`feat`, `fix`, `docs`, `style`, `chore`, `ci`), con alcance opcional recomendado: `tipo(alcance): descripción`. Ejemplo real: `feat: actualizar stock automaticamente en pedidos` (`929efeb`).

## 3. Versionado y líneas base

Se usa el formato `vMAJOR.MINOR.PATCH`: MAJOR para cambios incompatibles, MINOR para capacidades nuevas compatibles y PATCH para correcciones compatibles. Cada línea base debe ser una etiqueta Git `vX.Y.Z` sobre `main`, asociada a un commit con CI satisfactorio. No crear una etiqueta hasta que la versión esté aprobada como release.

| Línea base | Contenido | Aprobó | Fecha |
|---|---|---|---|
| `v2.1.0` | Línea base etiquetada con CI, guía de contribución, arquitectura, matriz de riesgos, higiene del repositorio y enlaces a Wiki/Projects. | No consta una aprobación formal en Git. | 2026-10-20 |

El commit desplegado más reciente al actualizar este documento es `eecda5e` (stock del carrito y reserva transaccional en pedidos); aún no tiene una nueva etiqueta de versión.

## 4. Control de cambios

**Flujo:** registrar la solicitud como Issue o tarea de GitHub Projects; asignar el `CR` siguiente; identificar archivos, historias, documentación, seguridad, datos y despliegue afectados; valorar esfuerzo y riesgo; decidir; implementar en rama corta; actualizar diagramas y Wiki; pasar CI; integrar en `main`; y crear una nueva etiqueta cuando el cambio forme parte de un release. Guardar en la tabla el enlace al Issue/PR y al commit.

**Comité:** no hay comité formal registrado. El responsable de proyecto listado en la Wiki —Johan Enrique Soto Martinez— revisa y registra la decisión. Para un equipo futuro, la decisión debe quedar aprobada por el responsable designado y, cuando haya más integrantes, por revisión de Pull Request.

**Base de cálculo:** no hay velocidad de puntos por sprint ni costo COP por sprint registrado. Los impactos monetarios y en sprints quedan **sin estimar** hasta que el equipo defina esas bases; no se convierten los cambios en cifras inventadas.

### CR-001 · Descuento automático y liberación de stock

| Campo | Respuesta |
|---|---|
| Ítems afectados | `frontend/src/components/ProductCard.jsx`, `frontend/src/pages/Checkout.jsx`, controladores y servicios de pedidos, modelo y migración de PostgreSQL, README, arquitectura y pruebas manuales; comportamiento relacionado con `HU005` y `HU009`. |
| Impacto | Puntos, sprints y COP no estimados: el proyecto no tiene velocidad ni costo por sprint documentados. |
| Riesgo | Errores en concurrencia o en la liberación podrían mostrar inventario incorrecto; el descuento y la devolución se realizan en transacciones, y CI valida lint, formato y build. No se registró una prueba E2E de base de datos para esta solicitud. |
| Decisión | Aprobada e implementada; commit `929efeb` y ajuste de formato `eecda5e`. CI y despliegue de producción finalizaron correctamente el 2026-11-22. |
| Nueva línea base | Pendiente de etiqueta de release; el código desplegado es `eecda5e`. |

### CR-002 · Incorporar GCS/SCM a la Wiki

| Campo | Respuesta |
|---|---|
| Ítems afectados | Esta página `GCS`, `Home.md` y `_Sidebar.md` de la Wiki. |
| Impacto | Puntos, sprints y COP no estimados; no hay una base de cálculo establecida. |
| Riesgo | Que la guía no coincida con el flujo real; se contrastó con las ramas, etiquetas, contribución, CI/CD y configuración del repositorio, y se anotó la discrepancia Git Flow/trunk-based. |
| Decisión | Aprobada por solicitud del responsable del proyecto; sección añadida a la Wiki como versión 1.0. |
| Nueva línea base | Página GCS, versión 1.0; revisión registrada en el historial de la Wiki. |

## 5. Ambientes y estado

| Ambiente | Rama | Versión | Estado |
|---|---|---|---|
| Desarrollo | `main` y ramas locales de trabajo | Build del commit en curso; al actualizar esta página, `eecda5e` | CI verde (lint, formato y build); el flujo local usa Docker Compose. |
| Producción | `main` | Commit `eecda5e`; última etiqueta formal `v2.1.0` | Despliegue de GitHub Actions exitoso el 2026-11-22; `/api/health` respondió `ok`. |

**Volver atrás:** revertir el commit desplegado en una rama de trabajo y fusionar el revert a `main` tras CI; el pipeline volverá a desplegar el código resultante. Para una reversión exacta de la aplicación, se puede restaurar el commit/tag anterior y desplegarlo. La migración `002_order_stock_reservation.sql` es aditiva y no se revierte automáticamente. Los datos están en el volumen Docker `postgres_data`: no usar `docker compose down -v` en producción. Si un cambio de esquema requiere reversión, preparar y revisar una migración compensatoria antes de tocar los datos.
