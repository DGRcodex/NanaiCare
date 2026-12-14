# Configuración SEO (Créditos Sambalab / DGRcodex)

Aquí tienes el bloque de configuración de los metadatos (SEO) que usamos para definir la autoría y palabras clave en los proyectos desarrollados por **Sambalab** y programados por **DGRcodex**.

Puedes copiar este fragmento (estilo Next.js 14+) para pegarlo en el `layout.tsx` de cualquier otro proyecto, adaptando el nombre del proyecto principal.

```typescript
import type { Metadata } from "next";

export const metadata: Metadata = {
  metadataBase: new URL("https://www.tudominio.com"), // <-- CAMBIAR POR EL DOMINIO REAL
  title: {
    default: "Nombre del Proyecto | Descripción corta",
    template: "%s · Nombre del Proyecto",
  },
  authors: [{ name: "Daniel Garcia Rojas (dgrcodex)", url: "https://dgrcodex.xyz" }],
  creator: "Sambalab (sambalab.pro)",
  publisher: "Nombre del Cliente o Proyecto",
  keywords: [
    "developer", 
    "palabra clave 2", 
    "palabra clave 3", 
    "sambalab", 
    "sambalab.pro",
    "dgrcodex"
  ],
  formatDetection: {
    email: false,
    address: false,
    telephone: false,
  },
};
```

### Notas:
- Las propiedades `authors` y `creator` ayudan a los motores de búsqueda a indexar la firma del estudio y el desarrollador.
- Dentro del arreglo de `keywords`, siempre se agregan `"sambalab"`, `"sambalab.pro"` y `"dgrcodex"` para potenciar los resultados de búsqueda de la marca.
