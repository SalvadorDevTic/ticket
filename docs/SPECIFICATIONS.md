# 📋 Especificaciones del Proyecto

> Documento vivo con todas las especificaciones técnicas y requisitos del sistema.

---

## 1. Servicio de OCR/IA

> Configuración del servicio para reconocer texto en las imágenes de tickets.

| Campo | Valor |
|-------|-------|
| **Servicio elegido** | ✅ Ollama + LLaVA (contenedor Docker) |
| **Endpoint** | `http://localhost:11434/api/generate` |
| **Modelo** | `llava` |

### Setup

```bash
docker run -d -v ollama:/root/.ollama -p 11434:11434 --name ollama ollama/ollama
docker exec -it ollama ollama pull llava
```

### Decisión documentada

Ver [ADR-002: Servicio OCR](./decisions/002-servicio-ocr.md) para razonamiento completo.

---

## 2. APIs del Sistema

> El sistema utiliza 3 APIs principales.

### API 1: Lectura del Ticket por IA (OpenAI Vision)

| Campo | Valor |
|-------|-------|
| **Servicio** | OpenAI Vision API |
| **Modelo** | `gpt-4o` |
| **Propósito** | Extraer campos del ticket de la imagen |

**Request:**
```typescript
// Enviar imagen en base64 a OpenAI
{
  model: "gpt-4o",
  messages: [{
    role: "user",
    content: [
      { type: "text", text: "Extrae los campos del ticket..." },
      { type: "image_url", image_url: { url: "data:image/jpeg;base64,..." } }
    ]
  }]
}
```

---

### API 2: Upload de Imagen al Sistema

| Campo | Valor |
|-------|-------|
| **Endpoint** | `POST /api/tickets/upload` |
| **Propósito** | Subir imagen del ticket al sistema |
| **Autenticación** | Bearer Token |

**Request:**
```typescript
// FormData con la imagen
{
  image: File,           // Imagen del ticket
  expenseType: string,   // Categoría del gasto
  projectCode: string    // Código del proyecto (opcional)
}
```

**Response:**
```json
{
  "ticketId": "uuid-xxxx-xxxx",
  "imageUrl": "https://storage.example.com/tickets/uuid.jpg",
  "status": "pending_validation"
}
```

---

### API 3: Envío de Ticket Validado

| Campo | Valor |
|-------|-------|
| **Endpoint** | `POST /api/tickets/validate` |
| **Propósito** | Enviar ticket validado al ERP |
| **Autenticación** | Bearer Token |

**Request:**
```json
{
  "ticketId": "uuid-xxxx-xxxx",
  "amount": "121.00",
  "currency": "EUR",
  "date": "2024-12-26",
  "projectCode": "PRJ-001",
  "comment": "Transporte"
}
```

**Response:**
```json
{
  "success": true,
  "erpReference": "EXP-2024-001234",
  "message": "Gasto registrado correctamente"
}
```

---

## 3. Campos del Ticket

> Campos que maneja el sistema.

### Campos extraídos por IA

| Campo | Tipo | Descripción | Obligatorio |
|-------|------|-------------|-------------|
| `amount` | string | Importe del ticket (ej: "121.00") | ✅ Sí |
| `currency` | string | Moneda (ej: "EUR", "USD") | ✅ Sí |
| `date` | string | Fecha del ticket (YYYY-MM-DD) | ✅ Sí |

### Campos seleccionados por el usuario

| Campo | Tipo | Descripción | Origen | Obligatorio |
|-------|------|-------------|--------|-------------|
| `projectCode` | string | Código del proyecto | Selector (mock de proyectos) | ❌ No |
| `comment` | string | Categoría del gasto | Selector (mock de categorías) | ✅ Sí |

### Categorías de Gasto (para `comment`)

> Se seleccionan de un mock y se envían como valor de `comment`.

| Valor | Descripción |
|-------|-------------|
| `Dieta` | 🍽️ Gastos de comida |
| `Transporte` | 🚗 Desplazamientos |
| `Invitación cliente` | 🤝 Comidas/eventos con clientes |
| `Alojamiento` | 🏨 Hotel/hospedaje |
| `Material` | 📦 Suministros/material |
| `Otros` | 📋 Otros gastos |

---

## 4. Datos Mock para Desarrollo

### Proyectos de ejemplo

```typescript
const mockProjects = [
  { code: "PRJ-001", name: "Proyecto Alpha" },
  { code: "PRJ-002", name: "Proyecto Beta" },
  { code: "PRJ-003", name: "Proyecto Gamma" },
  { code: "INTERNAL", name: "Interno" }
];
```

### Categorías de gasto

```typescript
const mockExpenseCategories = [
  { value: "Dieta", label: "🍽️ Dieta" },
  { value: "Transporte", label: "🚗 Transporte" },
  { value: "Invitación cliente", label: "🤝 Invitación cliente" },
  { value: "Alojamiento", label: "🏨 Alojamiento" },
  { value: "Material", label: "📦 Material" },
  { value: "Otros", label: "📋 Otros" }
];
```

### Respuesta mock de OCR

```typescript
const mockOCRResponse = {
  amount: "45.50",
  currency: "EUR",
  date: "2024-12-26",
  confidence: 92
};
```

### Respuesta mock de validación

```typescript
const mockValidationResponse = {
  success: true,
  erpReference: "EXP-2024-" + Date.now(),
  message: "Gasto registrado correctamente"
};
```

---

## 5. Validaciones de Negocio

| Campo | Regla de validación |
|-------|---------------------|
| `amount` | Debe ser número válido > 0 |
| `currency` | Valores: EUR, USD, GBP |
| `date` | No puede ser futura, formato YYYY-MM-DD |
| `expenseType` | Debe ser una categoría válida |
| `projectCode` | Opcional, validar contra lista de proyectos |

---

## 5. Configuración de la Aplicación

| Configuración | Valor |
|---------------|-------|
| **Formatos permitidos** | JPG, PNG, PDF (por defecto) |
| **Tamaño máximo archivo** | 10MB (por defecto) |
| **Máx. archivos simultáneos** | 10 (por defecto) |
| **Persistencia localStorage** | Sí (por defecto) |

---

## 6. Respuesta del ERP

### Respuesta exitosa esperada

```json
{
  "status": "[ PENDIENTE ]",
  "body": {}
}
```

### Respuesta de error esperada

```json
{
  "status": "[ PENDIENTE ]",
  "body": {}
}
```

---

## ✅ Checklist de Completitud

- [x] Servicio de OCR seleccionado (OpenAI Vision)
- [x] URL y autenticación del ERP (Mock para desarrollo)
- [x] Campos del ticket confirmados
- [x] Estructura del payload definida
- [x] Validaciones especificadas
