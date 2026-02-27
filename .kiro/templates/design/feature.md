# Design: [Nombre del Feature]

> **Plantilla Base**: Feature (Feature Completo - Alcance Grande)

## Tipo
Feature Completo

## Alcance del Feature
Este feature incluye:
- [ ] Componentes UI nuevos
- [ ] Integración con APIs
- [ ] Rutas y navegación
- [ ] State management
- [ ] Validaciones y lógica de negocio

## Arquitectura
```
features/[nombre]/
├── components/          # Componentes específicos del feature
├── hooks/              # Hooks personalizados
├── services/           # Lógica de API y negocio
├── types/              # TypeScript types
├── utils/              # Utilidades del feature
└── index.ts            # Barrel exports
```

## Componentes del Feature

### Componentes Nuevos a Crear
Lista los componentes que crearás específicamente para este feature:

1. **[NombreComponente1]**
   - Ubicación: `features/[nombre]/components/[NombreComponente1].tsx`
   - Propósito: [qué hace]
   - Complejidad: [simple/media/compleja]
   - Referencia: Ver `component.md` si necesitas más detalle

2. **[NombreComponente2]**
   - Ubicación: `features/[nombre]/components/[NombreComponente2].tsx`
   - Propósito: [qué hace]
   - Complejidad: [simple/media/compleja]

### Componentes Reutilizables (del Design System)
Lista los componentes de `src/components/ui/` que usarás:
- [ ] Button (Shadcn)
- [ ] Input (Shadcn)
- [ ] Dialog (Shadcn)
- [ ] [Otros componentes]

### Componentes de Otros Features
Si reutilizas componentes de otros features:
- [ ] `features/[otro-feature]/components/[Componente]`

## Flujo de Datos
1. **Usuario** → Interacción en UI
2. **Componente** → Dispara acción
3. **Hook** → Maneja lógica de estado
4. **Service** → Llama a API
5. **API** → Responde con datos
6. **Store** → Actualiza estado global
7. **UI** → Re-renderiza con nuevos datos

## State Management

### Estado Local
- **React useState**: [qué estados locales]
- **React useReducer**: [si aplica para lógica compleja]

### Estado Global
- **Zustand store**: [qué estado global]
- **Store location**: `src/store/[nombre]Store.ts`

### Estado del Servidor
- **TanStack Query**: [qué queries/mutations]
- **Cache strategy**: [estrategia de caché]
- **Invalidation**: [cuándo invalidar]

## Rutas
- **Path**: `/[ruta]`
- **Protección**: [pública/privada/condicional]
- **Parámetros**: [params de URL]
- **Query params**: [si aplica]

## Integraciones de API

### APIs Nuevas a Integrar
Si necesitas integrar APIs nuevas, lista aquí (ver `api-integration.md` para más detalle):

#### API 1: [Nombre del Servicio]
- **Service location**: `features/[nombre]/services/[nombre]Service.ts`
- **Base URL**: `[url]`
- **Autenticación**: [JWT/API Key/etc]
- **Referencia**: Ver `api-integration.md` si es compleja

**Endpoints:**

##### Endpoint 1: [Nombre]
```
[METHOD] /api/[ruta]
```
- **Request**:
```typescript
interface [Nombre]Request {
  // Estructura
}
```
- **Response**:
```typescript
interface [Nombre]Response {
  // Estructura
}
```
- **Errores**: [400, 401, 404, 500]

##### Endpoint 2: [Nombre]
[Repetir estructura]

### APIs Existentes a Usar
Si usas servicios que ya existen en el proyecto:
- [ ] `src/common/services/calimaco/[servicio]` - [para qué]
- [ ] `src/common/services/[otro]/[servicio]` - [para qué]

## Jerarquía de Componentes

Diagrama de cómo se relacionan los componentes:

```
[FeaturePage]
├── [ComponentePrincipal]
│   ├── [SubComponente1]
│   │   └── Button (Shadcn)
│   └── [SubComponente2]
│       └── Input (Shadcn)
└── [OtroComponente]
    └── Dialog (Shadcn)
```

## Hooks Personalizados

### use[Nombre]
- **Propósito**: [qué hace]
- **Inputs**: [parámetros]
- **Outputs**: [qué retorna]

## Integraciones

- [ ] **GTM events**: [eventos a trackear]
- [ ] **Flutter bridge**: [comunicación con Flutter]
- [ ] **External APIs**: [APIs externas]
- [ ] **WebSockets**: [si aplica]

## Manejo de Errores
- **Estrategia**: [cómo manejar errores]
- **UI feedback**: [toasts, modals, inline errors]
- **Logging**: [qué loggear]

## Performance
- [ ] Code splitting
- [ ] Lazy loading de componentes
- [ ] Memoization (useMemo/useCallback)
- [ ] Optimistic updates
- [ ] Debouncing/Throttling

## Seguridad
- [ ] Validación de inputs
- [ ] Sanitización de datos
- [ ] Protección CSRF
- [ ] Rate limiting (si aplica)

## Referencias a Otras Plantillas

Si alguna parte del feature es muy compleja, puedes crear specs separados:

- [ ] **Componente complejo**: Crear spec con `component.md` para `[NombreComponente]`
- [ ] **API compleja**: Crear spec con `api-integration.md` para `[NombreAPI]`
- [ ] **Landing asociada**: Crear spec con `landing.md` para `[NombrePagina]`

## Dependencias con Otros Features

### Features que Dependen de Este
- [ ] `features/[otro-feature]` - [cómo depende]

### Features de los que Este Depende
- [ ] `features/[otro-feature]` - [qué usa de ahí]

## Notas Adicionales
[Consideraciones especiales, limitaciones conocidas, decisiones de diseño importantes]
