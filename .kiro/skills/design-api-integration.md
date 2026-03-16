# Design Pattern: API Integration (Integración de API)

Este skill especializado documenta el patrón de diseño para integraciones de APIs y servicios externos.

## Alcance

**Medio** - Integración de API o servicio externo, solo backend (service layer).

## Cuándo Usar

Usa este patrón cuando:
- Integras una API o servicio externo
- Solo creas el service layer
- NO creas UI nueva
- NO creas rutas nuevas
- Va en `src/common/services/[nombre]/`

## Estructura de Archivos

```
src/common/services/[nombre]/
├── [nombre]Client.ts      # Cliente HTTP (axios/fetch)
├── [nombre]Service.ts     # Lógica de negocio
├── types.ts               # TypeScript interfaces
├── hooks.ts               # React Query hooks (opcional)
└── index.ts               # Barrel exports
```

## Elementos Clave del Patrón

### 1. API Overview

Documenta información general de la API:

```typescript
/**
 * Stripe Payment API Integration
 * 
 * Base URL: https://api.stripe.com/v1
 * Version: 2023-10-16
 * Documentation: https://stripe.com/docs/api
 * Authentication: Bearer token (API Key)
 * Rate Limits: 100 requests/second
 */
```

**Información a incluir:**
- Base URL y versión
- Link a documentación oficial
- Tipo de API (REST/GraphQL/WebSocket)
- Método de autenticación
- Rate limits y estrategia de manejo

### 2. Endpoints a Integrar

Define cada endpoint con detalle:

```typescript
/**
 * Create Payment Intent
 * POST /v1/payment_intents
 */
interface CreatePaymentIntentRequest {
  amount: number;           // Amount in cents
  currency: string;         // Three-letter ISO currency code
  customer?: string;        // Customer ID
  metadata?: Record<string, string>;
}

interface CreatePaymentIntentResponse {
  id: string;
  client_secret: string;
  amount: number;
  currency: string;
  status: 'requires_payment_method' | 'requires_confirmation' | 'succeeded';
  created: number;
}

/**
 * Possible errors:
 * - 400: Invalid parameters
 * - 401: Authentication failed
 * - 402: Payment required
 * - 429: Rate limit exceeded
 * - 500: Server error
 */
```

**Principios:**
- Documentar request y response types
- Incluir headers necesarios
- Listar errores posibles con códigos
- Agregar comentarios para campos no obvios

### 3. Cliente HTTP

Configura el cliente HTTP base:

```typescript
// stripeClient.ts
import axios, { AxiosInstance, AxiosError } from 'axios';

class StripeClient {
  private client: AxiosInstance;
  private apiKey: string;

  constructor(apiKey: string) {
    this.apiKey = apiKey;
    this.client = axios.create({
      baseURL: 'https://api.stripe.com/v1',
      timeout: 10000,
      headers: {
        'Content-Type': 'application/json',
      },
    });

    this.setupInterceptors();
  }

  private setupInterceptors() {
    // Request interceptor - agregar auth
    this.client.interceptors.request.use(
      (config) => {
        config.headers.Authorization = `Bearer ${this.apiKey}`;
        return config;
      },
      (error) => Promise.reject(error)
    );

    // Response interceptor - manejo de errores
    this.client.interceptors.response.use(
      (response) => response,
      async (error: AxiosError) => {
        if (error.response?.status === 429) {
          // Rate limit - retry con backoff
          return this.retryWithBackoff(error.config, 3);
        }
        return Promise.reject(this.transformError(error));
      }
    );
  }

  private async retryWithBackoff(config: any, retries: number) {
    for (let i = 0; i < retries; i++) {
      await new Promise(resolve => setTimeout(resolve, Math.pow(2, i) * 1000));
      try {
        return await this.client.request(config);
      } catch (error) {
        if (i === retries - 1) throw error;
      }
    }
  }

  private transformError(error: AxiosError): ApiError {
    return {
      code: error.response?.data?.code || 'UNKNOWN_ERROR',
      message: error.response?.data?.message || error.message,
      status: error.response?.status,
      details: error.response?.data,
    };
  }

  async post<T>(url: string, data: any): Promise<T> {
    const response = await this.client.post<T>(url, data);
    return response.data;
  }

  async get<T>(url: string, params?: any): Promise<T> {
    const response = await this.client.get<T>(url, { params });
    return response.data;
  }
}

export const stripeClient = new StripeClient(
  import.meta.env.VITE_STRIPE_API_KEY
);
```

**Principios:**
- Configurar timeout apropiado
- Implementar retry logic para errores transitorios
- Transformar errores a formato consistente
- Usar interceptors para auth y logging
- Manejar rate limits

### 4. Transformación de Datos

Transforma entre formato de API y formato local:

```typescript
// Request transformation
function toApiFormat(localData: LocalPayment): StripePaymentIntent {
  return {
    amount: Math.round(localData.amount * 100), // Dollars to cents
    currency: localData.currency.toLowerCase(),
    customer: localData.customerId,
    metadata: {
      orderId: localData.orderId,
      userId: localData.userId,
    },
  };
}

// Response transformation
function fromApiFormat(apiData: StripePaymentIntent): LocalPayment {
  return {
    id: apiData.id,
    amount: apiData.amount / 100, // Cents to dollars
    currency: apiData.currency.toUpperCase(),
    status: mapStatus(apiData.status),
    createdAt: new Date(apiData.created * 1000),
  };
}

function mapStatus(stripeStatus: string): PaymentStatus {
  const statusMap: Record<string, PaymentStatus> = {
    'requires_payment_method': 'pending',
    'requires_confirmation': 'pending',
    'succeeded': 'completed',
    'canceled': 'cancelled',
  };
  return statusMap[stripeStatus] || 'unknown';
}
```

**Principios:**
- Separar transformación de lógica de negocio
- Documentar conversiones no obvias (ej: dollars ↔ cents)
- Mapear enums de API a enums locales
- Validar datos transformados

### 5. Service Layer

Implementa lógica de negocio:

```typescript
// stripeService.ts
import { stripeClient } from './stripeClient';
import { toApiFormat, fromApiFormat } from './transformers';
import type { LocalPayment, CreatePaymentParams } from './types';

class StripeService {
  async createPayment(params: CreatePaymentParams): Promise<LocalPayment> {
    // Validación
    if (params.amount <= 0) {
      throw new Error('Amount must be positive');
    }

    // Transformación
    const apiRequest = toApiFormat(params);

    // Llamada a API
    const apiResponse = await stripeClient.post<StripePaymentIntent>(
      '/payment_intents',
      apiRequest
    );

    // Transformación de respuesta
    return fromApiFormat(apiResponse);
  }

  async getPayment(paymentId: string): Promise<LocalPayment> {
    const apiResponse = await stripeClient.get<StripePaymentIntent>(
      `/payment_intents/${paymentId}`
    );
    return fromApiFormat(apiResponse);
  }

  async cancelPayment(paymentId: string): Promise<LocalPayment> {
    const apiResponse = await stripeClient.post<StripePaymentIntent>(
      `/payment_intents/${paymentId}/cancel`,
      {}
    );
    return fromApiFormat(apiResponse);
  }
}

export const stripeService = new StripeService();
```

**Principios:**
- Validar inputs antes de llamar API
- Manejar errores de forma consistente
- Transformar datos en service layer
- Exponer API simple y clara
- Documentar comportamiento no obvio

### 6. Manejo de Errores

Define estrategia de manejo de errores:

```typescript
// types.ts
export class ApiError extends Error {
  constructor(
    public code: string,
    message: string,
    public status?: number,
    public details?: unknown
  ) {
    super(message);
    this.name = 'ApiError';
  }
}

export class NetworkError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'NetworkError';
  }
}

export class ValidationError extends Error {
  constructor(
    message: string,
    public field?: string
  ) {
    super(message);
    this.name = 'ValidationError';
  }
}

// Error handling
function handleApiError(error: unknown): never {
  if (axios.isAxiosError(error)) {
    if (!error.response) {
      throw new NetworkError('Network error - please check your connection');
    }

    const status = error.response.status;
    const data = error.response.data;

    if (status === 400) {
      throw new ValidationError(data.message, data.field);
    }

    if (status === 401) {
      throw new ApiError('UNAUTHORIZED', 'Authentication failed', status);
    }

    if (status === 429) {
      throw new ApiError('RATE_LIMIT', 'Too many requests', status);
    }

    throw new ApiError(
      data.code || 'API_ERROR',
      data.message || 'An error occurred',
      status,
      data
    );
  }

  throw error;
}
```

**Principios:**
- Crear clases de error específicas
- Incluir información útil para debugging
- Diferenciar entre errores de red, validación y API
- Proporcionar mensajes claros para el usuario

### 7. React Query Hooks

Crea hooks para uso en componentes:

```typescript
// hooks.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { stripeService } from './stripeService';
import type { CreatePaymentParams } from './types';

export function usePayment(paymentId: string) {
  return useQuery({
    queryKey: ['payment', paymentId],
    queryFn: () => stripeService.getPayment(paymentId),
    enabled: !!paymentId,
    staleTime: 30000, // 30 seconds
    retry: 3,
  });
}

export function useCreatePayment() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (params: CreatePaymentParams) =>
      stripeService.createPayment(params),
    onSuccess: (data) => {
      // Invalidar queries relacionadas
      queryClient.invalidateQueries({ queryKey: ['payments'] });
      
      // Agregar a caché
      queryClient.setQueryData(['payment', data.id], data);
    },
    onError: (error) => {
      console.error('Failed to create payment:', error);
    },
  });
}

export function useCancelPayment() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (paymentId: string) =>
      stripeService.cancelPayment(paymentId),
    onSuccess: (data) => {
      // Actualizar caché con optimistic update
      queryClient.setQueryData(['payment', data.id], data);
      queryClient.invalidateQueries({ queryKey: ['payments'] });
    },
  });
}
```

**Principios:**
- Configurar staleTime apropiado
- Implementar retry logic
- Invalidar caché cuando sea necesario
- Usar optimistic updates cuando sea apropiado
- Manejar loading y error states

### 8. Testing

Define estrategia de testing:

```typescript
// stripeService.test.ts
import { rest } from 'msw';
import { setupServer } from 'msw/node';
import { stripeService } from './stripeService';

const server = setupServer(
  rest.post('https://api.stripe.com/v1/payment_intents', (req, res, ctx) => {
    return res(
      ctx.json({
        id: 'pi_123',
        client_secret: 'secret_123',
        amount: 1000,
        currency: 'usd',
        status: 'requires_payment_method',
        created: Date.now() / 1000,
      })
    );
  })
);

beforeAll(() => server.listen());
afterEach(() => server.resetHandlers());
afterAll(() => server.close());

describe('StripeService', () => {
  it('creates payment successfully', async () => {
    const payment = await stripeService.createPayment({
      amount: 10,
      currency: 'USD',
      customerId: 'cus_123',
    });

    expect(payment.id).toBe('pi_123');
    expect(payment.amount).toBe(10);
    expect(payment.status).toBe('pending');
  });

  it('handles network errors', async () => {
    server.use(
      rest.post('https://api.stripe.com/v1/payment_intents', (req, res) => {
        return res.networkError('Network error');
      })
    );

    await expect(
      stripeService.createPayment({ amount: 10, currency: 'USD' })
    ).rejects.toThrow('Network error');
  });

  it('handles API errors', async () => {
    server.use(
      rest.post('https://api.stripe.com/v1/payment_intents', (req, res, ctx) => {
        return res(
          ctx.status(400),
          ctx.json({ code: 'invalid_request', message: 'Invalid amount' })
        );
      })
    );

    await expect(
      stripeService.createPayment({ amount: -10, currency: 'USD' })
    ).rejects.toThrow('Invalid amount');
  });
});
```

**Principios:**
- Usar MSW para mocking de APIs
- Probar casos de éxito y error
- Probar retry logic
- Probar transformación de datos
- Probar manejo de rate limits

### 9. Seguridad

Implementa medidas de seguridad:

```typescript
// Validación con Zod
import { z } from 'zod';

const CreatePaymentSchema = z.object({
  amount: z.number().positive().max(999999),
  currency: z.string().length(3).toUpperCase(),
  customerId: z.string().optional(),
  metadata: z.record(z.string()).optional(),
});

function validateCreatePayment(data: unknown): CreatePaymentParams {
  return CreatePaymentSchema.parse(data);
}

// Sanitización
function sanitizeMetadata(metadata: Record<string, string>) {
  return Object.entries(metadata).reduce((acc, [key, value]) => {
    // Remover caracteres peligrosos
    const sanitizedKey = key.replace(/[^\w-]/g, '');
    const sanitizedValue = value.replace(/[<>]/g, '');
    acc[sanitizedKey] = sanitizedValue;
    return acc;
  }, {} as Record<string, string>);
}

// Secrets management
const API_KEY = import.meta.env.VITE_STRIPE_API_KEY;

if (!API_KEY) {
  throw new Error('VITE_STRIPE_API_KEY is not defined');
}

// NUNCA hardcodear API keys
// ❌ const API_KEY = 'sk_test_123...';
// ✅ const API_KEY = import.meta.env.VITE_STRIPE_API_KEY;
```

**Principios:**
- Validar todos los inputs
- Sanitizar datos de usuario
- Usar variables de entorno para secrets
- Nunca hardcodear credenciales
- Usar HTTPS siempre

## Ejemplos de Uso

### Ejemplo Completo: Stripe Integration

Ver secciones anteriores para implementación completa.

### Ejemplo: WebSocket Integration

```typescript
// websocketClient.ts
class WebSocketClient {
  private ws: WebSocket | null = null;
  private reconnectAttempts = 0;
  private maxReconnectAttempts = 5;

  connect(url: string) {
    this.ws = new WebSocket(url);

    this.ws.onopen = () => {
      console.log('WebSocket connected');
      this.reconnectAttempts = 0;
    };

    this.ws.onmessage = (event) => {
      const data = JSON.parse(event.data);
      this.handleMessage(data);
    };

    this.ws.onerror = (error) => {
      console.error('WebSocket error:', error);
    };

    this.ws.onclose = () => {
      console.log('WebSocket closed');
      this.reconnect(url);
    };
  }

  private reconnect(url: string) {
    if (this.reconnectAttempts < this.maxReconnectAttempts) {
      this.reconnectAttempts++;
      const delay = Math.pow(2, this.reconnectAttempts) * 1000;
      setTimeout(() => this.connect(url), delay);
    }
  }

  send(data: any) {
    if (this.ws?.readyState === WebSocket.OPEN) {
      this.ws.send(JSON.stringify(data));
    }
  }

  disconnect() {
    this.ws?.close();
  }
}
```

## Anti-Patrones (NO Hacer)

### ❌ Llamar API directamente desde componentes
```typescript
// MAL
function PaymentButton() {
  const handleClick = async () => {
    const response = await fetch('https://api.stripe.com/v1/payment_intents', {
      method: 'POST',
      headers: { Authorization: `Bearer ${API_KEY}` },
      body: JSON.stringify({ amount: 1000 }),
    });
  };
}
```

**Solución:** Usar service layer.

### ❌ No manejar errores
```typescript
// MAL
async function createPayment(params) {
  const response = await stripeClient.post('/payment_intents', params);
  return response.data; // ¿Qué pasa si falla?
}
```

**Solución:** Implementar manejo de errores robusto.

### ❌ Hardcodear API keys
```typescript
// MAL
const API_KEY = 'sk_test_123456789';
```

**Solución:** Usar variables de entorno.

## Checklist de Completitud

- [ ] Cliente HTTP configurado con interceptors
- [ ] Todos los endpoints documentados con types
- [ ] Transformación de datos implementada
- [ ] Manejo de errores robusto
- [ ] Retry logic para errores transitorios
- [ ] Rate limiting manejado
- [ ] React Query hooks creados
- [ ] Tests con MSW implementados
- [ ] Validación de inputs con Zod
- [ ] Secrets en variables de entorno
- [ ] Documentación de API completa
- [ ] Logging implementado

## Referencias

- **Template**: `.kiro/templates/design/api-integration.md`
- **Axios**: https://axios-http.com/
- **TanStack Query**: https://tanstack.com/query/latest
- **MSW**: https://mswjs.io/
- **Zod**: https://zod.dev/
