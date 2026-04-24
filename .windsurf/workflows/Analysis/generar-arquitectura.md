---
description: App que a partir de documentos (PRD, specs, READMEs, notas) diseña la arquitectura completa del sistema y genera diagramas Mermaid (C4, componentes, flujo de datos, secuencias, ERD, despliegue).
---

### Paso 1: Recolectar documentos de entrada
Pide al usuario la(s) fuente(s) de documentos a analizar. Acepta cualquiera de:
- Carpeta local (ej. `docs/`, `specs/`, `rfcs/`).
- Archivos individuales (`.md`, `.pdf`, `.txt`, `.docx`, Notion export, Confluence export).
- Issues/PRs de GitHub (ej. `gh issue view <id>` o URL).
- Transcripciones de reuniones o bullets sueltos.

Usa `find`/`rg` para descubrir candidatos:
```bash
find . -type f \( -iname "*.md" -o -iname "*.pdf" -o -iname "*.txt" -o -iname "*.docx" \) \
  -not -path "*/node_modules/*" -not -path "*/.git/*" | head -100
rg -l -n "requisito|requirement|user story|historia de usuario|acceptance criteria" --ignore-case
```

### Paso 2: Normalizar y extraer señales
Convierte cada documento a texto plano y extrae, por documento, los siguientes campos a un JSON intermedio `build/architecture/signals.json`:
- `goals` (objetivos de negocio)
- `actors` (humanos y sistemas externos)
- `use_cases` (casos de uso / user stories)
- `functional_requirements`
- `non_functional_requirements` (performance, seguridad, SLO/SLA, compliance)
- `data_entities` (entidades y relaciones mencionadas)
- `integrations` (APIs, proveedores, colas, webhooks)
- `constraints` (stack impuesto, presupuesto, deadlines, regulaciones)

Herramientas sugeridas por tipo de archivo:
- `.pdf` → `pdftotext file.pdf -` (o `pdfplumber` si hay Python).
- `.docx` → `pandoc file.docx -t plain`.
- `.md/.txt` → lectura directa.
- Páginas web → `curl -sL <url> | pandoc -f html -t plain`.

### Paso 3: Consolidar el modelo de arquitectura
Fusiona señales de todos los documentos resolviendo duplicados y conflictos. Produce `build/architecture/model.yaml` con:
```yaml
system:
  name: <nombre>
  description: <una línea>
  drivers: [escalabilidad, seguridad, time-to-market, ...]
actors:
  - { id, type: human|system, description }
containers:
  - { id, name, tech, responsibilities, exposes: [api|ui|event] }
components:
  - { id, container, name, responsibilities, depends_on: [] }
data:
  entities: [{ id, fields: [{name, type, pk?, fk?}] }]
  relations: [{ from, to, kind: 1-1|1-N|N-N }]
integrations:
  - { id, kind: rest|graphql|grpc|queue|webhook|s3, direction: in|out, partner }
flows:
  - { id, name, steps: [{ from, to, action, payload }] }
deployment:
  environments: [dev, staging, prod]
  topology: { <container_id>: { runtime, replicas, region } }
nfr:
  security: []
  performance: []
  compliance: []
```

### Paso 4: Decidir estilo arquitectónico
En base a los drivers y constraints, elige y justifica **un** estilo principal (y opcionalmente híbridos):
- Monolito modular
- Microservicios
- Event-driven (pub/sub)
- Serverless
- Layered / Hexagonal / Clean
- CQRS + Event Sourcing

Escribe el razonamiento en `build/architecture/DECISIONS.md` como ADRs cortos (uno por decisión).

### Paso 5: Generar diagramas Mermaid
Para cada vista crea un archivo `.mmd` bajo `.windsurf/diagrams/architecture/generated/`:

1. **Contexto C4** → `01-c4-context.mmd` (`graph TB` con sistema central + actores + sistemas externos).
2. **Contenedores C4** → `02-c4-containers.mmd` (frontend, backend, DB, colas, caches).
3. **Componentes C4** → `03-c4-components.mmd` (por cada contenedor relevante).
4. **Flujo de datos** → `04-data-flow.mmd` (`flowchart LR` con entradas, procesos, stores, salidas).
5. **Secuencia** → `05-sequence.mmd` (`sequenceDiagram` por cada caso de uso crítico).
6. **ERD** → `06-erd.mmd` (`erDiagram` con entidades y cardinalidades).
7. **Estados** → `07-state.mmd` (`stateDiagram-v2` para entidades con ciclo de vida).
8. **Despliegue** → `08-deployment.mmd` (`graph TB` con nubes/regiones/runtimes).

Plantilla base para C4 Contexto:
```mermaid
graph TB
    subgraph "Usuarios"
        U[👤 Usuario final]
        A[🛠️ Admin]
    end
    subgraph "Sistema {{system.name}}"
        S[(Core)]
    end
    subgraph "Externos"
        EXT1[API de pagos]
        EXT2[Proveedor email]
    end
    U --> S
    A --> S
    S --> EXT1
    S --> EXT2
```

### Paso 6: Validar consistencia
Antes de entregar, verifica:
- [ ] Todo `component` pertenece a un `container` existente.
- [ ] Todo `depends_on` referencia un id válido.
- [ ] Toda `entity` aparece en al menos un `flow` o `component`.
- [ ] Cada NFR tiene un mecanismo asociado (ej. "p95 < 300ms" → cache o índice).
- [ ] Cada diagrama renderiza (ejecuta `mmdc -i <file>.mmd -o /tmp/out.svg` si `@mermaid-js/mermaid-cli` está instalado).

### Paso 7: Generar entregable final
Crea `build/architecture/ARCHITECTURE.md` con esta estructura:
1. Resumen ejecutivo (≤10 líneas)
2. Drivers y restricciones
3. Estilo elegido + ADRs
4. Vista de contexto (embebe `01-c4-context.mmd`)
5. Vista de contenedores (embebe `02-c4-containers.mmd`)
6. Vista de componentes (embebe `03-c4-components.mmd`)
7. Modelo de datos (embebe `06-erd.mmd`)
8. Flujos clave (embebe `04-data-flow.mmd` + `05-sequence.mmd`)
9. Despliegue (embebe `08-deployment.mmd`)
10. NFRs y cómo se satisfacen
11. Riesgos abiertos y próximos pasos

### Paso 8: Iterar con el usuario
Muestra el `ARCHITECTURE.md` y pregunta:
- ¿Algún actor/integración faltante?
- ¿Algún NFR con prioridad distinta?
- ¿Preferencia de stack o proveedor cloud?

Regenera únicamente las vistas afectadas; no reescribas todo el modelo en cada iteración.

### Herramientas y dependencias recomendadas
- `pandoc` - conversión de formatos.
- `poppler-utils` (`pdftotext`) - extracción de PDFs.
- `ripgrep` (`rg`) - búsqueda rápida.
- `@mermaid-js/mermaid-cli` (`mmdc`) - render de diagramas a SVG/PNG.
- `yq` / `jq` - manipular el modelo intermedio.

### Workflows relacionados
- `/analizar-endpoints` - para descubrir la API real y contrastarla con la diseñada.
- `/revisar-seguridad` - para validar los NFR de seguridad propuestos.
- `/documentar-codigo` - para sincronizar el código existente con la arquitectura.
- `/build-app-complete` - para ejecutar la construcción una vez aprobada la arquitectura.
