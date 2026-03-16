# Design Patterns - Spec-Driven Development

Este skill documenta los patrones de diseño disponibles en las templates de design para Spec-Driven Development.

## Propósito

Las templates de design definen **CÓMO** debe estructurarse el sistema. Cada template está optimizada para un alcance específico de trabajo y sigue patrones establecidos que aseguran consistencia y completitud.

## Selección de Template

La elección de template depende del **ALCANCE** del trabajo:

### Matriz de Decisión

| Alcance | Template | Cuándo Usar |
|---------|----------|-------------|
| **Pequeño** | `component.md` | Un componente UI aislado, sin APIs ni rutas |
| **Medio** | `api-integration.md` | Integración de API/servicio, solo backend |
| **Medio** | `landing.md` | Página de contenido/marketing, solo frontend |
| **Grande** | `feature.md` | Feature completo: componentes + APIs + rutas + estado |
| **Técnico** | `migration.md` | Cambio de tecnología con breaking changes |
| **Técnico** | `refactor.md` | Mejora de código sin cambiar funcionalidad |

### Regla de Oro
**Si dudas entre dos templates, elige la de mayor alcance.**

---

## Patrón 1: Component (Alcance Pequeño)

**Template**: `.kiro/templates/design/component.md`

### Cuándo Usar
- Creas UN solo componente reutilizable
- NO toca APIs
- NO toca rutas
- NO tiene lógica de negocio compleja
- Va en `src/components/ui/`

### Estructura del Patrón
```
components/[nombre]/
├── [Nombre].tsx           # Componente principal
├── [Nombre].module.scss   # Estilos (si necesario)
├── [Nombre].types.ts      # TypeScript types
└── index.ts               # Barrel export
```

### Elementos Clave
1. **Props/API del Componente**: Interface TypeScript con todas las props
2. **Estados Internos**: Estados locales del componente
3. **Dependencias**: Shadcn/ui, hooks, utils necesarios
4. **Estilos**: Tailwind classes + SCSS module para casos especiales
5. **Variantes**: Diferentes versiones del componente (primary/secondary, sm/md/lg)
6. **Accesibilidad**: ARIA labels, navegación por teclado, screen readers
7. **Testing**: Unit tests, visual regression, accessibility tests

### Ejemplos de Uso
- DatePicker personalizado
- Tooltip con animaciones
- Card de producto
- Badge de status
- Avatar con fallback

### NO Usar Para
- ❌ Formularios completos con validación → usa `feature.md`
- ❌ Componentes que llaman APIs → usa `feature.md`
- ❌ Páginas completas → usa `landing.md` o `feature.md`

---

## Patrón 2: API Integration (Alcance Medio)

**Template**: `.kiro/templates/design/api-integration.md`

### Cuándo Usar
- Integras una API o servicio externo
- Solo creas el service layer
- NO creas UI nueva
- NO creas rutas nuevas
- Va en `src/common/services/[nombre]/`

### Estructura del Patrón
```
src/common/services/[nombre]/
├── [nombre]Client.ts      # Cliente HTTP (axios/fetch)
├── [nombre]Service.ts     # Lógica de negocio
├── types.ts               # TypeScript interfaces
└── index.ts               # Barrel exports
```

### Elementos Clave
1. **API Overview**: Base URL, versión, autenticación, rate limits
2. **Endpoints**: Request/Response types, headers, errores posibles
3. **Cliente HTTP**: Configuración, interceptors, retry logic
4. **Autenticación**: Obtención de token, storage, refresh strategy
5. **Transformación de Datos**: Request/response transformers
6. **Manejo de Errores**: Network errors, API errors, validation errors
7. **Caché y Estado**: TanStack Query configuration, invalidación
8. **Hooks Personalizados**: useQuery y useMutation wrappers
9. **Testing**: Mocking con MSW, test cases para success/error/retry
10. **Seguridad**: Validación, sanitización, secrets management

### Ejemplos de Uso
- Integrar Stripe para pagos
- Conectar servicio de notificaciones push
- Agregar API de geolocalización
- Integrar servicio de analytics
- Conectar WebSocket para chat

### NO Usar Para
- ❌ Si también creas la UI → usa `feature.md`
- ❌ Si es parte de un feature más grande → usa `feature.md`

---

## Patrón 3: Landing (Alcance Medio)

**Template**: `.kiro/templates/design/landing.md`

### Cuándo Usar
- Creas una página de marketing/contenido
- Mucho diseño visual, poca lógica
- NO tiene formularios complejos
- NO maneja estado complejo
- Puede llamar APIs simples (ej: newsletter)
- Va en `src/pages/[nombre].tsx`

### Estructura del Patrón
```
src/pages/[nombre].tsx     # Página principal
public/images/[carpeta]/   # Assets de la página
```

### Elementos Clave
1. **Estructura de la Página**: Hero, contenido principal, secciones secundarias, footer/CTA
2. **Assets**: Imágenes, iconos, fonts necesarios
3. **Responsive Design**: Breakpoints mobile/tablet/desktop
4. **SEO/Meta Tags**: Title, description, Open Graph tags
5. **Performance**: Lazy loading, code splitting, optimización de assets
6. **Analytics**: GTM events, tracking de conversiones
7. **Animaciones**: Framer Motion, efectos de entrada/scroll/hover
8. **Formularios**: Validación con React Hook Form + Zod (si aplica)

### Ejemplos de Uso
- Homepage
- Página de promoción Black Friday
- Landing de campaña publicitaria
- Página "Sobre Nosotros"
- Términos y condiciones con diseño

### NO Usar Para
- ❌ Páginas con lógica compleja → usa `feature.md`
- ❌ Dashboards o apps → usa `feature.md`

---

## Patrón 4: Feature (Alcance Grande)

**Template**: `.kiro/templates/design/feature.md`

### Cuándo Usar
- Construyes funcionalidad completa de principio a fin
- Incluye: Componentes + APIs + Rutas + Estado
- Tiene lógica de negocio
- Maneja múltiples interacciones
- Va en `src/features/[nombre]/`

### Estructura del Patrón
```
features/[nombre]/
├── components/          # Componentes específicos del feature
├── hooks/              # Hooks personalizados
├── services/           # Lógica de API y negocio
├── types/              # TypeScript types
├── utils/              # Utilidades del feature
└── index.ts            # Barrel exports
```

### Elementos Clave
1. **Alcance del Feature**: Lista de qué incluye (componentes, APIs, rutas, state)
2. **Componentes del Feature**: 
   - Componentes nuevos a crear
   - Componentes reutilizables del design system
   - Componentes de otros features
3. **Flujo de Datos**: Usuario → Componente → Hook → Service → API → Store → UI
4. **State Management**:
   - Estado local (useState, useReducer)
   - Estado global (Zustand)
   - Estado del servidor (TanStack Query)
5. **Rutas**: Path, protección, parámetros
6. **Integraciones de API**:
   - APIs nuevas a integrar (con detalle de endpoints)
   - APIs existentes a usar
7. **Jerarquía de Componentes**: Diagrama de relaciones
8. **Hooks Personalizados**: Propósito, inputs, outputs
9. **Integraciones**: GTM, Flutter bridge, external APIs, WebSockets
10. **Manejo de Errores**: Estrategia, UI feedback, logging
11. **Performance**: Code splitting, lazy loading, memoization, optimistic updates
12. **Seguridad**: Validación, sanitización, protección CSRF
13. **Referencias a Otras Plantillas**: Si alguna parte es muy compleja

### Ejemplos de Uso
- Sistema de bonos (activar, cancelar, ver historial)
- Flujo de depósitos (formulario, confirmación, tracking)
- Perfil de usuario (ver, editar, cambiar contraseña)
- Sistema de retiros completo
- Dashboard de transacciones

### Incluye
- ✅ Múltiples componentes
- ✅ Hooks personalizados
- ✅ Services para APIs
- ✅ Rutas y navegación
- ✅ State management (local + global)
- ✅ Validaciones y errores

---

## Patrón 5: Migration (Alcance Técnico)

**Template**: `.kiro/templates/design/migration.md`

### Cuándo Usar
- Cambias de una tecnología a otra
- NO agregas funcionalidad nueva
- Hay breaking changes
- Necesitas plan de rollout

### Elementos Clave
1. **Objetivo**: De qué tecnología a qué tecnología
2. **Justificación**: Razones y beneficios esperados
3. **Alcance**: Componentes afectados, archivos a modificar/eliminar/crear
4. **Estrategia de Migración**: Fases (preparación, migración incremental, limpieza)
5. **Mapeo de Componentes/APIs**: Tabla de equivalencias antes/después
6. **Breaking Changes**: Qué cambia, impacto, solución
7. **Compatibilidad**: Coexistencia durante migración, feature flags
8. **Plan de Testing**: Tests existentes, nuevos, testing manual
9. **Plan de Rollback**: Pasos para revertir, criterios para rollback
10. **Dependencias**: Nuevas a agregar, viejas a remover
11. **Performance**: Impacto en bundle size, load time, runtime
12. **Documentación**: Qué actualizar, qué crear
13. **Timeline**: Fases con duraciones estimadas
14. **Riesgos**: Probabilidad, impacto, mitigación

### Ejemplos de Uso
- MUI → Shadcn/ui
- Class components → Hooks
- REST → GraphQL
- JavaScript → TypeScript
- Webpack → Vite

---

## Patrón 6: Refactor (Alcance Técnico)

**Template**: `.kiro/templates/design/refactor.md`

### Cuándo Usar
- Mejoras código existente
- NO cambias funcionalidad
- NO agregas features nuevas
- Mejoras: performance, mantenibilidad, testabilidad

### Elementos Clave
1. **Objetivo**: Qué refactorizar y para qué
2. **Motivación**: Problemas actuales y beneficios esperados
3. **Alcance**: Archivos a refactorizar, archivos intactos, impacto en otros módulos
4. **Estado Actual vs Deseado**: Arquitectura antes/después con problemas/mejoras
5. **Cambios Específicos**: Código antes/después con razón del cambio
6. **Patrones y Principios**: Patrones de diseño, SOLID, best practices
7. **Estrategia de Refactorización**: Incremental/Big Bang/Strangler, pasos detallados
8. **Compatibilidad**: Breaking changes, backward compatibility, deprecations
9. **Testing**: Tests existentes, nuevos, testing manual
10. **Performance**: Impacto esperado, benchmarks
11. **Riesgos**: Probabilidad, impacto, mitigación
12. **Plan de Rollback**: Pasos y criterios
13. **Code Review Checklist**: Estándares, duplicación, nombres, tests
14. **Métricas de Éxito**: Cuantitativas (LOC, performance) y cualitativas (mantenibilidad)

### Ejemplos de Uso
- Extraer lógica a custom hooks
- Simplificar componente complejo
- Optimizar renders
- Aplicar patrones de diseño
- Reducir duplicación de código

---

## Uso de los Patrones

### Proceso de Selección

1. **Identificar alcance del trabajo**:
   - ¿Es un componente aislado? → `component.md`
   - ¿Es solo integración backend? → `api-integration.md`
   - ¿Es una página de contenido? → `landing.md`
   - ¿Es funcionalidad completa? → `feature.md`
   - ¿Es cambio de tecnología? → `migration.md`
   - ¿Es mejora de código? → `refactor.md`

2. **Copiar template correspondiente** a `design.md`

3. **Indicar template base** al inicio:
   ```markdown
   # Design: [Nombre]
   
   > **Plantilla Base**: [nombre-template] ([descripción alcance])
   ```

4. **Rellenar placeholders** `[como este]`

5. **Eliminar secciones** que no apliquen

6. **Agregar secciones** adicionales si es necesario

### Combinación de Patrones

Para proyectos muy grandes, puedes:
- Crear un spec principal con `feature.md`
- Referenciar specs secundarios con `component.md` o `api-integration.md` para partes complejas
- Mantener trazabilidad entre specs

### Adaptación de Patrones

Las templates son guías, no camisas de fuerza:
- Adapta secciones a tu contexto
- Agrega información relevante
- Elimina lo que no aplique
- Mantén la estructura general para consistencia

## Principios de los Patrones

Todos los patrones siguen estos principios:

1. **Claridad**: Definición explícita de estructura y decisiones
2. **Completitud**: Cubren todos los aspectos necesarios del alcance
3. **Trazabilidad**: Referencian requirements que implementan
4. **Verificabilidad**: Incluyen criterios de testing y validación
5. **Mantenibilidad**: Documentan decisiones para futuro mantenimiento

## Referencias

- **Steering**: `.kiro/steering/spec-driven-development.md` - Patrón general
- **Templates**: `.kiro/templates/design/` - Todas las templates
- **Guía de selección**: `.kiro/templates/design/README.md` - Tabla de decisión detallada
