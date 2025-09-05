---
description: Meta-workflow que orquesta todos los workflows especializados para construir una app completa desde la idea inicial.
---

### Paso 1: Análisis inicial y decisión de path
Ejecutar `/ai-project-manager` para:
- Analizar complejidad del proyecto
- Determinar timeline óptimo
- Seleccionar path de desarrollo (Rapid vs Master)

### Paso 2: Strategic Intelligence
Ejecutar `/vibe-coder-intelligence` para:
- Investigación de mercado
- Análisis competitivo
- Identificación de oportunidades
- Definición de diferenciadores

### Paso 3: Desarrollo según path seleccionado
- Si Rapid Path: Ejecutar `/vibe-coder-rapid`
- Si Master Path: Ejecutar `/vibe-coder-master`
- Si Hybrid: Combinar ambos enfoques

### Paso 4: Optimización y calidad
Ejecutar workflows especializados:
- `/optimizar-bundle` para performance
- `/revisar-seguridad` para vulnerabilidades
- `/escribir-prueba` para testing

### Paso 5: Validación UX/UI
- `/analizar-performance` para métricas
- Revisión de accesibilidad
- Testing de usabilidad

### Paso 6: Deploy y documentación
- Setup de CI/CD
- `/analizar-performance` - Optimizar velocidad
- `/revisar-seguridad` - Audit de vulnerabilidades
- `/optimizar-bundle` - Reducir tamaño
- `/refactor-componente` - Limpiar código

### Paso 6: Validación UX/UI
Usar workflows de análisis:
- `/agent` - Análisis técnico completo con Puppeteer
- `/mejorar-ux-ui` - Mejoras de interfaz
- `/websitedebug` - Debug de problemas

### Paso 7: Deploy y Monitoreo
Finalización automática:
- Deploy a producción
- Setup de métricas de success
- Documentación final del proyecto
- Handoff al cliente/equipo

### Lógica de Decisión Automática:
```
IF (complejidad_alta AND timeline > 3_días) 
  THEN ejecutar Master Path
ELSE 
  ejecutar Rapid Path

IF (errores_detectados) 
  THEN ejecutar workflows de debug

IF (performance_score < 80) 
  THEN ejecutar optimización

IF (security_issues > 0) 
  THEN ejecutar audit de seguridad
```
