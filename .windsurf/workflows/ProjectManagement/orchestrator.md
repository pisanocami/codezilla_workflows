---
description: Sistema de orquestación inteligente que coordina automáticamente todos los workflows para desarrollo completo.
---

### Paso 1: Intake y análisis
Recibir input del usuario y ejecutar:
- Análisis de complejidad automático
- Estimación de recursos necesarios
- Identificación de workflows requeridos
- Creación de roadmap de ejecución

### Paso 2: Orquestación inteligente
Coordinar la ejecución de workflows en el orden óptimo:
- Workflows paralelos cuando sea posible
- Dependencias respetadas
- Monitoreo de progreso en tiempo real
- Ajustes automáticos según resultados

### Paso 3: Quality gates
Implementar checkpoints automáticos:
- Validación de código
- Testing automatizado
- Performance benchmarks
- Security scanning

### Paso 4: Optimización continua
- Análisis de métricas de desarrollo
- Identificación de bottlenecks
- Sugerencias de mejora
- Learning para futuros proyectos

### Paso 5: Delivery y handoff
- Preparación de entregables
- Documentación automática
- Setup de monitoreo
- Transferencia de conocimiento

**ORQUESTACIÓN TASK MANAGER:**
1. AI-PM → Intelligence → Master Path (paralelo)
2. Arquitectura + Desarrollo (secuencial)
3. AI Features + Testing (paralelo)
4. Optimización + Deploy (secuencial)
Resultado: 8 workflows coordinados, 0 conflictos, entrega en tiempo

### Matriz de Decisión Automática

#### Análisis Inicial (Siempre ejecutar)
1. `/vibe-coder-intelligence` - Strategic Intelligence Process
2. Evaluar complejidad, timeline y recursos

#### Path Selection Logic
```
COMPLEXITY_SCORE = 
  (features_count * 2) + 
  (integrations_needed * 3) + 
  (custom_ui_requirements * 2) + 
  (backend_complexity * 4)

IF COMPLEXITY_SCORE > 15 OR timeline > 72h:
  EXECUTE Master Path
ELSE:
  EXECUTE Rapid Path
```

#### Master Path Workflow Chain
1. `/vibe-coder-master` - Comprehensive development
2. `/generar-tipos` - Type system setup
3. `/crear-componente` (x5-10) - Core components
4. `/crear-endpoint-api` (x3-8) - Backend APIs
5. `/escribir-prueba` (x3-5) - Test coverage
6. `/documentar-codigo` - Documentation
7. `/revisar-seguridad` - Security audit
8. `/optimizar-bundle` - Performance optimization
9. `/agent` - Complete technical analysis
10. `/mejorar-ux-ui` - UI/UX refinement

#### Rapid Path Workflow Chain
1. `/vibe-coder-rapid` - Fast prototyping
2. `/crear-componente` (x2-4) - Essential components
3. `/crear-endpoint-api` (x1-3) - Core APIs
4. `/websitedebug` - Quick debugging
5. `/analizar-performance` - Basic optimization

#### Quality Gates (Auto-triggered)
- IF performance_score < 70: Execute `/analizar-performance`
- IF security_issues > 0: Execute `/revisar-seguridad`
- IF bundle_size > 2MB: Execute `/optimizar-bundle`
- IF component_complexity > 200_lines: Execute `/refactor-componente`
- IF test_coverage < 60%: Execute `/escribir-prueba`

#### Error Recovery Workflows
- Console errors detected: `/browserdebug` or `/websitedebug`
- UI/UX issues found: `/mejorar-ux-ui`
- Performance problems: `/analizar-performance`
- API issues: `/analizar-endpoints`

#### Success Metrics Tracking
- Feature completion rate
- Performance scores (LCP, FID, CLS)
- Security audit results
- Test coverage percentage
- Bundle size optimization
- User experience scores
