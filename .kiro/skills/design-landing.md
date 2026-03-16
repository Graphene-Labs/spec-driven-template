# Design Pattern: Landing (Página Landing)

Este skill especializado documenta el patrón de diseño para páginas landing de marketing y contenido.

## Alcance

**Medio** - Página de marketing/contenido con mucho diseño visual y poca lógica.

## Cuándo Usar

Usa este patrón cuando:
- Creas una página de marketing/contenido
- Mucho diseño visual, poca lógica
- NO tiene formularios complejos
- NO maneja estado complejo
- Puede llamar APIs simples (ej: newsletter)
- Va en `src/pages/[nombre].tsx`

## Estructura de Archivos

```
src/pages/[nombre].tsx     # Página principal
public/images/[carpeta]/   # Assets de la página
```

## Elementos Clave del Patrón

### 1. Estructura de la Página

Organiza la página en secciones claras:

```typescript
export function LandingPage() {
  return (
    <main className="min-h-screen">
      <HeroSection />
      <FeaturesSection />
      <TestimonialsSection />
      <CTASection />
      <Footer />
    </main>
  );
}
```

**Secciones típicas:**
- Hero: Título principal, subtítulo, CTA primario
- Features: Características del producto/servicio
- Social Proof: Testimonios, logos de clientes
- Pricing: Planes y precios (si aplica)
- FAQ: Preguntas frecuentes
- CTA Final: Llamado a la acción final
- Footer: Links, contacto, legal

### 2. Hero Section

Primera impresión de la página:

```typescript
function HeroSection() {
  return (
    <section className="relative h-screen flex items-center justify-center bg-gradient-to-br from-blue-600 to-purple-700">
      <div className="container mx-auto px-4 text-center text-white">
        <h1 className="text-5xl md:text-7xl font-bold mb-6">
          Transforma tu Negocio
        </h1>
        <p className="text-xl md:text-2xl mb-8 max-w-2xl mx-auto">
          La plataforma todo-en-uno para gestionar tu empresa de forma eficiente
        </p>
        <div className="flex gap-4 justify-center">
          <Button size="lg" variant="primary">
            Comenzar Gratis
          </Button>
          <Button size="lg" variant="ghost">
            Ver Demo
          </Button>
        </div>
      </div>
      
      {/* Background decoration */}
      <div className="absolute inset-0 overflow-hidden pointer-events-none">
        <div className="absolute -top-1/2 -right-1/2 w-full h-full bg-white/10 rounded-full blur-3xl" />
      </div>
    </section>
  );
}
```

**Principios:**
- Mensaje claro y conciso
- CTA visible y prominente
- Diseño atractivo visualmente
- Responsive desde el inicio

### 3. Assets Management

Organiza y optimiza assets:

```typescript
// Imágenes optimizadas
<img
  src="/images/landing/hero-image.webp"
  alt="Dashboard preview"
  width={1200}
  height={800}
  loading="lazy"
  className="rounded-lg shadow-2xl"
/>

// Iconos
import { Zap, Shield, TrendingUp } from 'lucide-react';

function FeaturesSection() {
  const features = [
    {
      icon: Zap,
      title: 'Rápido',
      description: 'Velocidad increíble',
    },
    {
      icon: Shield,
      title: 'Seguro',
      description: 'Protección total',
    },
    {
      icon: TrendingUp,
      title: 'Escalable',
      description: 'Crece contigo',
    },
  ];

  return (
    <section className="py-20">
      <div className="container mx-auto px-4">
        <div className="grid md:grid-cols-3 gap-8">
          {features.map((feature) => (
            <div key={feature.title} className="text-center">
              <feature.icon className="w-12 h-12 mx-auto mb-4 text-blue-600" />
              <h3 className="text-xl font-bold mb-2">{feature.title}</h3>
              <p className="text-gray-600">{feature.description}</p>
            </div>
          ))}
        </div>
      </div>
    </section>
  );
}
```

**Optimizaciones:**
- Usar WebP para imágenes
- Lazy loading para imágenes below the fold
- Dimensiones explícitas para evitar layout shift
- Iconos SVG o icon library (Lucide)

### 4. Responsive Design

Diseño adaptable a todos los dispositivos:

```typescript
// Mobile-first approach
<div className="
  flex flex-col gap-4           // Mobile: stack vertical
  md:flex-row md:gap-8          // Tablet: horizontal
  lg:gap-12                     // Desktop: más espacio
">
  <div className="
    w-full                      // Mobile: full width
    md:w-1/2                    // Tablet: 50%
    lg:w-1/3                    // Desktop: 33%
  ">
    {/* Content */}
  </div>
</div>

// Breakpoints
// sm: 640px
// md: 768px
// lg: 1024px
// xl: 1280px
// 2xl: 1536px
```

**Principios:**
- Mobile-first approach
- Probar en múltiples dispositivos
- Ajustar tipografía por breakpoint
- Ocultar/mostrar elementos según tamaño

### 5. SEO y Meta Tags

Optimización para motores de búsqueda:

```typescript
// En el componente de página
import { Helmet } from 'react-helmet-async';

export function LandingPage() {
  return (
    <>
      <Helmet>
        <title>Transforma tu Negocio | MiEmpresa</title>
        <meta
          name="description"
          content="La plataforma todo-en-uno para gestionar tu empresa de forma eficiente. Comienza gratis hoy."
        />
        
        {/* Open Graph */}
        <meta property="og:title" content="Transforma tu Negocio | MiEmpresa" />
        <meta property="og:description" content="La plataforma todo-en-uno..." />
        <meta property="og:image" content="https://miempresa.com/og-image.jpg" />
        <meta property="og:url" content="https://miempresa.com" />
        <meta property="og:type" content="website" />
        
        {/* Twitter */}
        <meta name="twitter:card" content="summary_large_image" />
        <meta name="twitter:title" content="Transforma tu Negocio" />
        <meta name="twitter:description" content="La plataforma todo-en-uno..." />
        <meta name="twitter:image" content="https://miempresa.com/twitter-image.jpg" />
        
        {/* Canonical */}
        <link rel="canonical" href="https://miempresa.com" />
      </Helmet>
      
      <main>{/* Content */}</main>
    </>
  );
}
```

**Principios:**
- Título único y descriptivo (50-60 caracteres)
- Meta description atractiva (150-160 caracteres)
- Open Graph tags para redes sociales
- Canonical URL para evitar contenido duplicado

### 6. Performance

Optimizaciones de rendimiento:

```typescript
// Code splitting
const HeavyComponent = lazy(() => import('./HeavyComponent'));

function LandingPage() {
  return (
    <main>
      <HeroSection />
      
      <Suspense fallback={<Spinner />}>
        <HeavyComponent />
      </Suspense>
    </main>
  );
}

// Preload critical assets
<link rel="preload" href="/fonts/tt-norms-pro.woff2" as="font" type="font/woff2" crossOrigin="anonymous" />

// Lazy load images
<img
  src="/images/feature.webp"
  loading="lazy"
  decoding="async"
/>
```

**Métricas objetivo:**
- LCP (Largest Contentful Paint): < 2.5s
- FID (First Input Delay): < 100ms
- CLS (Cumulative Layout Shift): < 0.1

### 7. Analytics y Tracking

Implementar tracking de eventos:

```typescript
// GTM events
import { trackEvent } from '@/lib/analytics';

function CTAButton() {
  const handleClick = () => {
    trackEvent({
      event: 'cta_click',
      category: 'engagement',
      label: 'hero_cta',
      value: 'start_free_trial',
    });
    
    // Navigate to signup
    navigate('/signup');
  };

  return (
    <Button onClick={handleClick}>
      Comenzar Gratis
    </Button>
  );
}

// Scroll depth tracking
useEffect(() => {
  const handleScroll = () => {
    const scrollPercent = (window.scrollY / document.body.scrollHeight) * 100;
    
    if (scrollPercent > 25 && !tracked25) {
      trackEvent({ event: 'scroll_depth', value: 25 });
      setTracked25(true);
    }
  };

  window.addEventListener('scroll', handleScroll);
  return () => window.removeEventListener('scroll', handleScroll);
}, []);
```

**Eventos a trackear:**
- Page view
- CTA clicks
- Scroll depth (25%, 50%, 75%, 100%)
- Form submissions
- Video plays
- Link clicks

### 8. Animaciones

Agregar animaciones sutiles:

```typescript
import { motion } from 'framer-motion';

function FadeInSection({ children }: { children: React.ReactNode }) {
  return (
    <motion.div
      initial={{ opacity: 0, y: 20 }}
      whileInView={{ opacity: 1, y: 0 }}
      viewport={{ once: true }}
      transition={{ duration: 0.6 }}
    >
      {children}
    </motion.div>
  );
}

// Uso
<FadeInSection>
  <h2>Nuestras Características</h2>
</FadeInSection>

// Hover effects
<motion.div
  whileHover={{ scale: 1.05 }}
  whileTap={{ scale: 0.95 }}
  className="card"
>
  {/* Content */}
</motion.div>
```

**Principios:**
- Animaciones sutiles, no distractoras
- Usar `whileInView` para animaciones on scroll
- `viewport={{ once: true }}` para mejor performance
- Respetar `prefers-reduced-motion`

### 9. Formularios (si aplica)

Formularios simples como newsletter:

```typescript
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const newsletterSchema = z.object({
  email: z.string().email('Email inválido'),
});

type NewsletterForm = z.infer<typeof newsletterSchema>;

function NewsletterSection() {
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<NewsletterForm>({
    resolver: zodResolver(newsletterSchema),
  });

  const onSubmit = async (data: NewsletterForm) => {
    try {
      await fetch('/api/newsletter', {
        method: 'POST',
        body: JSON.stringify(data),
      });
      toast.success('¡Suscrito exitosamente!');
    } catch (error) {
      toast.error('Error al suscribirse');
    }
  };

  return (
    <section className="py-20 bg-gray-100">
      <div className="container mx-auto px-4 max-w-md">
        <h2 className="text-3xl font-bold text-center mb-4">
          Mantente Informado
        </h2>
        <p className="text-center text-gray-600 mb-8">
          Recibe las últimas novedades en tu inbox
        </p>
        
        <form onSubmit={handleSubmit(onSubmit)} className="flex gap-2">
          <input
            {...register('email')}
            type="email"
            placeholder="tu@email.com"
            className="flex-1 px-4 py-2 rounded-md border"
          />
          <Button type="submit" disabled={isSubmitting}>
            {isSubmitting ? 'Enviando...' : 'Suscribirse'}
          </Button>
        </form>
        
        {errors.email && (
          <p className="text-red-600 text-sm mt-2">{errors.email.message}</p>
        )}
      </div>
    </section>
  );
}
```

## Ejemplos de Uso

### Landing de Producto SaaS

```typescript
export function SaaSLanding() {
  return (
    <main>
      {/* Hero con video background */}
      <section className="relative h-screen">
        <video autoPlay muted loop className="absolute inset-0 w-full h-full object-cover">
          <source src="/videos/hero-bg.mp4" type="video/mp4" />
        </video>
        <div className="relative z-10 h-full flex items-center justify-center text-white">
          <div className="text-center">
            <h1 className="text-6xl font-bold mb-4">Gestión Simplificada</h1>
            <p className="text-xl mb-8">Todo lo que necesitas en un solo lugar</p>
            <Button size="lg">Prueba Gratis por 14 Días</Button>
          </div>
        </div>
      </section>

      {/* Features con iconos */}
      <section className="py-20">
        {/* ... */}
      </section>

      {/* Social proof */}
      <section className="py-20 bg-gray-50">
        <div className="container mx-auto px-4">
          <h2 className="text-3xl font-bold text-center mb-12">
            Empresas que Confían en Nosotros
          </h2>
          <div className="grid grid-cols-2 md:grid-cols-4 gap-8">
            {logos.map((logo) => (
              <img key={logo} src={logo} alt="Company logo" className="grayscale opacity-50 hover:opacity-100 transition" />
            ))}
          </div>
        </div>
      </section>

      {/* Pricing */}
      <section className="py-20">
        {/* ... */}
      </section>

      {/* CTA Final */}
      <section className="py-20 bg-blue-600 text-white text-center">
        <h2 className="text-4xl font-bold mb-4">¿Listo para Comenzar?</h2>
        <p className="text-xl mb-8">Únete a miles de empresas que ya usan nuestra plataforma</p>
        <Button size="lg" variant="white">Comenzar Ahora</Button>
      </section>
    </main>
  );
}
```

## Anti-Patrones (NO Hacer)

### ❌ Demasiadas animaciones
```typescript
// MAL: Todo se mueve
<motion.div animate={{ rotate: 360 }} transition={{ repeat: Infinity }}>
  <motion.h1 animate={{ scale: [1, 1.2, 1] }}>
    <motion.span animate={{ color: ['red', 'blue', 'green'] }}>
      Título
    </motion.span>
  </motion.h1>
</motion.div>
```

**Solución:** Animaciones sutiles y con propósito.

### ❌ Imágenes sin optimizar
```typescript
// MAL: Imagen de 5MB
<img src="/images/hero-4k.jpg" />
```

**Solución:** Usar WebP, lazy loading, dimensiones apropiadas.

### ❌ Sin responsive design
```typescript
// MAL: Solo funciona en desktop
<div style={{ width: '1200px' }}>
```

**Solución:** Mobile-first con Tailwind breakpoints.

## Checklist de Completitud

- [ ] Estructura de secciones clara
- [ ] Hero section impactante
- [ ] Responsive en todos los breakpoints
- [ ] Imágenes optimizadas (WebP, lazy loading)
- [ ] SEO y meta tags configurados
- [ ] Performance optimizada (LCP < 2.5s)
- [ ] Analytics implementado
- [ ] Animaciones sutiles y apropiadas
- [ ] CTAs claros y visibles
- [ ] Formularios validados (si aplica)
- [ ] Cross-browser testing
- [ ] Accesibilidad básica

## Referencias

- **Template**: `.kiro/templates/design/landing.md`
- **Framer Motion**: https://www.framer.com/motion/
- **Web Vitals**: https://web.dev/vitals/
- **React Helmet**: https://github.com/nfl/react-helmet
