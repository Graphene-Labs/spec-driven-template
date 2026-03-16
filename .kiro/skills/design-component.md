# Design Pattern: Component (Componente UI Reutilizable)

Este skill especializado documenta el patrón de diseño para componentes UI reutilizables.

## Alcance

**Pequeño** - Un componente UI aislado sin lógica de negocio compleja.

## Cuándo Usar

Usa este patrón cuando:
- Creas UN solo componente reutilizable
- NO toca APIs
- NO toca rutas
- NO tiene lógica de negocio compleja
- Va en `src/components/ui/` o `src/components/[nombre]/`

## Estructura de Archivos

```
components/[nombre]/
├── [Nombre].tsx           # Componente principal
├── [Nombre].module.scss   # Estilos (si necesario)
├── [Nombre].types.ts      # TypeScript types
└── index.ts               # Barrel export
```

## Elementos Clave del Patrón

### 1. Props/API del Componente

Define una interface TypeScript clara con todas las props:

```typescript
interface [Nombre]Props {
  // Props requeridas
  id: string;
  
  // Props opcionales con defaults
  variant?: 'primary' | 'secondary' | 'tertiary';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  loading?: boolean;
  
  // Callbacks
  onClick?: () => void;
  onChange?: (value: string) => void;
  
  // Composición
  children?: React.ReactNode;
  className?: string;
}
```

**Principios:**
- Props requeridas primero, opcionales después
- Usar tipos literales para variantes
- Incluir className para extensibilidad
- Documentar props complejas con JSDoc

### 2. Estados Internos

Identifica qué estados necesita el componente:

```typescript
// Estado de UI
const [isOpen, setIsOpen] = useState(false);
const [isFocused, setIsFocused] = useState(false);

// Estado de datos
const [value, setValue] = useState<string>('');

// Estado derivado (evitar si es posible)
const isValid = useMemo(() => validateValue(value), [value]);
```

**Principios:**
- Minimizar estado interno
- Preferir props controladas cuando sea posible
- Usar useMemo para cálculos costosos
- Documentar por qué existe cada estado

### 3. Dependencias

Lista todas las dependencias del componente:

**Shadcn/ui:**
- Componentes base que usarás (Button, Input, Dialog, etc.)

**Hooks:**
- Custom hooks necesarios
- Hooks de React (useState, useEffect, useCallback, etc.)

**Utils:**
- Funciones de utilidad
- Helpers de validación
- Formatters

**Librerías externas:**
- date-fns para fechas
- clsx para clases condicionales
- react-hook-form para formularios

**Principios:**
- Minimizar dependencias externas
- Reutilizar componentes de Shadcn/ui
- Extraer lógica compleja a custom hooks

### 4. Estilos

Define estrategia de estilos:

**Tailwind classes (preferido):**
```typescript
<div className="flex items-center gap-2 p-4 rounded-lg bg-white shadow-sm">
```

**SCSS module (casos especiales):**
```scss
// [Nombre].module.scss
.container {
  // Estilos que no se pueden hacer con Tailwind
  background: linear-gradient(45deg, #fff, #f0f0f0);
}
```

**Variantes con clsx:**
```typescript
const buttonClasses = clsx(
  'px-4 py-2 rounded-md font-medium transition-colors',
  {
    'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
    'bg-gray-200 text-gray-900 hover:bg-gray-300': variant === 'secondary',
    'opacity-50 cursor-not-allowed': disabled,
  }
);
```

**Principios:**
- Tailwind primero, SCSS solo cuando sea necesario
- Usar clsx para clases condicionales
- Mantener consistencia con design system
- Documentar decisiones de estilo no obvias

### 5. Variantes

Define todas las variantes del componente:

**Variantes visuales:**
- primary, secondary, tertiary
- success, warning, error, info
- outlined, filled, ghost

**Variantes de tamaño:**
- sm, md, lg, xl
- compact, comfortable, spacious

**Estados:**
- default, hover, active, focus, disabled
- loading, success, error

**Principios:**
- Usar tipos literales para variantes
- Documentar cuándo usar cada variante
- Mantener consistencia con design system
- Limitar número de variantes (máximo 3-4 por dimensión)

### 6. Accesibilidad

Asegurar que el componente sea accesible:

**ARIA labels:**
```typescript
<button
  aria-label="Cerrar modal"
  aria-pressed={isPressed}
  aria-expanded={isExpanded}
  aria-controls="menu-id"
>
```

**Navegación por teclado:**
- Tab para navegar
- Enter/Space para activar
- Escape para cerrar
- Arrow keys para navegación en listas

**Screen readers:**
- Usar elementos semánticos (button, nav, main, etc.)
- Agregar aria-live para cambios dinámicos
- Incluir aria-describedby para descripciones

**Contraste de colores:**
- Mínimo 4.5:1 para texto normal
- Mínimo 3:1 para texto grande
- Verificar con herramientas de contraste

**Focus visible:**
```typescript
className="focus:outline-none focus:ring-2 focus:ring-blue-500 focus:ring-offset-2"
```

**Principios:**
- Accesibilidad desde el inicio, no como agregado
- Probar con teclado y screen reader
- Seguir WAI-ARIA guidelines
- Documentar comportamiento de accesibilidad

### 7. Testing

Define estrategia de testing:

**Unit tests (comportamiento):**
```typescript
describe('Button', () => {
  it('calls onClick when clicked', () => {
    const onClick = jest.fn();
    render(<Button onClick={onClick}>Click me</Button>);
    fireEvent.click(screen.getByText('Click me'));
    expect(onClick).toHaveBeenCalledTimes(1);
  });

  it('is disabled when disabled prop is true', () => {
    render(<Button disabled>Click me</Button>);
    expect(screen.getByText('Click me')).toBeDisabled();
  });
});
```

**Visual regression tests:**
- Storybook + Chromatic
- Capturar todas las variantes
- Detectar cambios visuales no intencionados

**Accessibility tests:**
```typescript
it('has no accessibility violations', async () => {
  const { container } = render(<Button>Click me</Button>);
  const results = await axe(container);
  expect(results).toHaveNoViolations();
});
```

**Integration tests (si aplica):**
- Probar interacción con otros componentes
- Probar flujos completos

**Principios:**
- Test behavior, not implementation
- Cubrir casos edge
- Incluir tests de accesibilidad
- Mantener tests simples y legibles

## Ejemplos de Uso

### Ejemplo 1: Button Component

```typescript
interface ButtonProps {
  variant?: 'primary' | 'secondary' | 'ghost';
  size?: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  loading?: boolean;
  onClick?: () => void;
  children: React.ReactNode;
  className?: string;
}

export function Button({
  variant = 'primary',
  size = 'md',
  disabled = false,
  loading = false,
  onClick,
  children,
  className,
}: ButtonProps) {
  const buttonClasses = clsx(
    'rounded-md font-medium transition-colors',
    {
      'px-3 py-1.5 text-sm': size === 'sm',
      'px-4 py-2 text-base': size === 'md',
      'px-6 py-3 text-lg': size === 'lg',
      'bg-blue-600 text-white hover:bg-blue-700': variant === 'primary',
      'bg-gray-200 text-gray-900 hover:bg-gray-300': variant === 'secondary',
      'bg-transparent hover:bg-gray-100': variant === 'ghost',
      'opacity-50 cursor-not-allowed': disabled || loading,
    },
    className
  );

  return (
    <button
      className={buttonClasses}
      onClick={onClick}
      disabled={disabled || loading}
      aria-busy={loading}
    >
      {loading ? <Spinner /> : children}
    </button>
  );
}
```

### Ejemplo 2: DatePicker Component

```typescript
interface DatePickerProps {
  value?: Date;
  onChange?: (date: Date) => void;
  minDate?: Date;
  maxDate?: Date;
  disabled?: boolean;
  placeholder?: string;
  className?: string;
}

export function DatePicker({
  value,
  onChange,
  minDate,
  maxDate,
  disabled = false,
  placeholder = 'Seleccionar fecha',
  className,
}: DatePickerProps) {
  const [isOpen, setIsOpen] = useState(false);
  const [selectedDate, setSelectedDate] = useState<Date | undefined>(value);

  const handleSelect = (date: Date) => {
    setSelectedDate(date);
    onChange?.(date);
    setIsOpen(false);
  };

  return (
    <Popover open={isOpen} onOpenChange={setIsOpen}>
      <PopoverTrigger asChild>
        <Button
          variant="secondary"
          disabled={disabled}
          className={clsx('justify-start text-left', className)}
          aria-label="Seleccionar fecha"
        >
          <CalendarIcon className="mr-2 h-4 w-4" />
          {selectedDate ? format(selectedDate, 'PPP') : placeholder}
        </Button>
      </PopoverTrigger>
      <PopoverContent className="w-auto p-0">
        <Calendar
          mode="single"
          selected={selectedDate}
          onSelect={handleSelect}
          disabled={(date) =>
            (minDate && date < minDate) || (maxDate && date > maxDate)
          }
        />
      </PopoverContent>
    </Popover>
  );
}
```

## Anti-Patrones (NO Hacer)

### ❌ Componente con lógica de negocio
```typescript
// MAL: Componente llama API directamente
function UserCard({ userId }: { userId: string }) {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch(`/api/users/${userId}`)
      .then(res => res.json())
      .then(setUser);
  }, [userId]);
  
  return <div>{user?.name}</div>;
}
```

**Solución:** Usa `feature.md` para componentes con lógica de negocio.

### ❌ Demasiadas props
```typescript
// MAL: Componente con 20+ props
interface ButtonProps {
  variant: string;
  size: string;
  color: string;
  backgroundColor: string;
  borderColor: string;
  borderWidth: number;
  borderRadius: number;
  padding: string;
  margin: string;
  // ... 15 props más
}
```

**Solución:** Agrupa props relacionadas o usa variantes predefinidas.

### ❌ Estado global en componente reutilizable
```typescript
// MAL: Componente accede a Zustand store
function Button() {
  const theme = useThemeStore(state => state.theme);
  // ...
}
```

**Solución:** Pasa theme como prop o usa Context.

## Checklist de Completitud

Antes de considerar el componente completo, verifica:

- [ ] Props están tipadas con TypeScript
- [ ] Todas las variantes están implementadas
- [ ] Estilos son consistentes con design system
- [ ] Componente es accesible (ARIA, keyboard, screen reader)
- [ ] Tests unitarios cubren comportamiento principal
- [ ] Tests de accesibilidad pasan
- [ ] Documentación en Storybook (si aplica)
- [ ] Componente es reutilizable (no tiene lógica de negocio)
- [ ] Performance es aceptable (no re-renders innecesarios)
- [ ] Funciona en todos los navegadores soportados

## Referencias

- **Template**: `.kiro/templates/design/component.md`
- **Shadcn/ui**: https://ui.shadcn.com/
- **WAI-ARIA**: https://www.w3.org/WAI/ARIA/apg/
- **Testing Library**: https://testing-library.com/
