---
inclusion: auto
---

# Spec-Driven Development Pattern

Este proyecto sigue el patrón **Spec-Driven Development**, un enfoque estructurado para construir software de forma incremental, verificable y trazable.

## Principios Fundamentales

1. **Especificación antes de implementación**: Toda funcionalidad debe estar especificada antes de ser implementada
2. **Desarrollo progresivo**: Construir en capas verificables, no todo de una vez
3. **Trazabilidad completa**: Mantener conexión clara entre requirements → design → tasks → implementación
4. **Validación continua**: Cada avance debe poder verificarse antes de continuar

## Estructura de un Spec

Cada spec debe contener tres archivos fundamentales:

### 1. requirements.md
Define **QUÉ** debe hacer el sistema:
- Requisitos funcionales en formato EARS (Easy Approach to Requirements Syntax)
- Escenarios de uso detallados
- Criterios de aceptación claros
- Restricciones y limitaciones

**Template**: `.kiro/templates/requirements/requirements.md`

### 2. design.md
Define **CÓMO** debe estructurarse el sistema:
- Arquitectura de componentes
- Integraciones de APIs
- Flujo de datos
- Decisiones técnicas

**Templates disponibles** (elegir según alcance):
- `.kiro/templates/design/component.md` - Componente UI aislado (alcance pequeño)
- `.kiro/templates/design/api-integration.md` - Integración de API (alcance medio)
- `.kiro/templates/design/landing.md` - Página landing (alcance medio)
- `.kiro/templates/design/feature.md` - Feature completo (alcance grande)
- `.kiro/templates/design/migration.md` - Migración técnica (alcance técnico)
- `.kiro/templates/design/refactor.md` - Refactorización (alcance técnico)

**Ver**: `.kiro/templates/design/README.md` para guía de selección de template

### 3. tasks.md
Define **EN QUÉ ORDEN** se construye el sistema:
- Fases de implementación incremental
- Tareas con resultados verificables
- Criterios de completitud por tarea
- Trazabilidad a requirements

**Template**: `.kiro/templates/tasks/task.md`

## Flujo de Trabajo

### Fase 1: Especificación
1. Crear `requirements.md` usando la template
2. Definir requisitos EARS y escenarios funcionales
3. Establecer criterios de aceptación

### Fase 2: Diseño
1. Elegir template de design según alcance del trabajo
2. Crear `design.md` definiendo arquitectura y estructura
3. Referenciar explícitamente los requirements que cubre

### Fase 3: Planificación
1. Crear `tasks.md` usando la template
2. Organizar implementación en fases progresivas
3. Definir verificaciones para cada tarea
4. Asegurar trazabilidad a requirements

### Fase 4: Implementación
1. Ejecutar tareas en orden definido
2. Validar cada tarea antes de continuar
3. Actualizar estado en tasks.md
4. Ajustar specs si se descubren problemas

## Reglas para Generación de Specs

### Al crear requirements.md:
- Usar formato EARS para requisitos funcionales
- Incluir escenarios funcionales detallados con Given/When/Then
- Definir criterios de aceptación verificables
- Especificar restricciones y limitaciones

### Al crear design.md:
- **SIEMPRE** indicar qué template base se está usando
- Elegir template según alcance (ver `.kiro/templates/design/README.md`)
- Referenciar explícitamente los requirements que implementa
- Definir arquitectura clara y decisiones técnicas
- Incluir diagramas o estructuras cuando sea necesario
- **Consultar skill especializado** para guía detallada del patrón:
  - `@design-component` para componentes UI
  - `@design-api-integration` para integraciones de API
  - `@design-landing` para páginas landing
  - `@design-feature` para features completos
  - `@design-migration` para migraciones técnicas
  - `@design-refactor` para refactorizaciones

### Al crear tasks.md:
- Organizar en fases: Base funcional → Implementación incremental → Validación → Refinamiento
- Cada tarea debe producir algo ejecutable/verificable
- Incluir criterios de verificación y completitud
- Referenciar el requirement que cada tarea implementa
- Primera tarea debe crear base mínima ejecutable

## Uso de Templates

### Ubicación de Templates
- Requirements: `.kiro/templates/requirements/`
- Design: `.kiro/templates/design/`
- Tasks: `.kiro/templates/tasks/`

### Skills Especializados

Para guía detallada de cada patrón de design, activa el skill correspondiente:

- **@design-component**: Patrón para componentes UI reutilizables
  - Cuándo usar, estructura, props, estilos, variantes, accesibilidad, testing
  - Ejemplos completos y anti-patrones
  
- **@design-api-integration**: Patrón para integraciones de API
  - Cliente HTTP, endpoints, transformación de datos, manejo de errores
  - React Query hooks, testing con MSW, seguridad
  
- **@design-landing**: Patrón para páginas landing
  - Estructura de secciones, assets, responsive design, SEO
  - Performance, analytics, animaciones, formularios
  
- **@design-feature**: Patrón para features completos
  - Componentes, flujo de datos, state management, rutas
  - Integraciones, hooks, validaciones, performance
  
- **@design-migration**: Patrón para migraciones técnicas
  - Estrategia, mapeo de componentes, breaking changes
  - Testing, rollback, codemods, timeline
  
- **@design-refactor**: Patrón para refactorizaciones
  - Motivación, cambios específicos, patrones aplicados
  - Testing, métricas de éxito, performance

### Cómo Usar
1. Identificar el tipo de trabajo (alcance)
2. Copiar la template correspondiente
3. **Activar skill especializado** para guía detallada
4. Rellenar placeholders `[como este]`
5. Eliminar secciones que no apliquen
6. Agregar secciones adicionales si es necesario

### Selección de Template de Design

**Alcance Pequeño:**
- `component.md` - Un componente UI aislado, sin APIs ni rutas

**Alcance Medio:**
- `api-integration.md` - Integración de API/servicio, solo backend
- `landing.md` - Página de contenido/marketing, solo frontend

**Alcance Grande:**
- `feature.md` - Feature completo con componentes + APIs + rutas + estado

**Alcance Técnico:**
- `migration.md` - Cambio de tecnología con breaking changes
- `refactor.md` - Mejora de código existente sin cambiar funcionalidad

**Regla de oro**: Si dudas entre dos templates, elige la de mayor alcance.

## Referencias de Archivos en Specs

Los archivos de specs soportan referencias a otros archivos usando la sintaxis:

```markdown
#[[file:ruta/relativa/al/archivo.ext]]
```

Esto permite incluir:
- Especificaciones OpenAPI
- Esquemas GraphQL
- Documentación técnica
- Archivos de configuración

## Validación de Specs

Antes de comenzar implementación, verificar que:
- [ ] requirements.md define claramente QUÉ se debe construir
- [ ] design.md define claramente CÓMO se debe estructurar
- [ ] tasks.md define claramente EN QUÉ ORDEN se construye
- [ ] Hay trazabilidad entre los tres archivos
- [ ] Primera tarea crea base mínima ejecutable
- [ ] Cada tarea tiene criterios de verificación

## Beneficios del Enfoque

1. **Claridad**: Requisitos y diseño explícitos antes de codificar
2. **Trazabilidad**: Conexión clara entre requisitos e implementación
3. **Verificabilidad**: Cada avance puede validarse antes de continuar
4. **Incrementalidad**: Construcción progresiva reduce riesgo
5. **Colaboración**: Múltiples personas/agentes pueden trabajar con contexto claro
6. **Mantenibilidad**: Documentación viva del sistema

## Ejemplo de Trazabilidad

```
Requirement 1: "El sistema debe permitir al usuario activar un bono"
    ↓
Design: "Componente BonusActivation + servicio bonusService.activate()"
    ↓
Task 2.1: "Implementar flujo de activación de bono"
    ↓
Implementación: src/features/bonus/components/BonusActivation.tsx
```

## Notas Importantes

- Los specs son documentos vivos: actualízalos si descubres problemas durante implementación
- No todos los proyectos necesitan specs: úsalos para funcionalidad compleja o trabajo colaborativo
- Un spec puede referenciar otros specs para funcionalidad muy grande
- Las templates son guías, no camisas de fuerza: adáptalas a tus necesidades
