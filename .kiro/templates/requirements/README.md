# Requirements Templates

## Propósito

Los templates de `requirements` son la fase previa al diseño técnico. Aquí se documentan los requerimientos de negocio, funcionales y no funcionales antes de comenzar con el diseño de la solución.

## Diferencia entre Requirements y Design

### Requirements (Esta carpeta)
- **Qué** se necesita construir
- **Por qué** es necesario
- **Para quién** es el feature
- Criterios de aceptación de negocio
- Reglas de negocio
- Flujos de usuario desde perspectiva de negocio

### Design (Carpeta design/)
- **Cómo** se va a construir técnicamente
- Arquitectura y estructura de código
- Componentes y APIs específicas
- Decisiones técnicas de implementación
- Estructura de archivos y módulos

## Flujo de Trabajo

```
1. requirements.md → Define QUÉ y POR QUÉ
   ↓
2. design.md → Define CÓMO técnicamente
   ↓
3. implementation → Desarrollo
```

## Cuándo usar requirements.md

✅ Proyecto nuevo o feature complejo  
✅ Necesitas aprobación de stakeholders  
✅ Múltiples equipos involucrados  
✅ Requerimientos de compliance/auditoría  
✅ Necesitas trazabilidad de requerimientos

❌ Cambios pequeños o triviales  
❌ Refactorizaciones internas  
❌ Bugs simples  
❌ Ajustes de UI menores

## Template Disponible

- `requirements.md` - Especificación completa de requerimientos

## Ejemplo de Uso

Para un sistema de bonos:

1. Primero creas `requirements/bonos.md` con:
   - Qué tipos de bonos existen
   - Reglas de negocio para activar/cancelar
   - Quiénes pueden usar bonos
   - Criterios de aceptación

2. Luego creas `design/bonos-feature.md` con:
   - Componentes React necesarios
   - APIs y endpoints
   - Estructura de carpetas
   - State management
   - Integraciones técnicas
