# Design: [Nombre de la Migración]

> **Plantilla Base**: Migration (Migración Técnica)

## Tipo
Migración Técnica

## Objetivo
Migrar de **[Tecnología/Librería A]** a **[Tecnología/Librería B]**

## Justificación
- **Razón 1**: [descripción]
- **Razón 2**: [descripción]
- **Beneficios esperados**: [lista]

## Alcance

### Componentes Afectados
- [ ] Componente 1 - `[ruta]`
- [ ] Componente 2 - `[ruta]`
- [ ] Feature X - `[ruta]`

### Archivos a Modificar
- [ ] `[ruta/archivo1]`
- [ ] `[ruta/archivo2]`

### Archivos a Eliminar
- [ ] `[ruta/archivo-viejo]`

### Archivos Nuevos
- [ ] `[ruta/archivo-nuevo]`

## Estrategia de Migración

### Fase 1: Preparación
1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

### Fase 2: Migración Incremental
1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

### Fase 3: Limpieza
1. [Paso 1]
2. [Paso 2]
3. [Paso 3]

## Mapeo de Componentes/APIs

| Antes ([Tecnología A]) | Después ([Tecnología B]) | Cambios Necesarios |
|------------------------|--------------------------|-------------------|
| ComponenteA            | ComponenteB              | Props similares   |
| FunctionX              | FunctionY                | API diferente     |
| HookA                  | HookB                    | Parámetros cambian|

## Breaking Changes

### Change 1: [Nombre del cambio]
- **Descripción**: [qué cambia]
- **Impacto**: [qué se rompe]
- **Solución**: [cómo mitigarlo]
- **Archivos afectados**: [lista]

### Change 2: [Nombre del cambio]
[Repetir estructura]

## Compatibilidad

### Durante la Migración
- **Coexistencia**: [¿pueden coexistir ambas tecnologías?]
- **Estrategia**: [incremental/big bang]
- **Feature flags**: [si aplica]

### Después de la Migración
- **Versiones mínimas**: [dependencias]
- **Browser support**: [navegadores]

## Plan de Testing

### Tests Existentes
- [ ] Verificar que tests actuales pasen
- [ ] Actualizar tests que usen la API vieja
- [ ] Agregar tests para nueva funcionalidad

### Tests Nuevos
- [ ] Unit tests para componentes migrados
- [ ] Integration tests
- [ ] E2E tests críticos
- [ ] Visual regression tests

### Testing Manual
- [ ] Smoke testing de features críticos
- [ ] Cross-browser testing
- [ ] Mobile testing

## Plan de Rollback

### Si algo falla durante la migración:
1. [Paso 1 para revertir]
2. [Paso 2 para revertir]
3. [Paso 3 para revertir]

### Criterios para Rollback
- [Criterio 1: ej. > 5% error rate]
- [Criterio 2: ej. feature crítico roto]

## Dependencias

### Nuevas Dependencias
```json
{
  "[paquete-nuevo]": "^[version]"
}
```

### Dependencias a Remover
```json
{
  "[paquete-viejo]": "^[version]"
}
```

### Peer Dependencies
- [Lista de peer dependencies necesarias]

## Performance

### Impacto Esperado
- **Bundle size**: [antes] → [después]
- **Load time**: [antes] → [después]
- **Runtime performance**: [mejora/igual/peor]

### Optimizaciones
- [ ] Tree shaking
- [ ] Code splitting
- [ ] Lazy loading

## Documentación

### Actualizar
- [ ] README.md
- [ ] Documentación técnica en `/docs`
- [ ] Comentarios en código
- [ ] Guías de estilo

### Crear
- [ ] Guía de migración para el equipo
- [ ] Changelog entry
- [ ] Migration notes

## Timeline

- **Inicio**: [fecha]
- **Fase 1**: [duración estimada]
- **Fase 2**: [duración estimada]
- **Fase 3**: [duración estimada]
- **Completado**: [fecha estimada]

## Riesgos

### Riesgo 1: [Descripción]
- **Probabilidad**: [alta/media/baja]
- **Impacto**: [alto/medio/bajo]
- **Mitigación**: [estrategia]

### Riesgo 2: [Descripción]
[Repetir estructura]

## Notas Adicionales
[Consideraciones especiales, lecciones aprendidas de migraciones anteriores, recursos útiles]
