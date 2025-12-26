# Servicio OCR

> **Estado**: 🟡 Pendiente de decisión  
> **Última actualización**: 2024-12-26

---

## Descripción

Documentación del servicio de OCR/IA para reconocimiento de campos en tickets.

---

## Servicio Seleccionado

| Campo | Valor |
|-------|-------|
| **Servicio** | `[ PENDIENTE ]` |
| **Tipo** | `[ Local / API ]` |
| **API Key** | `[ PENDIENTE si aplica ]` |

---

## Interfaz del Servicio

```typescript
// src/services/ocr-service.ts

interface OCRResult {
  data: Partial<TicketData>;
  confidence: number;  // 0-100
  rawText?: string;
}

interface OCRService {
  processImage(file: File): Promise<OCRResult>;
  isAvailable(): boolean;
}
```

---

## Campos a Extraer

| Campo | Patrones de búsqueda | Tipo |
|-------|---------------------|------|
| Número factura | `Factura:`, `Nº`, `Invoice` | string |
| Fecha | `Fecha:`, `Date`, formatos dd/mm/yyyy | date |
| Proveedor | Cabeceras, logos | string |
| NIF/CIF | Formato español X0000000X | string |
| Base imponible | `Base`, `Subtotal` | number |
| IVA | `IVA`, `%`, `21%` | number |
| Total | `Total`, `Importe` | number |

---

## Implementaciones

### Mock (Desarrollo)

```typescript
class MockOCRService implements OCRService {
  async processImage(file: File): Promise<OCRResult> {
    // Simula delay de procesamiento
    await new Promise(r => setTimeout(r, 1500));
    
    return {
      data: {
        invoiceNumber: "FAC-2024-001234",
        issueDate: "2024-12-26",
        supplierName: "Proveedor Demo S.L.",
        supplierTaxId: "B12345678",
        taxBase: 100.00,
        taxRate: 21,
        taxAmount: 21.00,
        total: 121.00,
        description: "Servicios profesionales"
      },
      confidence: 85
    };
  }
}
```

### Tesseract.js

```typescript
class TesseractOCRService implements OCRService {
  async processImage(file: File): Promise<OCRResult> {
    const worker = await createWorker('spa');
    const { data: { text } } = await worker.recognize(file);
    await worker.terminate();
    
    // Post-procesamiento para extraer campos
    return this.parseTicketText(text);
  }
}
```

### OpenAI Vision

```typescript
class OpenAIOCRService implements OCRService {
  async processImage(file: File): Promise<OCRResult> {
    const base64 = await this.fileToBase64(file);
    
    const response = await openai.chat.completions.create({
      model: "gpt-4-vision-preview",
      messages: [{
        role: "user",
        content: [
          { type: "text", text: "Extrae los campos de esta factura en JSON..." },
          { type: "image_url", image_url: { url: base64 } }
        ]
      }]
    });
    
    return JSON.parse(response.choices[0].message.content);
  }
}
```

---

## Configuración

### Variables de Entorno

```env
# .env
VITE_OCR_SERVICE=mock|tesseract|openai|google
VITE_OPENAI_API_KEY=sk-...  # Si usa OpenAI
```

---

## Métricas de Confianza

| Rango | Significado | Acción UI |
|-------|-------------|-----------|
| 90-100% | Alta confianza | Badge verde |
| 70-89% | Media confianza | Badge amarillo |
| 0-69% | Baja confianza | Badge rojo, revisar |

---

## Notas

- [ ] Decidir servicio a usar
- [ ] Configurar API keys si aplica
- [ ] Probar con tickets reales
