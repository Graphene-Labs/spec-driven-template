# Plantillas de Design

Esta carpeta contiene plantillas organizadas por **ALCANCE** del trabajo. Elige según qué tan grande es lo que vas a construir.

---

## 🎯 Plantillas por Alcance

### 🔹 ALCANCE PEQUEÑO

#### `component.md` - Componente UI Aislado
**Cuándo usar:**
- Creas UN solo componente reutilizable
- NO toca APIs
- NO toca rutas
- NO tiene lógica de negocio compleja
- Va en `src/components/ui/`

**Ejemplos:**
- DatePicker personalizado
- Tooltip con animaciones
- Card de producto
- Badge de status
- Avatar con fallback

**NO uses para:**
- ❌ Formularios completos con validación → usa `feature.md`
- ❌ Componentes que llaman APIs → usa `feature.md`
- ❌ Páginas completas → usa `landing.md` o `feature.md`

---

### 🔸 ALCANCE MEDIO

#### `api-integration.md` - Integración de API (Solo Backend)
**Cuándo usar:**
- Integras una API o servicio externo
- Solo creas el service layer
- NO creas UI nueva
- NO creas rutas nuevas
- Va en `src/common/services/[nombre]/`

**Ejemplos:**
- Integrar Stripe para pagos
- Conectar servicio de notificaciones push
- Agregar API de geolocalización
- Integrar servicio de analytics
- Conectar WebSocket para chat

**NO uses para:**
- ❌ Si también creas la UI → usa `feature.md`
- ❌ Si es parte de un feature más grande → usa `feature.md`

---

#### `landing.md` - Página Landing (Solo Frontend)
**Cuándo usar:**
- Creas una página de marketing/contenido
- Mucho diseño visual, poca lógica
- NO tiene formularios complejos
- NO maneja estado complejo
- Puede llamar APIs simples (ej: newsletter)
- Va en `src/pages/[nombre].tsx`

**Ejemplos:**
- Homepage
- Página de promoción Black Friday
- Landing de campaña publicitaria
- Página "Sobre Nosotros"
- Términos y condiciones con diseño

**NO uses para:**
- ❌ Páginas con lógica compleja → usa `feature.md`
- ❌ Dashboards o apps → usa `feature.md`

---

### 🔶 ALCANCE GRANDE

#### `feature.md` - Feature Completo (Full Stack)
**Cuándo usar:**
- Construyes funcionalidad completa de principio a fin
- Incluye: Componentes + APIs + Rutas + Estado
- Tiene lógica de negocio
- Maneja múltiples interacciones
- Va en `src/features/[nombre]/`

**Ejemplos:**
- Sistema de bonos (activar, cancelar, ver historial)
- Flujo de depósitos (formulario, confirmación, tracking)
- Perfil de usuario (ver, editar, cambiar contraseña)
- Sistema de retiros completo
- Dashboard de transacciones

**Incluye:**
- ✅ Múltiples componentes
- ✅ Hooks personalizados
- ✅ Services para APIs
- ✅ Rutas y navegación
- ✅ State management (local + global)
- ✅ Validaciones y errores

---

### ⚙️ ALCANCE TÉCNICO

#### `migration.md` - Migración Técnica
**Cuándo usar:**
- Cambias de una tecnología a otra
- NO agregas funcionalidad nueva
- Hay breaking changes
- Necesitas plan de rollout

**Ejemplos:**
- MUI → Shadcn/ui
- Class components → Hooks
- REST → GraphQL
- JavaScript → TypeScript
- Webpack → Vite

---

#### `refactor.md` - Refactorización
**Cuándo usar:**
- Mejoras código existente
- NO cambias funcionalidad
- NO agregas features nuevas
- Mejoras: performance, mantenibilidad, testabilidad

**Ejemplos:**
- Extraer lógica a custom hooks
- Simplificar componente complejo
- Optimizar renders
- Aplicar patrones de diseño
- Reducir duplicación de código

---

## 📊 Tabla de Decisión Rápida

| ¿Qué vas a hacer? | Plantilla |
|-------------------|-----------|
| Un botón reutilizable | `component.md` |
| Integrar API de Stripe (sin UI) | `api-integration.md` |
| Página de promoción | `landing.md` |
| Sistema completo de retiros | `feature.md` |
| Cambiar de MUI a Shadcn | `migration.md` |
| Optimizar componente existente | `refactor.md` |

---

## 🚀 Cómo Usar

1. **Identifica el alcance** de tu trabajo
2. **Elige la plantilla** correspondiente
3. **Copia el contenido** a tu `design.md`
4. **Rellena los placeholders** `[como este]`
5. **Elimina secciones** que no apliquen
6. **Agrega secciones** si necesitas más

### Ejemplo en tu spec:

```markdown
# Design

> **Plantilla Base**: feature (Alcance Grande)

[Aquí pegas y llenas la plantilla de feature.md]
```

---

## 💡 Reglas de Oro

1. **Si dudas entre dos plantillas**, elige la de mayor alcance
2. **Si tu trabajo crece**, cambia a una plantilla más grande
3. **Puedes combinar plantillas** en specs muy grandes (ej: feature + api-integration)
4. **Elimina secciones** que no uses, no las dejes vacías
