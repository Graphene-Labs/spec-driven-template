# Design Pattern: Feature (Feature Completo)

Este skill especializado documenta el patrón de diseño para features completos que incluyen UI, backend, rutas y estado.

## Alcance

**Grande** - Feature completo con componentes + APIs + rutas + estado + lógica de negocio.

## Cuándo Usar

Usa este patrón cuando:
- Construyes funcionalidad completa de principio a fin
- Incluye: Componentes + APIs + Rutas + Estado
- Tiene lógica de negocio
- Maneja múltiples interacciones
- Va en `src/features/[nombre]/`

## Estructura de Archivos

```
features/[nombre]/
├── components/          # Componentes específicos del feature
│   ├── FeatureMain.tsx
│   ├── FeatureForm.tsx
│   └── FeatureList.tsx
├── hooks/              # Hooks personalizados
│   ├── useFeatureData.ts
│   └── useFeatureActions.ts
├── services/           # Lógica de API y negocio
│   ├── featureService.ts
│   └── featureClient.ts
├── types/              # TypeScript types
│   └── index.ts
├── utils/              # Utilidades del feature
│   └── validators.ts
├── store/              # Estado global (si necesario)
│   └── featureStore.ts
└── index.ts            # Barrel exports
```

## Elementos Clave del Patrón

### 1. Componentes del Feature

Organiza componentes por responsabilidad:

```typescript
// components/BonusActivation.tsx - Componente principal
export function BonusActivation() {
  const { bonuses, isLoading } = useBonuses();
  const { activateBonus } = useActivateBonus();

  return (
    <div className="space-y-6">
      <BonusHeader />
      <BonusList bonuses={bonuses} onActivate={activateBonus} />
      {isLoading && <LoadingSpinner />}
    </div>
  );
}

// components/BonusList.tsx - Subcomponente
interface BonusListProps {
  bonuses: Bonus[];
  onActivate: (id: string) => void;
}

export function BonusList({ bonuses, onActivate }: BonusListProps) {
  return (
    <div className="grid gap-4">
      {bonuses.map((bonus) => (
        <BonusCard key={bonus.id} bonus={bonus} onActivate={onActivate} />
      ))}
    </div>
  );
}
```

**Principios:**
- Componente principal orquesta el feature
- Subcomponentes manejan partes específicas
- Reutilizar componentes del design system
- Extraer componentes complejos a archivos separados

### 2. Flujo de Datos

Define cómo fluyen los datos:

```
Usuario → Componente → Hook → Service → API
                ↓
              Store (si necesario)
                ↓
         Componente (re-render)
```

**Ejemplo:**
```typescript
// 1. Usuario hace click
<Button onClick={() => activateBonus(bonusId)}>Activar</Button>

// 2. Hook maneja la acción
function useActivateBonus() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: (id: string) => bonusService.activate(id),
    onSuccess: () => {
      queryClient.invalidateQueries(['bonuses']);
      toast.success('Bono activado');
    },
  });
}

// 3. Service llama a API
class BonusService {
  async activate(id: string) {
    return bonusClient.post(`/bonuses/${id}/activate`);
  }
}

// 4. Estado se actualiza automáticamente por React Query
```

### 3. State Management

Estrategia de manejo de estado:

```typescript
// Estado Local (useState)
function BonusForm() {
  const [amount, setAmount] = useState('');
  const [isValid, setIsValid] = useState(false);
  // Para estado de UI simple
}

// Estado del Servidor (TanStack Query)
function useBonuses() {
  return useQuery({
    queryKey: ['bonuses'],
    queryFn: () => bonusService.getAll(),
    staleTime: 60000, // 1 minuto
  });
}

// Estado Global (Zustand) - solo si es necesario
interface BonusStore {
  selectedBonus: Bonus | null;
  setSelectedBonus: (bonus: Bonus | null) => void;
}

export const useBonusStore = create<BonusStore>((set) => ({
  selectedBonus: null,
  setSelectedBonus: (bonus) => set({ selectedBonus: bonus }),
}));
```

**Principios:**
- Estado local para UI simple
- TanStack Query para datos del servidor
- Zustand solo para estado compartido entre componentes
- Minimizar estado global

### 4. Rutas

Define rutas del feature:

```typescript
// routes/bonusRoutes.tsx
import { BonusPage } from '@/features/bonus';
import { ProtectedRoute } from '@/components/ProtectedRoute';

export const bonusRoutes = [
  {
    path: '/bonuses',
    element: (
      <ProtectedRoute>
        <BonusPage />
      </ProtectedRoute>
    ),
  },
  {
    path: '/bonuses/:id',
    element: (
      <ProtectedRoute>
        <BonusDetailPage />
      </ProtectedRoute>
    ),
  },
];
```

**Principios:**
- Agrupar rutas relacionadas
- Usar ProtectedRoute para rutas privadas
- Parámetros de URL para recursos específicos
- Lazy loading para code splitting

### 5. Integraciones de API

Define servicios y endpoints:

```typescript
// services/bonusService.ts
import { bonusClient } from './bonusClient';
import type { Bonus, CreateBonusParams } from '../types';

class BonusService {
  async getAll(): Promise<Bonus[]> {
    const response = await bonusClient.get<Bonus[]>('/bonuses');
    return response.data;
  }

  async getById(id: string): Promise<Bonus> {
    const response = await bonusClient.get<Bonus>(`/bonuses/${id}`);
    return response.data;
  }

  async activate(id: string): Promise<Bonus> {
    const response = await bonusClient.post<Bonus>(`/bonuses/${id}/activate`);
    return response.data;
  }

  async cancel(id: string): Promise<void> {
    await bonusClient.post(`/bonuses/${id}/cancel`);
  }
}

export const bonusService = new BonusService();
```

**Principios:**
- Un service por dominio
- Métodos claros y descriptivos
- Tipos TypeScript para request/response
- Manejo de errores en service layer

### 6. Hooks Personalizados

Encapsula lógica reutilizable:

```typescript
// hooks/useBonuses.ts
export function useBonuses() {
  return useQuery({
    queryKey: ['bonuses'],
    queryFn: () => bonusService.getAll(),
    staleTime: 60000,
  });
}

// hooks/useActivateBonus.ts
export function useActivateBonus() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (id: string) => bonusService.activate(id),
    onSuccess: () => {
      queryClient.invalidateQueries(['bonuses']);
      toast.success('Bono activado exitosamente');
    },
    onError: (error) => {
      toast.error('Error al activar bono');
      console.error(error);
    },
  });
}

// hooks/useBonusValidation.ts
export function useBonusValidation(bonus: Bonus) {
  return useMemo(() => {
    const canActivate = bonus.status === 'available' && !bonus.expired;
    const canCancel = bonus.status === 'active';
    
    return { canActivate, canCancel };
  }, [bonus]);
}
```

**Principios:**
- Un hook por responsabilidad
- Nombres descriptivos (use + acción)
- Encapsular lógica compleja
- Reutilizable entre componentes

### 7. Validaciones

Implementa validaciones robustas:

```typescript
// utils/validators.ts
import { z } from 'zod';

export const bonusSchema = z.object({
  amount: z.number().positive().max(10000),
  type: z.enum(['deposit', 'cashback', 'free_spins']),
  expiresAt: z.date().min(new Date()),
});

export function validateBonus(data: unknown) {
  return bonusSchema.parse(data);
}

// En componente
function BonusForm() {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(bonusSchema),
  });

  const onSubmit = (data: BonusFormData) => {
    createBonus(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('amount')} type="number" />
      {errors.amount && <span>{errors.amount.message}</span>}
      
      <Button type="submit">Crear Bono</Button>
    </form>
  );
}
```

### 8. Manejo de Errores

Estrategia de manejo de errores:

```typescript
// Error boundary para el feature
export function BonusErrorBoundary({ children }: { children: React.ReactNode }) {
  return (
    <ErrorBoundary
      fallback={
        <div className="p-8 text-center">
          <h2 className="text-2xl font-bold mb-4">Error en Bonos</h2>
          <p>Ocurrió un error al cargar los bonos.</p>
          <Button onClick={() => window.location.reload()}>
            Recargar
          </Button>
        </div>
      }
    >
      {children}
    </ErrorBoundary>
  );
}

// En hooks
export function useBonuses() {
  return useQuery({
    queryKey: ['bonuses'],
    queryFn: () => bonusService.getAll(),
    retry: 3,
    onError: (error) => {
      if (error instanceof NetworkError) {
        toast.error('Error de conexión. Verifica tu internet.');
      } else {
        toast.error('Error al cargar bonos.');
      }
    },
  });
}
```

### 9. Performance

Optimizaciones de rendimiento:

```typescript
// Code splitting
const BonusDetailPage = lazy(() => import('./pages/BonusDetailPage'));

// Memoization
const BonusList = memo(function BonusList({ bonuses }: BonusListProps) {
  return (
    <div>
      {bonuses.map((bonus) => (
        <BonusCard key={bonus.id} bonus={bonus} />
      ))}
    </div>
  );
});

// useCallback para funciones
function BonusPage() {
  const handleActivate = useCallback((id: string) => {
    activateBonus(id);
  }, [activateBonus]);

  return <BonusList onActivate={handleActivate} />;
}

// Optimistic updates
export function useActivateBonus() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (id: string) => bonusService.activate(id),
    onMutate: async (id) => {
      // Cancelar queries en progreso
      await queryClient.cancelQueries(['bonuses']);

      // Snapshot del estado anterior
      const previousBonuses = queryClient.getQueryData(['bonuses']);

      // Actualizar optimísticamente
      queryClient.setQueryData(['bonuses'], (old: Bonus[]) =>
        old.map((bonus) =>
          bonus.id === id ? { ...bonus, status: 'active' } : bonus
        )
      );

      return { previousBonuses };
    },
    onError: (err, id, context) => {
      // Revertir en caso de error
      queryClient.setQueryData(['bonuses'], context?.previousBonuses);
    },
  });
}
```

## Ejemplo Completo: Sistema de Bonos

Ver estructura de archivos y código en secciones anteriores.

## Anti-Patrones (NO Hacer)

### ❌ Lógica de negocio en componentes
```typescript
// MAL
function BonusCard({ bonus }: { bonus: Bonus }) {
  const handleActivate = async () => {
    const response = await fetch(`/api/bonuses/${bonus.id}/activate`, {
      method: 'POST',
    });
    // ...
  };
}
```

**Solución:** Usar service layer y hooks.

### ❌ Props drilling excesivo
```typescript
// MAL
<Parent data={data}>
  <Child data={data}>
    <GrandChild data={data}>
      <GreatGrandChild data={data} />
    </GrandChild>
  </Child>
</Parent>
```

**Solución:** Usar Context o Zustand para estado compartido.

### ❌ No separar responsabilidades
```typescript
// MAL: Todo en un archivo gigante
// BonusPage.tsx (2000 líneas)
```

**Solución:** Separar en componentes, hooks, services.

## Checklist de Completitud

- [ ] Estructura de archivos organizada
- [ ] Componentes separados por responsabilidad
- [ ] Hooks personalizados para lógica reutilizable
- [ ] Service layer para APIs
- [ ] State management apropiado
- [ ] Rutas configuradas
- [ ] Validaciones implementadas
- [ ] Manejo de errores robusto
- [ ] Performance optimizada
- [ ] Tests implementados
- [ ] Documentación de componentes
- [ ] Accesibilidad básica

## Referencias

- **Template**: `.kiro/templates/design/feature.md`
- **TanStack Query**: https://tanstack.com/query/latest
- **Zustand**: https://zustand-demo.pmnd.rs/
- **React Hook Form**: https://react-hook-form.com/
- **Zod**: https://zod.dev/
