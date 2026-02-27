# Design: [Nombre del Componente]

> **Plantilla Base**: Component (Componente UI Reutilizable)

## Tipo
Componente UI Reutilizable

## Ubicación
- **Ruta**: `src/components/[nombre]/`
- **Exports**: `src/components/index.ts`

## Estructura de Archivos
```
components/[nombre]/
├── [Nombre].tsx
├── [Nombre].module.scss
├── [Nombre].types.ts
└── index.ts
```

## Props/API del Componente
```typescript
interface [Nombre]Props {
  // Define las props aquí
  // Ejemplo:
  // variant?: 'primary' | 'secondary';
  // size?: 'sm' | 'md' | 'lg';
  // onClick?: () => void;
}
```

## Estados Internos
- [ ] Estado 1: [descripción]
- [ ] Estado 2: [descripción]

## Dependencias
- **Shadcn/ui**: [componentes base que usarás]
- **Hooks**: [hooks necesarios]
- **Utils**: [utilidades requeridas]
- **Librerías externas**: [si aplica]

## Estilos
- **Tailwind classes**: [clases principales]
- **SCSS module**: [casos especiales que requieren SCSS]
- **Variantes**: 
  - Variante 1: [descripción]
  - Variante 2: [descripción]

## Accesibilidad
- [ ] ARIA labels apropiados
- [ ] Navegación por teclado
- [ ] Soporte para screen readers
- [ ] Contraste de colores adecuado
- [ ] Focus visible

## Testing
- [ ] Unit tests (comportamiento)
- [ ] Visual regression tests
- [ ] Accessibility tests
- [ ] Integration tests (si aplica)

## Notas Adicionales
[Cualquier consideración especial, limitaciones conocidas, o decisiones de diseño importantes]
