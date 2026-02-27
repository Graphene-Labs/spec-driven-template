# Design: [Nombre de la Landing]

> **Plantilla Base**: Landing (Página Landing)

## Tipo
Página Landing

## Ubicación
- **Ruta del archivo**: `src/pages/[nombre].tsx`
- **URL pública**: `/[ruta]`
- **Protección**: [pública/privada]

## Estructura de la Página

### 1. Hero Section
- **Componentes**: 
  - [Componente1]
  - [Componente2]
- **CTA Principal**: [botón/acción]
- **Contenido**: [título, subtítulo, descripción]

### 2. Sección de Contenido Principal
- **Layout**: [grid/flex/stack]
- **Componentes**:
  - [Componente1]
  - [Componente2]
- **Interacciones**: [hover, click, scroll]

### 3. Sección Secundaria (si aplica)
- **Propósito**: [descripción]
- **Componentes**: [lista]

### 4. Footer/CTA Final
- **Acciones**: [botones, links]
- **Contenido**: [información adicional]

## Assets

### Imágenes
- **Ubicación**: `public/images/[carpeta]/`
- **Formato**: [jpg/png/webp/svg]
- **Optimización**: [dimensiones, compresión]
- **Lista**:
  - `[nombre-imagen].ext` - [descripción]

### Iconos
- **Fuente**: [Material UI / custom / Lucide]
- **Lista**: [iconos necesarios]

### Fonts
- **Fuente**: TT Norms Pro (ya configurada)
- **Pesos**: Regular, Bold, ExtraBold

## Responsive Design

### Mobile (< 768px)
- Layout: [stack/single column]
- Ajustes: [cambios específicos]
- Navegación: [hamburger menu/etc]

### Tablet (768px - 1024px)
- Layout: [descripción]
- Ajustes: [cambios específicos]

### Desktop (> 1024px)
- Layout: [descripción]
- Max width: [contenedor]

## SEO/Meta Tags

```html
<title>[Título de la página]</title>
<meta name="description" content="[Descripción]" />
<meta property="og:title" content="[Título OG]" />
<meta property="og:description" content="[Descripción OG]" />
<meta property="og:image" content="[URL de imagen]" />
```

## Performance

### Optimizaciones
- [ ] Lazy loading de imágenes
- [ ] Code splitting de componentes pesados
- [ ] Preload de assets críticos
- [ ] Minificación de assets

### Métricas Objetivo
- **LCP**: < 2.5s
- **FID**: < 100ms
- **CLS**: < 0.1

## Analytics

### GTM Events
- **Page View**: [configuración]
- **CTA Clicks**: [eventos]
- **Scroll Depth**: [si aplica]
- **Form Submissions**: [si aplica]

### Tracking
- [ ] Tiempo en página
- [ ] Interacciones con CTAs
- [ ] Conversiones
- [ ] Bounce rate

## Animaciones
- **Librería**: [Framer Motion / CSS / ninguna]
- **Efectos**:
  - Entrada: [fade in, slide, etc]
  - Scroll: [parallax, reveal, etc]
  - Hover: [efectos en elementos]

## Formularios (si aplica)
- **Validación**: React Hook Form + Zod
- **Campos**: [lista de campos]
- **Envío**: [endpoint, método]
- **Feedback**: [success/error messages]

## Dependencias Externas
- [ ] [Librería 1]: [propósito]
- [ ] [Librería 2]: [propósito]

## Notas Adicionales
[Consideraciones especiales, A/B testing, variantes, limitaciones]
