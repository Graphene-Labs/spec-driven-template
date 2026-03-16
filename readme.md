# Spec-Driven Development - Patrón de Desarrollo

## Introducción

Este proyecto implementa el patrón **Spec-Driven Development**, un enfoque estructurado para construir software de forma incremental, verificable y trazable.

El sistema incluye templates, steering files y skills para guiar el desarrollo desde la especificación hasta la implementación.

**Importante:** Las templates son guías flexibles, no reglas rígidas. Adapta según el contexto de tu equipo y proyecto.

---

## Estructura de un Spec

Cada spec debe contener tres archivos fundamentales:

### 1. requirements.md
Define **QUÉ** debe hacer el sistema:
- Requisitos funcionales en formato EARS
- Escenarios de uso detallados
- Criterios de aceptación claros

**Template**: `.kiro/templates/requirements/requirements.md`

### 2. design.md
Define **CÓMO** debe estructurarse el sistema:
- Arquitectura de componentes
- Integraciones de APIs
- Flujo de datos
- Decisiones técnicas

**Templates disponibles** (elegir según alcance):
- `component.md` - Componente UI aislado
- `api-integration.md` - Integración de API
- `landing.md` - Página landing
- `feature.md` - Feature completo
- `migration.md` - Migración técnica
- `refactor.md` - Refactorización

### 3. tasks.md
Define **EN QUÉ ORDEN** se construye el sistema:
- Fases de implementación incremental
- Tareas con resultados verificables
- Criterios de completitud por tarea

**Template**: `.kiro/templates/tasks/task.md`

---

## Templates de Design

### 2.1 component.md - Componente Reutilizable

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

### 2.2 landing.md - Página Landing

**Cuándo usar:**
- Página de marketing/contenido
- Mucho diseño visual, poca lógica
- NO tiene formularios complejos
- Va en `src/pages/[nombre].tsx`

**Ejemplos:**
- Homepage
- Página de promoción
- Landing de campaña
- Página "Sobre Nosotros"

---

### 2.3 api-integration.md - Integración de API (Solo Backend)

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

### 2.4 feature.md - Feature Completo (Full Stack)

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

### 2.5 migration.md - Migración Técnica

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

### 2.6 refactor.md - Refactorización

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

## Archivos de Configuración

### Steering File
**Ubicación**: `.kiro/steering/spec-driven-development.md`

Steering file que se incluye automáticamente en todas las interacciones con Kiro. Define:
- Principios fundamentales del patrón
- Estructura de specs (requirements, design, tasks)
- Flujo de trabajo completo
- Reglas para generación de specs
- Uso de templates
- Validación de specs

### Skill
**Ubicación**: `.kiro/skills/design-patterns.md`

Skill general que documenta todos los patrones de design. Incluye:
- Matriz de decisión para selección de template
- Documentación completa de cada patrón
- Estructura de archivos por patrón
- Elementos clave de cada template
- Ejemplos de uso y anti-patrones
- Proceso de selección y adaptación

**Activar con**: `@design-patterns` en el chat de Kiro

### Skills Especializados

Cada template de design tiene su propio skill especializado con guía detallada:

#### @design-component
**Ubicación**: `.kiro/skills/design-component.md`

Guía especializada para componentes UI reutilizables:
- Props y API del componente
- Estados internos y dependencias
- Estilos con Tailwind y SCSS
- Variantes y accesibilidad
- Testing y ejemplos completos

#### @design-api-integration
**Ubicación**: `.kiro/skills/design-api-integration.md`

Guía especializada para integraciones de API:
- Cliente HTTP y configuración
- Endpoints y transformación de datos
- Manejo de errores y retry logic
- React Query hooks
- Testing con MSW y seguridad

#### @design-landing
**Ubicación**: `.kiro/skills/design-landing.md`

Guía especializada para páginas landing:
- Estructura de secciones (Hero, Features, CTA)
- Assets y responsive design
- SEO y meta tags
- Performance y analytics
- Animaciones y formularios

#### @design-feature
**Ubicación**: `.kiro/skills/design-feature.md`

Guía especializada para features completos:
- Arquitectura de componentes
- Flujo de datos y state management
- Rutas e integraciones de API
- Hooks personalizados
- Validaciones y performance

#### @design-migration
**Ubicación**: `.kiro/skills/design-migration.md`

Guía especializada para migraciones técnicas:
- Estrategia de migración (incremental/big bang)
- Mapeo de componentes y breaking changes
- Plan de testing y rollback
- Codemods y automatización
- Timeline y gestión de riesgos

#### @design-refactor
**Ubicación**: `.kiro/skills/design-refactor.md`

Guía especializada para refactorizaciones:
- Motivación y problemas actuales
- Estado actual vs deseado
- Cambios específicos y patrones aplicados
- Estrategia de refactorización
- Testing y métricas de éxito

---

## Árbol de Decisión

```
¿Qué estás construyendo?
│
├─ ¿Es un componente UI reutilizable sin lógica de negocio?
│  └─ SÍ → component.md
│
├─ ¿Es una página de contenido/marketing?
│  └─ SÍ → landing.md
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

## Ubicación de Templates y Archivos

```
.kiro/
├── steering/
│   └── spec-driven-development.md    # Steering automático
├── skills/
│   └── design-patterns.md            # Skill de patrones
└── templates/
    ├── requirements/
    │   └── requirements.md           # Template de requirements
    ├── design/
    │   ├── README.md                 # Guía de selección
    │   ├── component.md              # Componente UI
    │   ├── landing.md                # Página landing
    │   ├── api-integration.md        # Integración API
    │   ├── feature.md                # Feature completo
    │   ├── migration.md              # Migración técnica
    │   └── refactor.md               # Refactorización
    └── tasks/
        └── task.md                   # Template de tasks

specs/
└── [nombre-spec]/
    ├── requirements.md               # QUÉ construir
    ├── design.md                     # CÓMO estructurar
    └── tasks.md                      # EN QUÉ ORDEN
```

---

## Flujo de Trabajo

### 1. Especificación
- Crear `requirements.md` usando la template
- Definir requisitos EARS y escenarios funcionales
- Establecer criterios de aceptación

### 2. Diseño
- Elegir template de design según alcance
- Crear `design.md` definiendo arquitectura
- Referenciar requirements que cubre

### 3. Planificación
- Crear `tasks.md` usando la template
- Organizar implementación en fases progresivas
- Definir verificaciones para cada tarea

### 4. Implementación
- Ejecutar tareas en orden definido
- Validar cada tarea antes de continuar
- Actualizar estado en tasks.md

---

## Principios Clave

1. **Especificación antes de implementación**: Define antes de codificar
2. **Desarrollo progresivo**: Construye en capas verificables
3. **Trazabilidad completa**: Mantén conexión requirements → design → tasks → código
4. **Validación continua**: Verifica cada avance antes de continuar
5. **Claridad sobre rigidez**: Las templates son guías, no camisas de fuerza
6. **Contexto primero**: Adapta según tu equipo y producto
7. **Consistencia**: Usa la misma plantilla para casos similares
8. **Evolución**: Las plantillas pueden mejorar con el tiempo

---

## Uso con Kiro

### Steering Automático
El archivo `.kiro/steering/spec-driven-development.md` se incluye automáticamente en todas las interacciones. Kiro conoce:
- El patrón Spec-Driven Development
- Las templates disponibles
- Cómo seleccionar la template correcta
- Las reglas para generar specs
- Los skills especializados disponibles

### Activar Skills

**Skill general de patrones:**
```
@design-patterns
```
Carga documentación general de todos los patrones con matriz de decisión.

**Skills especializados por template:**
```
@design-component        # Para componentes UI
@design-api-integration  # Para integraciones de API
@design-landing          # Para páginas landing
@design-feature          # Para features completos
@design-migration        # Para migraciones técnicas
@design-refactor         # Para refactorizaciones
```

Cada skill especializado proporciona:
- Guía detallada del patrón específico
- Elementos clave con ejemplos de código
- Mejores prácticas y principios
- Anti-patrones a evitar
- Checklist de completitud

### Generar Specs
Simplemente pide a Kiro crear un spec:
```
Crea un spec para [funcionalidad]
```

Kiro automáticamente:
1. Identificará el alcance del trabajo
2. Seleccionará la template apropiada
3. Generará requirements.md, design.md y tasks.md
4. Aplicará los principios de Spec-Driven Development
5. Sugerirá el skill especializado relevante

---

## Notas Finales

Este sistema está diseñado para:
- Reducir ambigüedad en especificaciones
- Facilitar la comunicación entre equipos y agentes de IA
- Acelerar el desarrollo con estructura clara
- Mantener consistencia en el codebase
- Permitir desarrollo incremental y verificable
- Asegurar trazabilidad entre requisitos e implementación

Recuerda: **La mejor plantilla es la que tu equipo entiende y usa consistentemente**.

---

## Referencias

- **Steering**: `.kiro/steering/spec-driven-development.md`
- **Skills**:
  - General: `.kiro/skills/design-patterns.md`
  - Component: `.kiro/skills/design-component.md`
  - API Integration: `.kiro/skills/design-api-integration.md`
  - Landing: `.kiro/skills/design-landing.md`
  - Feature: `.kiro/skills/design-feature.md`
  - Migration: `.kiro/skills/design-migration.md`
  - Refactor: `.kiro/skills/design-refactor.md`
- **Templates**: `.kiro/templates/`
- **Guía de Design**: `.kiro/templates/design/README.md`
