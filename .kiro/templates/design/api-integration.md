# Design: [Nombre de la Integración]

> **Plantilla Base**: API Integration (Integración de API)

## Tipo
Integración de API

## Objetivo
Integrar con **[Nombre del servicio/API]** para [propósito]

## API Overview

### Información General
- **Base URL**: `[url]`
- **Versión**: `[v1/v2/etc]`
- **Documentación**: [link]
- **Tipo**: [REST/GraphQL/WebSocket]
- **Autenticación**: [JWT/API Key/OAuth/etc]

### Rate Limits
- **Límite**: [requests por minuto/hora]
- **Estrategia**: [cómo manejar límites]

## Endpoints a Integrar

### Endpoint 1: [Nombre]
```
[METHOD] /api/[ruta]
```

**Request:**
```typescript
interface [Nombre]Request {
  // Estructura del request
}
```

**Response:**
```typescript
interface [Nombre]Response {
  // Estructura del response
}
```

**Headers:**
```
Authorization: Bearer [token]
Content-Type: application/json
```

**Errores Posibles:**
- `400`: [descripción]
- `401`: [descripción]
- `404`: [descripción]
- `500`: [descripción]

### Endpoint 2: [Nombre]
[Repetir estructura]

## Arquitectura de Integración

### Ubicación de Archivos
```
src/common/services/[nombre]/
├── [nombre]Client.ts      # Cliente HTTP
├── [nombre]Service.ts     # Lógica de negocio
├── types.ts               # TypeScript types
└── index.ts               # Exports
```

### Cliente HTTP
- **Librería**: [axios/fetch/etc]
- **Base configuration**: [interceptors, defaults]
- **Retry logic**: [estrategia de reintentos]

## Manejo de Autenticación

### Obtención de Token
- **Método**: [cómo se obtiene]
- **Storage**: [dónde se guarda]
- **Refresh**: [estrategia de refresh]

### Headers de Autenticación
```typescript
{
  'Authorization': `Bearer ${token}`,
  'X-Custom-Header': '[valor]'
}
```

## Transformación de Datos

### Request Transformation
```typescript
// Cómo transformar datos antes de enviar
function transformRequest(data: LocalData): ApiData {
  // Lógica de transformación
}
```

### Response Transformation
```typescript
// Cómo transformar respuesta de API
function transformResponse(data: ApiData): LocalData {
  // Lógica de transformación
}
```

## Manejo de Errores

### Estrategia
- **Network errors**: [cómo manejar]
- **API errors**: [cómo manejar]
- **Validation errors**: [cómo manejar]

### Error Types
```typescript
type ApiError = {
  code: string;
  message: string;
  details?: unknown;
}
```

### User Feedback
- **Toast notifications**: [cuándo mostrar]
- **Error boundaries**: [si aplica]
- **Retry UI**: [si aplica]

## Caché y Estado

### TanStack Query Configuration
```typescript
{
  queryKey: ['[nombre]', params],
  queryFn: () => service.getData(params),
  staleTime: [tiempo],
  cacheTime: [tiempo],
  retry: [número de reintentos]
}
```

### Invalidación de Caché
- **Trigger 1**: [cuándo invalidar]
- **Trigger 2**: [cuándo invalidar]

### Optimistic Updates
- [ ] [Operación 1]: [estrategia]
- [ ] [Operación 2]: [estrategia]

## Hooks Personalizados

### use[Nombre]Query
```typescript
function use[Nombre]Query(params: Params) {
  return useQuery({
    // configuración
  });
}
```

### use[Nombre]Mutation
```typescript
function use[Nombre]Mutation() {
  return useMutation({
    // configuración
  });
}
```

## Testing

### Mocking
- **Estrategia**: [MSW/manual mocks]
- **Ubicación**: `src/__tests__/mocks/services/[nombre].mock.ts`

### Test Cases
- [ ] Successful requests
- [ ] Error handling
- [ ] Network failures
- [ ] Retry logic
- [ ] Cache behavior
- [ ] Optimistic updates

## Monitoreo y Logging

### Logging
- **Qué loggear**: [requests, errors, timing]
- **Nivel**: [info/warn/error]
- **Herramienta**: [console/Sentry/etc]

### Métricas
- [ ] Response times
- [ ] Error rates
- [ ] Success rates
- [ ] Cache hit rates

## Seguridad

### Validación
- [ ] Input validation antes de enviar
- [ ] Response validation al recibir
- [ ] Schema validation con Zod

### Sanitización
- [ ] Sanitizar datos de usuario
- [ ] Escapar caracteres especiales
- [ ] Prevenir XSS

### Secrets
- [ ] API keys en variables de entorno
- [ ] No hardcodear credenciales
- [ ] Usar HTTPS siempre

## Performance

### Optimizaciones
- [ ] Request batching (si aplica)
- [ ] Debouncing de requests
- [ ] Pagination
- [ ] Lazy loading de datos

### Bundle Size
- **Impacto estimado**: [KB]
- **Tree shaking**: [si/no]

## Dependencias

### Nuevas Dependencias
```json
{
  "[paquete]": "^[version]"
}
```

### Configuración Requerida
- Variables de entorno: `VITE_[NOMBRE]_API_URL`
- Otros configs: [lista]

## Rollout Plan

### Fase 1: Development
- [ ] Implementar cliente
- [ ] Crear mocks
- [ ] Tests unitarios

### Fase 2: Testing
- [ ] Integration tests
- [ ] E2E tests
- [ ] Load testing (si aplica)

### Fase 3: Production
- [ ] Feature flag (si aplica)
- [ ] Gradual rollout
- [ ] Monitoreo activo

## Documentación

### Para el Equipo
- [ ] Cómo usar los hooks
- [ ] Ejemplos de uso
- [ ] Troubleshooting común

### Para Mantenimiento
- [ ] Contacto del API owner
- [ ] SLA del servicio
- [ ] Proceso de escalación

## Notas Adicionales
[Limitaciones conocidas, workarounds, consideraciones especiales]
