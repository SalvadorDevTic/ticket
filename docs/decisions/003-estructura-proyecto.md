# ADR-003: Estructura del Proyecto

> **Estado**: ✅ Aprobado  
> **Fecha**: 2024-12-26  
> **Decisores**: Usuario + AI Assistant

---

## Contexto

Definir la estructura de carpetas y organización del código para mantener el proyecto escalable y mantenible.

---

## Decisión

Estructura basada en **feature-first** combinado con separación por **tipo de archivo**:

```
Ticket-IA/
├── docs/                     # 📚 Documentación del proyecto
│   ├── README.md
│   ├── SPECIFICATIONS.md
│   ├── ARCHITECTURE.md
│   ├── decisions/            # ADRs
│   ├── api/                  # Docs de APIs
│   └── guides/               # Guías de desarrollo
│
├── src/
│   ├── components/           # 🧩 Componentes React
│   │   ├── ui/               # Componentes shadcn/ui
│   │   └── [feature].tsx     # Componentes de negocio
│   │
│   ├── hooks/                # 🪝 Hooks personalizados
│   │   └── use-[name].ts
│   │
│   ├── services/             # 🔌 Servicios externos
│   │   ├── ocr-service.ts
│   │   └── erp-service.ts
│   │
│   ├── context/              # 🌐 Context API
│   │   └── ticket-context.tsx
│   │
│   ├── types/                # 📝 Tipos TypeScript
│   │   ├── ticket.ts
│   │   └── api.ts
│   │
│   ├── lib/                  # 🛠️ Utilidades (shadcn)
│   │   └── utils.ts
│   │
│   ├── App.tsx               # 🏠 Componente raíz
│   ├── main.tsx              # 🚀 Entry point
│   └── index.css             # 🎨 Estilos globales
│
├── public/                   # 📁 Assets estáticos
├── .env                      # 🔐 Variables de entorno
├── .env.example              # 📋 Plantilla de .env
├── components.json           # ⚙️ Config shadcn
├── tailwind.config.js        # 🎨 Config Tailwind
├── tsconfig.json             # 📝 Config TypeScript
├── vite.config.ts            # ⚡ Config Vite
├── package.json
└── README.md
```

---

## Razonamiento

### Separación `docs/` fuera de `src/`

**Por qué:**
- Documentación no se compila
- Fácil de navegar para desarrollo
- Puede evolucionar independiente del código
- Sirve como "hoja de ruta" del proyecto

### Carpeta `components/ui/` para shadcn

**Por qué:**
- Convención de shadcn/ui
- Separa componentes genéricos de componentes de negocio
- Fácil de actualizar componentes base

### Hooks en carpeta dedicada

**Por qué:**
- Lógica reutilizable separada de UI
- Fácil de testear
- Nomenclatura consistente `use-[name].ts`

### Services para integraciones externas

**Por qué:**
- Aísla la lógica de comunicación con APIs
- Fácil de mockear en tests
- Cambiar implementación sin afectar hooks

### Types separados

**Por qué:**
- Tipos compartidos entre múltiples archivos
- Documentación implícita del dominio
- Fácil de mantener y extender

---

## Convenciones de Nombres

| Tipo | Convención | Ejemplo |
|------|------------|---------|
| Componentes | kebab-case archivo, PascalCase export | `ticket-card.tsx` → `TicketCard` |
| Hooks | kebab-case con prefijo use- | `use-dropzone.ts` |
| Types | PascalCase | `Ticket`, `TicketData` |
| Services | kebab-case con sufijo -service | `ocr-service.ts` |
| Utilidades | kebab-case | `validators.ts` |

---

## Consecuencias

### Positivas

- ✅ Estructura clara y predecible
- ✅ Fácil de navegar para nuevos developers
- ✅ Escalable para futuras features
- ✅ Compatible con convenciones de shadcn/ui

### Negativas

- ⚠️ Puede requerir refactor si crece mucho (añadir features/)

---

## Referencias

- [React TypeScript Cheatsheet](https://react-typescript-cheatsheet.netlify.app/)
- [shadcn/ui Installation](https://ui.shadcn.com/docs/installation)
