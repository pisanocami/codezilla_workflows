---
description: Genera tipos TypeScript automáticamente para APIs, esquemas de base de datos o interfaces.
---

### Paso 1: Identificar fuente de datos
Pregunta al usuario qué tipos necesita generar:
- Respuestas de API (desde OpenAPI/Swagger)
- Esquemas de base de datos (desde Drizzle/Prisma)
- Interfaces de componentes
- Tipos de estado global

### Paso 2: Analizar estructura existente
Busca archivos relevantes:
- Esquemas en `shared/schema.ts`
- Definiciones de API
- Modelos de base de datos
- Interfaces existentes

### Paso 3: Generar tipos automáticamente
Según la fuente:
- **Para APIs**: Usar herramientas como `openapi-typescript`
- **Para DB**: Extraer tipos de esquemas Drizzle
- **Para componentes**: Generar interfaces de props
- **Para estado**: Crear tipos para stores/context

### Paso 4: Crear archivos de tipos
Generar archivos organizados:
```typescript
// types/api.ts - Tipos de API
// types/database.ts - Tipos de DB
// types/components.ts - Props de componentes
// types/global.ts - Tipos globales
```

### Paso 5: Actualizar imports
Actualizar archivos existentes para usar los nuevos tipos:
- Reemplazar `any` con tipos específicos
- Añadir tipado a funciones
- Mejorar intellisense

### Paso 6: Validar tipos
- Ejecutar `tsc --noEmit` para verificar
- Comprobar que no hay errores de tipos
- Sugerir mejoras adicionales
