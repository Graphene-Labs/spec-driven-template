# Guía Spec-Driven 2.2

## Introducción

Esta guía define el sistema Spec-Driven 2.2 para estructurar especificaciones de diseño (`design.md`) de manera consistente y práctica. Las plantillas están pensadas para cubrir los casos más frecuentes y ofrecer un punto de partida sólido.

**Importante:** Estas plantillas no son rígidas ni absolutas. Cada organización, equipo o producto tiene su propio contexto técnico, restricciones arquitectónicas y objetivos de negocio. La estructura final del diseño debe adaptarse a esas necesidades específicas.

---

## 2.1 component.md - Componente Reutilizable

### Cuándo usar:
- Creas un componente UI reutilizable
- NO tiene lógica de negocio compleja
- NO maneja rutas
- Es parte del design system
- Va en `src/common/components/[nombre]/`

### Ejemplos:
- Button con variantes
- Input con validación
- Modal genérico
- Card reutilizable
- Dropdown personalizado

### Incluye:
✅ Props y tipos  
✅ Variantes visuales  
✅ Estados (hover, disabled, loading)  
✅ Accesibilidad básica  
✅ Storybook/ejemplos de uso

### NO uses para:
❌ Si tiene lógica de negocio → usa `feature.md`  
❌ Si maneja rutas → usa `feature.md`  
❌ Si conecta con APIs → usa `feature.md`

---

## 2.2 api-integration.md - Integración de API (Solo Backend)

### Cuándo usar:
- Integras una API o servicio externo
- Solo creas el service layer
- NO creas UI nueva
- NO creas rutas nuevas
- Va en `src/common/services/[nombre]/`

### Ejemplos:
- Integrar Stripe para pagos
- Conectar servicio de notificaciones push
- Agregar API de geolocalización
- Integrar servicio de analytics
- Conectar WebSocket para chat

### NO uses para:
❌ Si también creas la UI → usa `feature.md`  
❌ Si es parte de un feature más grande → usa `feature.md`

---

## 2.3 feature.md - Feature Completo (Full Stack)

### Cuándo usar:
- Construyes funcionalidad completa de principio a fin
- Incluye: Componentes + APIs + Rutas + Estado
- Tiene lógica de negocio
- Maneja múltiples interacciones
- Va en `src/features/[nombre]/`

### Ejemplos:
- Sistema de bonos (activar, cancelar, ver historial)
- Flujo de depósitos (formulario, confirmación, tracking)
- Perfil de usuario (ver, editar, cambiar contraseña)
- Sistema de retiros completo
- Dashboard de transacciones

### Incluye:
✅ Múltiples componentes  
✅ Hooks personalizados  
✅ Services para APIs  
✅ Rutas y navegación  
✅ State management (local + global)  
✅ Validaciones y errores

---

## 2.4 migration.md - Migración Técnica

### Cuándo usar:
- Cambias de una tecnología a otra
- NO agregas funcionalidad nueva
- Hay breaking changes
- Necesitas plan de rollout

### Ejemplos:
- MUI → Shadcn/ui
- Class components → Hooks
- REST → GraphQL
- JavaScript → TypeScript
- Webpack → Vite

---

## 2.5 refactor.md - Refactorización

### Cuándo usar:
- Mejoras código existente
- NO cambias funcionalidad
- NO agregas features nuevas
- Mejoras: performance, mantenibilidad, testabilidad

### Ejemplos:
- Extraer lógica a custom hooks
- Simplificar componente complejo
- Optimizar renders
- Aplicar patrones de diseño
- Reducir duplicación de código

---



## Árbol de Decisión

```
¿Qué estás construyendo?
│
├─ ¿Es un componente UI reutilizable sin lógica de negocio?
│  └─ SÍ → component.md
│
├─ ¿Solo integras un servicio/API externo sin UI?
│  └─ SÍ → api-integration.md
│
├─ ¿Es funcionalidad completa con UI + Backend + Rutas?
│  └─ SÍ → feature.md
│
├─ ¿Cambias de tecnología sin agregar features?
│  └─ SÍ → migration.md
│
└─ ¿Mejoras código existente sin cambiar funcionalidad?
   └─ SÍ → refactor.md
```

---

## Ubicación de Archivos

```
src/
├── common/
│   ├── components/          # component.md
│   │   └── [nombre]/
│   └── services/            # api-integration.md
│       └── [nombre]/
└── features/                # feature.md
    └── [nombre]/
```

---

## Principios Clave

1. **Claridad sobre rigidez**: Las plantillas son guías, no camisas de fuerza
2. **Contexto primero**: Adapta según tu equipo y producto
3. **Consistencia**: Usa la misma plantilla para casos similares
4. **Evolución**: Las plantillas pueden mejorar con el tiempo

---

## Notas Finales

Este sistema está diseñado para:
- Reducir ambigüedad en especificaciones
- Facilitar la comunicación entre equipos
- Acelerar el desarrollo con estructura clara
- Mantener consistencia en el codebase

Recuerda: **La mejor plantilla es la que tu equipo entiende y usa consistentemente**.
