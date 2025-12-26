# ADR-001: Stack Tecnológico

> **Estado**: ✅ Aprobado  
> **Fecha**: 2024-12-26  
> **Decisores**: Usuario + AI Assistant

---

## Contexto

Necesitamos elegir el stack tecnológico para desarrollar Ticket-IA, una aplicación web para gestionar tickets/facturas con reconocimiento por IA.

### Requisitos clave:

1. **Desarrollo rápido** - Prototipo funcional en poco tiempo
2. **Mantenibilidad** - Código limpio y bien estructurado
3. **UX Premium** - Diseño moderno y atractivo
4. **Tipado** - Reducir errores en tiempo de desarrollo
5. **Componentes** - Biblioteca de UI consistente

---

## Decisión

| Tecnología | Elección | Alternativas consideradas |
|------------|----------|---------------------------|
| **Framework** | React 18 | Vue 3, Svelte, Angular |
| **Lenguaje** | TypeScript | JavaScript |
| **Bundler** | Vite | Create React App, Next.js |
| **CSS** | Tailwind CSS | CSS Modules, Styled Components |
| **UI Library** | shadcn/ui | Radix, Chakra, MUI |

---

## Razonamiento

### React 18

**Por qué sí:**
- Ecosistema maduro y amplia comunidad
- Hooks para lógica reutilizable
- Concurrent features para mejor UX
- El usuario tiene experiencia previa (basado en proyectos anteriores)

**Por qué no otras:**
- Vue/Svelte: Menos experiencia del equipo
- Angular: Overhead para proyecto de este tamaño

### TypeScript

**Por qué sí:**
- Tipos para los datos del ticket previenen errores
- Mejor autocompletado y documentación inline
- Refactoring más seguro
- Estándar en la industria

**Trade-offs:**
- Configuración inicial adicional
- Curva de aprendizaje menor

### Vite

**Por qué sí:**
- HMR instantáneo (mejor DX)
- Build rápido con esbuild
- Configuración mínima
- Soporte nativo TypeScript

**Por qué no Next.js:**
- No necesitamos SSR/SSG
- Aplicación puramente client-side
- Menor complejidad

### Tailwind CSS

**Por qué sí:**
- Desarrollo rápido con utilities
- Consistencia en diseño
- PurgeCSS integrado (bundle pequeño)
- Excelente para componentes custom
- **Solicitado explícitamente por el usuario**

### shadcn/ui

**Por qué sí:**
- Componentes accesibles (basado en Radix)
- Código copiado, no dependencia
- Totalmente personalizable
- Integración nativa con Tailwind
- **Solicitado explícitamente por el usuario**

**Por qué no otras:**
- MUI: Estilo opinionado, difícil personalizar
- Chakra: Más peso, menos control
- Headless UI: Menos componentes

---

## Consecuencias

### Positivas

- ✅ Desarrollo rápido con componentes pre-hechos
- ✅ Código tipado reduce bugs
- ✅ Fácil de mantener y escalar
- ✅ UX premium con poco esfuerzo

### Negativas

- ⚠️ Requiere Node.js y npm
- ⚠️ Bundle inicial puede ser grande (mitigado con code splitting)

### Riesgos

- 🔸 Dependencia de actualizaciones de shadcn/ui
- 🔸 Tailwind puede generar clases redundantes (mitigado con PurgeCSS)

---

## Referencias

- [React 18 Release Notes](https://react.dev/blog/2022/03/29/react-v18)
- [Vite Documentation](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [shadcn/ui](https://ui.shadcn.com/)
