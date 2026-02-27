# Design: [Nombre del Refactor]

> **Plantilla Base**: Refactor (Refactorización)

## Tipo
Refactorización

## Objetivo
Refactorizar **[componente/módulo/feature]** para [mejorar X, resolver Y, optimizar Z]

## Motivación

### Problemas Actuales
1. **[Problema 1]**: [descripción y por qué es un problema]
2. **[Problema 2]**: [descripción y por qué es un problema]
3. **[Problema 3]**: [descripción y por qué es un problema]

### Beneficios Esperados
- [ ] [Beneficio 1: ej. mejor mantenibilidad]
- [ ] [Beneficio 2: ej. mejor performance]
- [ ] [Beneficio 3: ej. mejor testabilidad]

## Alcance

### Archivos a Refactorizar
- [ ] `[ruta/archivo1.ts]` - [qué cambiar]
- [ ] `[ruta/archivo2.tsx]` - [qué cambiar]
- [ ] `[ruta/archivo3.ts]` - [qué cambiar]

### Archivos que NO se Tocan
- `[ruta/archivo-intacto.ts]` - [por qué no]

### Impacto en Otros Módulos
- **[Módulo 1]**: [cómo se ve afectado]
- **[Módulo 2]**: [cómo se ve afectado]

## Estado Actual vs Estado Deseado

### Arquitectura Actual
```
[Descripción o diagrama de cómo está ahora]
```

**Problemas:**
- [Problema 1]
- [Problema 2]

### Arquitectura Propuesta
```
[Descripción o diagrama de cómo quedará]
```

**Mejoras:**
- [Mejora 1]
- [Mejora 2]

## Cambios Específicos

### 1. [Cambio 1: ej. Extraer lógica a custom hook]

**Antes:**
```typescript
// Código actual
```

**Después:**
```typescript
// Código refactorizado
```

**Razón:** [por qué este cambio mejora el código]

### 2. [Cambio 2: ej. Simplificar componente]

**Antes:**
```typescript
// Código actual
```

**Después:**
```typescript
// Código refactorizado
```

**Razón:** [por qué este cambio mejora el código]

### 3. [Cambio 3]
[Repetir estructura]

## Patrones y Principios Aplicados

### Patrones de Diseño
- **[Patrón 1]**: [cómo se aplica]
- **[Patrón 2]**: [cómo se aplica]

### Principios SOLID
- **Single Responsibility**: [cómo se aplica]
- **Open/Closed**: [cómo se aplica]
- **[Otros]**: [si aplican]

### Best Practices
- [ ] [Práctica 1]
- [ ] [Práctica 2]
- [ ] [Práctica 3]

## Estrategia de Refactorización

### Enfoque
- [ ] **Incremental**: Cambios pequeños y graduales
- [ ] **Big Bang**: Refactor completo de una vez
- [ ] **Strangler Pattern**: Reemplazar gradualmente

### Pasos
1. **[Paso 1]**: [descripción]
   - Archivos: [lista]
   - Tests: [qué tests correr]
   
2. **[Paso 2]**: [descripción]
   - Archivos: [lista]
   - Tests: [qué tests correr]

3. **[Paso 3]**: [descripción]
   - Archivos: [lista]
   - Tests: [qué tests correr]

## Compatibilidad

### Breaking Changes
- [ ] **[Change 1]**: [descripción]
  - Impacto: [qué se rompe]
  - Migración: [cómo actualizar código dependiente]

### Backward Compatibility
- **Estrategia**: [cómo mantener compatibilidad si es necesario]
- **Deprecations**: [qué se depreca]
- **Timeline**: [cuándo remover código viejo]

## Testing

### Tests Existentes
- [ ] Verificar que todos los tests pasen
- [ ] Actualizar tests que dependan de implementación interna
- [ ] Mantener cobertura de tests

### Tests Nuevos
- [ ] Tests para nueva estructura
- [ ] Tests de regresión
- [ ] Tests de integración

### Testing Manual
- [ ] [Escenario 1 a probar manualmente]
- [ ] [Escenario 2 a probar manualmente]

## Performance

### Impacto Esperado
- **Bundle size**: [antes] → [después]
- **Runtime performance**: [antes] → [después]
- **Memory usage**: [antes] → [después]

### Benchmarks
- [ ] Medir performance antes del refactor
- [ ] Medir performance después del refactor
- [ ] Comparar resultados

## Riesgos

### Riesgo 1: [Descripción]
- **Probabilidad**: [alta/media/baja]
- **Impacto**: [alto/medio/bajo]
- **Mitigación**: [estrategia]

### Riesgo 2: [Descripción]
[Repetir estructura]

## Plan de Rollback

### Si el refactor causa problemas:
1. [Paso 1 para revertir]
2. [Paso 2 para revertir]
3. [Paso 3 para revertir]

### Criterios para Rollback
- [Criterio 1]
- [Criterio 2]

## Code Review Checklist

- [ ] Código sigue los estándares del proyecto
- [ ] No hay código duplicado
- [ ] Nombres de variables/funciones son claros
- [ ] Comentarios explican el "por qué", no el "qué"
- [ ] No hay console.logs olvidados
- [ ] Tests pasan
- [ ] No hay warnings de TypeScript
- [ ] Performance no se degrada

## Documentación

### Actualizar
- [ ] Comentarios en código
- [ ] README si aplica
- [ ] Documentación técnica
- [ ] Guías de uso

### Comunicar
- [ ] Notificar al equipo sobre cambios
- [ ] Actualizar wiki/confluence
- [ ] Crear PR con descripción detallada

## Timeline

- **Inicio**: [fecha]
- **Duración estimada**: [tiempo]
- **Completado**: [fecha estimada]

## Métricas de Éxito

### Cuantitativas
- [ ] Reducción de líneas de código: [X%]
- [ ] Mejora de performance: [X%]
- [ ] Reducción de complejidad ciclomática: [X puntos]
- [ ] Aumento de cobertura de tests: [X%]

### Cualitativas
- [ ] Código más fácil de entender
- [ ] Más fácil de mantener
- [ ] Más fácil de testear
- [ ] Menos bugs reportados

## Notas Adicionales
[Consideraciones especiales, lecciones aprendidas, recursos útiles, decisiones de diseño importantes]
