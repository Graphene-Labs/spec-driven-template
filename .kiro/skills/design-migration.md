# Design Pattern: Migration (Migración Técnica)

Este skill especializado documenta el patrón de diseño para migraciones técnicas entre tecnologías.

## Alcance

**Técnico** - Cambio de una tecnología a otra sin agregar funcionalidad nueva.

## Cuándo Usar

Usa este patrón cuando:
- Cambias de una tecnología a otra
- NO agregas funcionalidad nueva
- Hay breaking changes
- Necesitas plan de rollout
- Requiere coordinación de equipo

## Elementos Clave del Patrón

### 1. Objetivo y Justificación

Define claramente por qué migrar:

```markdown
## Objetivo
Migrar de Material-UI v4 a Shadcn/ui

## Justificación
- **Performance**: Shadcn/ui es más ligero (bundle size -40%)
- **Mantenibilidad**: Componentes más simples y customizables
- **Modernidad**: Usa Tailwind CSS y Radix UI
- **Costo**: Shadcn/ui es gratuito, MUI requiere licencia Pro

## Beneficios Esperados
- Reducción de bundle size de 500KB a 300KB
- Mejor performance en runtime
- Desarrollo más rápido con Tailwind
- Mayor flexibilidad en customización
```

### 2. Alcance de la Migración

Identifica qué se verá afectado:

```typescript
// Componentes a migrar
const COMPONENTS_TO_MIGRATE = [
  { from: 'MUI Button', to: 'Shadcn Button', files: 45 },
  { from: 'MUI TextField', to: 'Shadcn Input', files: 32 },
  { from: 'MUI Dialog', to: 'Shadcn Dialog', files: 18 },
  { from: 'MUI Select', to: 'Shadcn Select', files: 15 },
  // ...
];

// Archivos afectados
- src/components/ui/* (todos)
- src/features/*/components/* (parcial)
- src/pages/* (parcial)
```

### 3. Estrategia de Migración

Define el enfoque:

```markdown
## Estrategia: Incremental (Strangler Pattern)

### Fase 1: Preparación (1 semana)
1. Instalar Shadcn/ui y dependencias
2. Configurar Tailwind CSS
3. Crear componentes base de Shadcn
4. Documentar mapeo de componentes

### Fase 2: Migración Incremental (4 semanas)
1. Semana 1: Componentes básicos (Button, Input, Label)
2. Semana 2: Componentes de formulario (Select, Checkbox, Radio)
3. Semana 3: Componentes complejos (Dialog, Dropdown, Tabs)
4. Semana 4: Componentes específicos (DataTable, DatePicker)

### Fase 3: Limpieza (1 semana)
1. Remover dependencias de MUI
2. Limpiar código legacy
3. Actualizar documentación
4. Verificar bundle size
```

**Enfoques posibles:**
- **Incremental**: Migrar componente por componente (recomendado)
- **Big Bang**: Migrar todo de una vez (riesgoso)
- **Strangler Pattern**: Nueva funcionalidad usa nueva tech, legacy se migra gradualmente

### 4. Mapeo de Componentes

Documenta equivalencias:

```typescript
// migration-map.ts
export const COMPONENT_MAPPING = {
  // Básicos
  'Button': {
    from: '@mui/material/Button',
    to: '@/components/ui/button',
    changes: [
      'variant="contained" → variant="default"',
      'variant="outlined" → variant="outline"',
      'variant="text" → variant="ghost"',
      'color="primary" → usar className',
    ],
  },
  
  // Formularios
  'TextField': {
    from: '@mui/material/TextField',
    to: '@/components/ui/input',
    changes: [
      'Separar en Label + Input',
      'error prop → usar className con error styles',
      'helperText → agregar <p> separado',
    ],
  },
  
  // Complejos
  'Dialog': {
    from: '@mui/material/Dialog',
    to: '@/components/ui/dialog',
    changes: [
      'open prop → usar Dialog state',
      'onClose → usar onOpenChange',
      'DialogTitle → DialogHeader + DialogTitle',
      'DialogContent → DialogContent (similar)',
      'DialogActions → DialogFooter',
    ],
  },
};
```

### 5. Breaking Changes

Documenta cambios que rompen compatibilidad:

```markdown
## Breaking Change 1: Button API

**Antes (MUI):**
```tsx
<Button variant="contained" color="primary" size="large">
  Click me
</Button>
```

**Después (Shadcn):**
```tsx
<Button variant="default" size="lg" className="bg-blue-600">
  Click me
</Button>
```

**Impacto:** 45 archivos
**Solución:** Buscar y reemplazar con codemod

## Breaking Change 2: TextField → Input + Label

**Antes:**
```tsx
<TextField
  label="Email"
  error={!!errors.email}
  helperText={errors.email?.message}
/>
```

**Después:**
```tsx
<div>
  <Label htmlFor="email">Email</Label>
  <Input id="email" className={errors.email ? 'border-red-500' : ''} />
  {errors.email && <p className="text-sm text-red-500">{errors.email.message}</p>}
</div>
```

**Impacto:** 32 archivos
**Solución:** Migración manual + helper component
```

### 6. Plan de Testing

Asegura que nada se rompa:

```typescript
// tests/migration.test.tsx
describe('MUI to Shadcn Migration', () => {
  describe('Button Migration', () => {
    it('renders with correct variant', () => {
      render(<Button variant="default">Click</Button>);
      expect(screen.getByRole('button')).toBeInTheDocument();
    });

    it('handles click events', () => {
      const onClick = jest.fn();
      render(<Button onClick={onClick}>Click</Button>);
      fireEvent.click(screen.getByRole('button'));
      expect(onClick).toHaveBeenCalled();
    });
  });

  describe('Visual Regression', () => {
    it('Button looks the same', async () => {
      const { container } = render(<Button>Click</Button>);
      expect(container).toMatchSnapshot();
    });
  });
});
```

**Estrategia:**
- Tests unitarios para cada componente migrado
- Visual regression tests (Chromatic/Percy)
- E2E tests para flujos críticos
- Manual testing en staging

### 7. Plan de Rollback

Prepara plan B:

```markdown
## Criterios para Rollback

Si ocurre alguno de estos:
- Error rate > 5% en producción
- Feature crítico roto
- Performance degradada > 20%
- Bugs críticos no resueltos en 24h

## Pasos para Rollback

1. Revertir PR de migración
2. Desplegar versión anterior
3. Verificar que todo funciona
4. Analizar qué salió mal
5. Planear nueva estrategia

## Prevención

- Feature flags para rollout gradual
- Canary deployment (5% → 25% → 50% → 100%)
- Monitoreo activo durante rollout
```

### 8. Dependencias

Gestiona paquetes:

```json
// package.json - Antes
{
  "dependencies": {
    "@mui/material": "^4.12.4",
    "@mui/icons-material": "^4.11.3",
    "@emotion/react": "^11.10.5",
    "@emotion/styled": "^11.10.5"
  }
}

// package.json - Después
{
  "dependencies": {
    "@radix-ui/react-dialog": "^1.0.5",
    "@radix-ui/react-dropdown-menu": "^2.0.6",
    "class-variance-authority": "^0.7.0",
    "clsx": "^2.0.0",
    "tailwind-merge": "^2.0.0"
  },
  "devDependencies": {
    "tailwindcss": "^3.3.0"
  }
}
```

### 9. Codemods (Automatización)

Automatiza cambios repetitivos:

```typescript
// codemods/mui-to-shadcn.ts
import { Transform } from 'jscodeshift';

const transform: Transform = (file, api) => {
  const j = api.jscodeshift;
  const root = j(file.source);

  // Reemplazar imports
  root
    .find(j.ImportDeclaration, {
      source: { value: '@mui/material/Button' },
    })
    .replaceWith(() =>
      j.importDeclaration(
        [j.importSpecifier(j.identifier('Button'))],
        j.literal('@/components/ui/button')
      )
    );

  // Reemplazar props
  root
    .find(j.JSXElement, {
      openingElement: { name: { name: 'Button' } },
    })
    .forEach((path) => {
      const attributes = path.value.openingElement.attributes;
      
      attributes?.forEach((attr) => {
        if (attr.type === 'JSXAttribute' && attr.name.name === 'variant') {
          if (attr.value?.value === 'contained') {
            attr.value.value = 'default';
          } else if (attr.value?.value === 'outlined') {
            attr.value.value = 'outline';
          }
        }
      });
    });

  return root.toSource();
};

export default transform;
```

**Uso:**
```bash
npx jscodeshift -t codemods/mui-to-shadcn.ts src/**/*.tsx
```

### 10. Timeline y Riesgos

Planifica y mitiga:

```markdown
## Timeline

- **Semana 1**: Preparación y setup
- **Semanas 2-5**: Migración incremental
- **Semana 6**: Testing y limpieza
- **Semana 7**: Rollout gradual a producción

Total: 7 semanas

## Riesgos

### Riesgo 1: Componentes custom rotos
- **Probabilidad**: Media
- **Impacto**: Alto
- **Mitigación**: Testing exhaustivo, rollout gradual

### Riesgo 2: Performance degradada
- **Probabilidad**: Baja
- **Impacto**: Alto
- **Mitigación**: Benchmarks antes/después, monitoreo

### Riesgo 3: Equipo no familiarizado con Shadcn
- **Probabilidad**: Alta
- **Impacto**: Medio
- **Mitigación**: Documentación, training sessions
```

## Ejemplo: MUI → Shadcn/ui

Ver secciones anteriores para ejemplo completo.

## Anti-Patrones (NO Hacer)

### ❌ Big Bang sin plan de rollback
```markdown
// MAL
Día 1: Migrar todo
Día 2: Desplegar a producción
Día 3: 🔥 Todo roto
```

**Solución:** Migración incremental con feature flags.

### ❌ No documentar breaking changes
```typescript
// MAL: Cambiar API sin documentar
// Nadie sabe qué cambió
```

**Solución:** Documentar cada breaking change.

### ❌ No testear
```typescript
// MAL: "Se ve bien, deployemos"
```

**Solución:** Tests automatizados + manual testing.

## Checklist de Completitud

- [ ] Objetivo y justificación claros
- [ ] Alcance definido (archivos, componentes)
- [ ] Estrategia de migración elegida
- [ ] Mapeo de componentes documentado
- [ ] Breaking changes identificados
- [ ] Plan de testing definido
- [ ] Plan de rollback preparado
- [ ] Dependencias actualizadas
- [ ] Codemods creados (si aplica)
- [ ] Timeline realista
- [ ] Riesgos identificados y mitigados
- [ ] Documentación actualizada
- [ ] Equipo entrenado

## Referencias

- **Template**: `.kiro/templates/design/migration.md`
- **jscodeshift**: https://github.com/facebook/jscodeshift
- **Strangler Pattern**: https://martinfowler.com/bliki/StranglerFigApplication.html
