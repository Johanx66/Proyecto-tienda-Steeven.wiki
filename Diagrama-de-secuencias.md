<img src="https://github.com/user-attachments/assets/e53d9bcf-45db-414e-875e-a1fb296b6e05" alt="Pedido Verification Workflow" width="800" />

---

## Flujo actual — Confirmación de pedido por correo electrónico

```mermaid
sequenceDiagram
    autonumber
    actor Cliente
    participant FE as Frontend (React)
    participant API as Backend (Express)
    participant DB as PostgreSQL
    participant Mail as Nodemailer (SMTP)

    Cliente->>FE: Finaliza la compra (checkout)
    FE->>API: POST /api/pedidos
    API->>DB: BEGIN
    API->>DB: Valida stock (SELECT ... FOR UPDATE)
    API->>DB: Crea pedido (estado PENDIENTE_VERIFICACION) + detalle
    API->>DB: COMMIT
    API->>DB: Crea token de verificación (expira_en = NOW() + TTL)
    API->>Mail: sendOrderConfirmation(order, user, token)
    Mail-->>Cliente: Correo con enlaces Autorizar / Reportar fraude
    API-->>FE: 201 Created (pedido)
    FE-->>Cliente: Modal "Confirmación por Correo en Curso"

    alt Cliente autoriza
        Cliente->>API: GET /api/orders/confirm?token=...&action=approve
        API->>DB: Valida token y expiración
        API->>DB: BEGIN; pedido -> CONFIRMADO; descuenta stock; COMMIT
        API-->>Cliente: Página "¡Pedido confirmado!"
    else Cliente reporta fraude
        Cliente->>API: GET /api/orders/confirm?token=...&action=reject
        API->>DB: pedido -> CANCELADO_FRAUDE + alerta de seguridad
        API-->>Cliente: Página "Pedido cancelado"
    else Token expirado / ya usado
        API-->>Cliente: Página informativa (no altera el pedido)
    end

    FE->>API: Consulta estado del pedido (polling)
    API-->>FE: Estado actualizado
```

### Estados del pedido

`PENDIENTE_VERIFICACION` → `CONFIRMADO` → `DESPACHADO`
Salidas: `CANCELADO_FRAUDE` (cliente reporta fraude) · `NO_CONFIRMADO` (enlace no utilizado).
