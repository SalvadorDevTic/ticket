# 🏗️ Arquitectura del Sistema

> Documento que describe la arquitectura técnica de Ticket-IA.

---

## Visión General

```
┌─────────────────────────────────────────────────────────────────┐
│                        TICKET-IA                                 │
├─────────────────────────────────────────────────────────────────┤
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐         │
│  │  DropZone   │───▶│   useOCR    │───▶│  TicketCard │         │
│  │  (Upload)   │    │  (Process)  │    │  (Preview)  │         │
│  └─────────────┘    └─────────────┘    └──────┬──────┘         │
│                                                │                 │
│                                                ▼                 │
│                     ┌─────────────────────────────────────┐     │
│                     │        ValidationModal              │     │
│                     │   ┌─────────┐    ┌─────────┐       │     │
│                     │   │  Image  │    │  Form   │       │     │
│                     │   │ Preview │    │ Fields  │       │     │
│                     │   └─────────┘    └─────────┘       │     │
│                     └──────────────────────┬──────────────┘     │
│                                            │                     │
│                                            ▼                     │
│                     ┌─────────────────────────────────────┐     │
│                     │           useERP                     │     │
│                     │        (Send to API)                 │     │
│                     └──────────────────────┬──────────────┘     │
│                                            │                     │
└────────────────────────────────────────────┼─────────────────────┘
                                             │
                                             ▼
                                    ┌─────────────────┐
                                    │    ERP API      │
                                    │  (Contabilidad) │
                                    └─────────────────┘
```

---

## Stack Tecnológico

| Capa | Tecnología | Versión | Justificación |
|------|------------|---------|---------------|
| **Framework** | React | 18.x | Ecosistema maduro, hooks, comunidad |
| **Lenguaje** | TypeScript | 5.x | Tipado estático, mejor DX |
| **Bundler** | Vite | 5.x | Rápido, HMR excelente |
| **Estilos** | Tailwind CSS | 3.x | Utility-first, rápido desarrollo |
| **Componentes** | shadcn/ui | latest | Componentes accesibles, personalizables |
| **Estado** | React Context + Hooks | - | Simplicidad, sin dependencias extra |

> Ver [ADR-001: Stack Tecnológico](./decisions/001-stack-tecnologico.md) para razonamiento completo.

---

## Estructura de Componentes

```
src/components/
├── ui/                    # Componentes shadcn/ui (auto-generados)
│   ├── button.tsx
│   ├── card.tsx
│   ├── dialog.tsx
│   └── ...
│
├── drop-zone.tsx          # Zona de carga de archivos
│   └── Usa: useDropzone hook
│
├── ticket-card.tsx        # Tarjeta de preview del ticket
│   └── Usa: Badge, Card de shadcn
│
├── ticket-list.tsx        # Lista de todos los tickets
│   └── Usa: TicketCard[]
│
├── ticket-form.tsx        # Formulario de campos del ticket
│   └── Usa: Input, Label de shadcn
│
├── validation-modal.tsx   # Modal de validación
│   └── Usa: Dialog, TicketForm
│
└── header.tsx             # Cabecera de la aplicación
```

---

## Estructura de Hooks

```
src/hooks/
├── use-dropzone.ts        # Gestión drag & drop
│   ├── Estados: isDragging, files
│   └── Acciones: handleDrop, removeFile
│
├── use-tickets.ts         # Estado global de tickets
│   ├── Estados: tickets, pending, validated
│   └── Acciones: add, update, validate, remove
│
├── use-ocr.ts             # Integración OCR/IA
│   ├── Estados: isProcessing, progress, error
│   └── Acciones: processImage
│
├── use-erp.ts             # Comunicación con ERP
│   ├── Estados: isSending, error
│   └── Acciones: sendInvoice
│
└── use-local-storage.ts   # Persistencia local
    └── Acciones: get, set, remove
```

---

## Flujo de Datos

```mermaid
sequenceDiagram
    participant U as Usuario
    participant DZ as DropZone
    participant OCR as useOCR
    participant TL as TicketList
    participant VM as ValidationModal
    participant ERP as useERP
    participant API as ERP API

    U->>DZ: Arrastra imagen(s)
    DZ->>OCR: processImage(file)
    OCR-->>TL: Ticket con datos extraídos
    U->>TL: Click en "Validar"
    TL->>VM: Abre modal con ticket
    U->>VM: Edita campos si necesario
    U->>VM: Click "Confirmar"
    VM->>ERP: sendInvoice(ticketData)
    ERP->>API: POST /invoices
    API-->>ERP: Response
    ERP-->>VM: Resultado
    VM-->>TL: Actualiza estado ticket
```

---

## Estados del Ticket

```mermaid
stateDiagram-v2
    [*] --> pending: Imagen cargada
    pending --> processing: OCR iniciado
    processing --> ready: OCR completado
    processing --> error: OCR fallido
    ready --> validated: Usuario confirma
    error --> ready: Campos manuales
    validated --> sent: ERP responde OK
    validated --> error: ERP responde error
    sent --> [*]
```

---

## Consideraciones de Seguridad

| Aspecto | Medida |
|---------|--------|
| API Keys | Variables de entorno (.env) |
| Imágenes | Solo procesadas en cliente |
| Tokens ERP | No expuestos en código |
| Validación | Client + Server side |

---

## Decisiones Pendientes

- [ ] Selección definitiva de servicio OCR
- [ ] Definición de endpoint ERP
- [ ] Campos exactos del ticket
