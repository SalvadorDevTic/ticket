# Integración con ERP

> **Estado**: 🟡 Pendiente de configuración  
> **Última actualización**: 2024-12-26

---

## Descripción

Documentación de la API del ERP para enviar tickets/facturas validados.

---

## Endpoint

| Campo | Valor |
|-------|-------|
| **Base URL** | `[ PENDIENTE ]` |
| **Endpoint** | `[ PENDIENTE ]` |
| **Método** | `POST` |
| **Content-Type** | `application/json` |

---

## Autenticación

| Tipo | Valor |
|------|-------|
| **Método** | `[ PENDIENTE: Bearer, API Key, Basic ]` |
| **Header** | `[ PENDIENTE ]` |
| **Token/Key** | `[ PENDIENTE - almacenar en .env ]` |

---

## Request

### Headers

```http
POST /api/invoices HTTP/1.1
Host: [ PENDIENTE ]
Content-Type: application/json
Authorization: [ PENDIENTE ]
```

### Body

```json
{
  "// TODO": "Definir estructura del payload"
}
```

---

## Response

### Éxito (2xx)

```json
{
  "// TODO": "Definir estructura de respuesta exitosa"
}
```

### Error (4xx/5xx)

```json
{
  "// TODO": "Definir estructura de respuesta de error"
}
```

---

## Códigos de Error

| Código | Significado | Acción |
|--------|-------------|--------|
| 400 | Bad Request | Revisar datos enviados |
| 401 | Unauthorized | Verificar token |
| 403 | Forbidden | Sin permisos |
| 500 | Server Error | Reintentar |

---

## Implementación

```typescript
// src/services/erp-service.ts

interface ERPConfig {
  baseUrl: string;
  apiKey: string;
}

class ERPService {
  async sendInvoice(data: TicketData): Promise<ERPResponse> {
    // Implementación pendiente de definir endpoint
  }
}
```

---

## Variables de Entorno

```env
# .env
VITE_ERP_BASE_URL=[ PENDIENTE ]
VITE_ERP_API_KEY=[ PENDIENTE ]
```

---

## Testing

### Mock para desarrollo

```typescript
// Mock response para desarrollo sin ERP real
const mockERPResponse = {
  success: true,
  invoiceId: "INV-2024-001",
  message: "Factura registrada correctamente"
};
```

---

## Notas

- [ ] Pendiente de recibir documentación del ERP
- [ ] Considerar rate limiting
- [ ] Implementar retry en caso de error temporal
