# Design Pattern: Refactor (Refactorización)

Este skill especializado documenta el patrón de diseño para refactorizaciones de código existente.

## Alcance

**Técnico** - Mejora de código existente sin cambiar funcionalidad.

## Cuándo Usar

Usa este patrón cuando:
- Mejoras código existente
- NO cambias funcionalidad
- NO agregas features nuevas
- Mejoras: performance, mantenibilidad, testabilidad
- Reduces deuda técnica

## Elementos Clave del Patrón

### 1. Motivación

Define por qué refactorizar:

```markdown
## Problemas Actuales

1. **Componente demasiado grande**: UserProfile.tsx tiene 800 líneas
2. **Lógica duplicada**: Validación de email en 5 lugares diferentes
3. **Difícil de testear**: Lógica mezclada con UI
4. **Performance**: Re-renders innecesarios

## Beneficios Esperados

- Reducir complejidad ciclomática de 45 a <10
- Aumentar cobertura de tests de 40% a 80%
- Mejorar performance (reducir re-renders 60%)
- Facilitar mantenimiento futuro
```

### 2. Estado Actual vs Deseado

Muestra el antes y después:

```typescript
// ANTES: Todo en un componente gigante
function UserProfile() {
  const [user, setUser] = useState(null);
  const [isEditing, setIsEditing] = useState(false);
  const [formData, setFormData] = useState({});
  const [errors, setErrors] = useState({});
  const [isLoading, setIsLoading] = useState(false);
  
  useEffect(() => {
    fetch('/api/user')
      .then(res => res.json())
      .then(setUser);
  }, []);
  
  const handleSubmit = async (e) => {
    e.preventDefault();
    
    // Validación inline
    const newErrors = {};
    if (!formData.email.includes('@')) {
      newErrors.email = 'Email inválido';
    }
    if (formData.name.length < 3) {
      newErrors.name = 'Nombre muy corto';
    }
    
    if (Object.keys(newErrors).length > 0) {
      setErrors(newErrors);
      return;
    }
    
    setIsLoading(true);
    try {
      await fetch('/api/user', {
        method: 'PUT',
        body: JSON.stringify(formData),
      });
      setIsEditing(false);
    } catch (error) {
      console.error(error);
    } finally {
      setIsLoading(false);
    }
  };
  
  // 700 líneas más de JSX...
  return (
    <div>
      {/* Montón de JSX mezclado */}
    </div>
  );
}

// DESPUÉS: Separado en responsabilidades
function UserProfile() {
  const { user, isLoading } = useUser();
  const [isEditing, setIsEditing] = useState(false);
  
  return (
    <div>
      <UserProfileHeader user={user} onEdit={() => setIsEditing(true)} />
      
      {isEditing ? (
        <UserProfileForm
          user={user}
          onCancel={() => setIsEditing(false)}
          onSuccess={() => setIsEditing(false)}
        />
      ) : (
        <UserProfileView user={user} />
      )}
      
      {isLoading && <LoadingSpinner />}
    </div>
  );
}

// hooks/useUser.ts
export function useUser() {
  return useQuery({
    queryKey: ['user'],
    queryFn: () => userService.getCurrent(),
  });
}

// components/UserProfileForm.tsx
export function UserProfileForm({ user, onCancel, onSuccess }) {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(userSchema),
    defaultValues: user,
  });
  
  const { mutate, isLoading } = useUpdateUser();
  
  const onSubmit = (data) => {
    mutate(data, {
      onSuccess,
    });
  };
  
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {/* Formulario limpio */}
    </form>
  );
}
```

### 3. Cambios Específicos

Documenta cada cambio:

```markdown
## Cambio 1: Extraer lógica a custom hook

**Antes:**
```tsx
function UserProfile() {
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    fetch('/api/user')
      .then(res => res.json())
      .then(setUser);
  }, []);
  
  // ...
}
```

**Después:**
```tsx
// hooks/useUser.ts
export function useUser() {
  return useQuery({
    queryKey: ['user'],
    queryFn: () => userService.getCurrent(),
  });
}

// Componente
function UserProfile() {
  const { user, isLoading } = useUser();
  // ...
}
```

**Razón:** Separar lógica de datos de UI, reutilizable, más fácil de testear

## Cambio 2: Extraer validación a Zod schema

**Antes:**
```tsx
const newErrors = {};
if (!formData.email.includes('@')) {
  newErrors.email = 'Email inválido';
}
if (formData.name.length < 3) {
  newErrors.name = 'Nombre muy corto';
}
```

**Después:**
```tsx
const userSchema = z.object({
  email: z.string().email('Email inválido'),
  name: z.string().min(3, 'Nombre muy corto'),
});
```

**Razón:** Validación declarativa, reutilizable, type-safe

## Cambio 3: Separar componentes

**Antes:** 800 líneas en un archivo

**Después:**
- UserProfile.tsx (50 líneas) - Orquestador
- UserProfileHeader.tsx (30 líneas)
- UserProfileForm.tsx (100 líneas)
- UserProfileView.tsx (80 líneas)

**Razón:** Responsabilidad única, más fácil de entender y mantener
```

### 4. Patrones Aplicados

Documenta patrones de diseño:

```typescript
// Patrón 1: Custom Hooks (Separation of Concerns)
// Antes: Lógica mezclada en componente
// Después: Lógica en hooks reutilizables

// Patrón 2: Composition over Inheritance
// Antes: Componente monolítico
// Después: Componentes pequeños compuestos

// Patrón 3: Single Responsibility Principle
// Antes: Componente hace todo
// Después: Cada componente/hook tiene una responsabilidad

// Patrón 4: Dependency Injection
// Antes: Componente llama API directamente
// Después: Service inyectado via hook

// Ejemplo de aplicación
// ANTES: Violación de SRP
function UserProfile() {
  // Fetch data
  // Validate form
  // Render UI
  // Handle errors
  // Manage state
}

// DESPUÉS: SRP aplicado
function UserProfile() {
  const { user } = useUser();           // Data fetching
  return <UserProfileView user={user} />; // Render UI
}

function UserProfileForm() {
  const { register, handleSubmit } = useForm({
    resolver: zodResolver(userSchema),  // Validation
  });
  const { mutate } = useUpdateUser();   // Data mutation
  
  return <form>{/* ... */}</form>;
}
```

### 5. Estrategia de Refactorización

Define el enfoque:

```markdown
## Enfoque: Incremental

### Paso 1: Extraer hooks (1 día)
- Crear useUser hook
- Crear useUpdateUser hook
- Actualizar componente para usar hooks
- Verificar que funciona igual

### Paso 2: Extraer validación (0.5 días)
- Crear userSchema con Zod
- Integrar con React Hook Form
- Remover validación manual
- Verificar que funciona igual

### Paso 3: Separar componentes (1 día)
- Crear UserProfileHeader
- Crear UserProfileForm
- Crear UserProfileView
- Actualizar UserProfile para usar subcomponentes
- Verificar que funciona igual

### Paso 4: Optimizar performance (0.5 días)
- Agregar React.memo donde sea necesario
- Usar useCallback para funciones
- Verificar reducción de re-renders

### Paso 5: Tests (1 día)
- Tests para hooks
- Tests para componentes
- Verificar cobertura > 80%

Total: 4 días
```

### 6. Testing

Asegura que funcionalidad no cambia:

```typescript
// ANTES del refactor: Capturar comportamiento actual
describe('UserProfile - Before Refactor', () => {
  it('loads and displays user data', async () => {
    render(<UserProfile />);
    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument();
    });
  });

  it('validates email on submit', async () => {
    render(<UserProfile />);
    fireEvent.click(screen.getByText('Edit'));
    fireEvent.change(screen.getByLabelText('Email'), {
      target: { value: 'invalid' },
    });
    fireEvent.click(screen.getByText('Save'));
    
    expect(screen.getByText('Email inválido')).toBeInTheDocument();
  });
});

// DESPUÉS del refactor: Mismo comportamiento
describe('UserProfile - After Refactor', () => {
  it('loads and displays user data', async () => {
    render(<UserProfile />);
    await waitFor(() => {
      expect(screen.getByText('John Doe')).toBeInTheDocument();
    });
  });

  it('validates email on submit', async () => {
    render(<UserProfile />);
    fireEvent.click(screen.getByText('Edit'));
    fireEvent.change(screen.getByLabelText('Email'), {
      target: { value: 'invalid' },
    });
    fireEvent.click(screen.getByText('Save'));
    
    expect(screen.getByText('Email inválido')).toBeInTheDocument();
  });
});

// Tests adicionales para código refactorizado
describe('useUser hook', () => {
  it('fetches user data', async () => {
    const { result } = renderHook(() => useUser());
    
    await waitFor(() => {
      expect(result.current.user).toEqual({ name: 'John Doe' });
    });
  });
});
```

**Estrategia:**
1. Escribir tests para comportamiento actual (si no existen)
2. Refactorizar código
3. Verificar que tests siguen pasando
4. Agregar tests para nuevo código

### 7. Métricas de Éxito

Define cómo medir mejora:

```markdown
## Métricas Cuantitativas

| Métrica | Antes | Después | Mejora |
|---------|-------|---------|--------|
| Líneas de código | 800 | 350 | -56% |
| Complejidad ciclomática | 45 | 8 | -82% |
| Cobertura de tests | 40% | 85% | +112% |
| Re-renders por interacción | 15 | 6 | -60% |
| Tiempo de carga | 1.2s | 0.8s | -33% |

## Métricas Cualitativas

- ✅ Código más fácil de entender
- ✅ Más fácil de mantener
- ✅ Más fácil de testear
- ✅ Mejor separación de responsabilidades
- ✅ Más reutilizable
```

### 8. Performance

Optimiza durante refactor:

```typescript
// Optimización 1: React.memo
const UserProfileView = memo(function UserProfileView({ user }) {
  return (
    <div>
      <h2>{user.name}</h2>
      <p>{user.email}</p>
    </div>
  );
});

// Optimización 2: useCallback
function UserProfile() {
  const handleEdit = useCallback(() => {
    setIsEditing(true);
  }, []);
  
  return <UserProfileHeader onEdit={handleEdit} />;
}

// Optimización 3: useMemo
function UserStats({ user }) {
  const stats = useMemo(() => {
    return calculateComplexStats(user);
  }, [user]);
  
  return <div>{stats}</div>;
}

// Optimización 4: Code splitting
const UserProfileForm = lazy(() => import('./UserProfileForm'));

function UserProfile() {
  return (
    <Suspense fallback={<Spinner />}>
      {isEditing && <UserProfileForm />}
    </Suspense>
  );
}
```

### 9. Code Review Checklist

Verifica calidad del refactor:

```markdown
## Checklist

### Funcionalidad
- [ ] Comportamiento no cambió
- [ ] Todos los tests pasan
- [ ] No hay regresiones

### Código
- [ ] Sigue estándares del proyecto
- [ ] No hay código duplicado
- [ ] Nombres claros y descriptivos
- [ ] Comentarios explican "por qué", no "qué"
- [ ] No hay console.logs olvidados

### Arquitectura
- [ ] Responsabilidades bien separadas
- [ ] Componentes pequeños y enfocados
- [ ] Hooks reutilizables
- [ ] Patrones aplicados correctamente

### Performance
- [ ] No hay re-renders innecesarios
- [ ] Memoization apropiada
- [ ] Code splitting donde corresponde

### Tests
- [ ] Cobertura aumentó
- [ ] Tests son claros y mantenibles
- [ ] Tests unitarios para lógica
- [ ] Tests de integración para flujos

### Documentación
- [ ] Comentarios actualizados
- [ ] README actualizado (si aplica)
- [ ] PR description clara
```

## Ejemplo: Refactor de UserProfile

Ver secciones anteriores para ejemplo completo.

## Anti-Patrones (NO Hacer)

### ❌ Refactorizar y agregar features al mismo tiempo
```typescript
// MAL: Refactor + nueva funcionalidad
function UserProfile() {
  // Refactorizar componente
  // + Agregar feature de avatar
  // + Agregar feature de notificaciones
}
```

**Solución:** Refactor primero, features después.

### ❌ Refactor sin tests
```typescript
// MAL: Cambiar todo sin tests
// ¿Cómo sé que no rompí nada?
```

**Solución:** Tests primero, refactor después.

### ❌ Over-engineering
```typescript
// MAL: Crear 50 abstracciones para 100 líneas de código
class UserProfileFactory {
  createUserProfileBuilder() {
    return new UserProfileBuilder()
      .withStrategy(new UserProfileStrategy())
      .withAdapter(new UserProfileAdapter());
  }
}
```

**Solución:** Refactorizar lo necesario, no más.

### ❌ Refactor sin plan
```typescript
// MAL: "Voy a cambiar cosas hasta que se vea mejor"
```

**Solución:** Plan claro con pasos definidos.

## Checklist de Completitud

- [ ] Motivación clara (problemas y beneficios)
- [ ] Estado actual vs deseado documentado
- [ ] Cambios específicos listados con razones
- [ ] Patrones aplicados documentados
- [ ] Estrategia de refactorización definida
- [ ] Tests escritos/actualizados
- [ ] Funcionalidad no cambió
- [ ] Performance igual o mejor
- [ ] Métricas de éxito definidas y medidas
- [ ] Code review checklist completado
- [ ] Documentación actualizada
- [ ] Equipo notificado de cambios

## Referencias

- **Template**: `.kiro/templates/design/refactor.md`
- **Refactoring (Martin Fowler)**: https://refactoring.com/
- **Clean Code**: https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882
- **SOLID Principles**: https://en.wikipedia.org/wiki/SOLID
