# Observabilidad vs Evaluación

!!! info "Sobre esta página"
    **Qué vas a aprender:** por qué la observabilidad operacional y la evaluación controlada responden preguntas distintas.

    **Para quién:** engineering managers, tech leads, AI champions, Harness Engineers y equipos que adoptan IA.

    **Leela cuando:** necesites conectar evidencia operacional con un experimento defendible.

La observabilidad y la evaluación se complementan. La observabilidad describe la actividad de un sistema real. La evaluación compara alternativas bajo condiciones suficientemente controladas para sostener una conclusión.

| Observabilidad | Evaluación |
| --- | --- |
| Qué ocurrió | Qué alternativa funciona mejor |
| Producción o uso cotidiano | Entorno controlado |
| Gateway, telemetría de procesos y datos de delivery | Harness Lab |
| Detecta patrones y asociaciones | Prueba hipótesis y demuestra causalidad |
| Genera casos candidatos y anomalías | Confirma mejoras o regresiones |

## Del uso al aprendizaje

```mermaid
flowchart TB
    REAL["USO REAL<br/>SDLC cotidiano"] --> OBS["Observabilidad<br/>Señales de proceso y gateway"]
    OBS --> PATTERN["Fallo o patrón interesante<br/>Asociación descriptiva"]
    PATTERN --> CASE["Caso de evaluación<br/>Input y criterios sanitizados"]
    CASE --> EXP["Experimento controlado<br/>Ablaciones en sandbox"]
    EXP --> CHANGE["Mejora del harness<br/>Reglas, skills, adapters"]
    CHANGE --> REG["Suite de regresión<br/>Quality gate permanente"]
    REG --> REAL
```

## Observabilidad: ¿qué está ocurriendo?

La observabilidad captura señales de runtime para entender cómo se usa el sistema: telemetría de procesos, commits, ventanas activas de ingeniería, modelos seleccionados, consumo de tokens, latencias e hitos de delivery. Sigue el principio central:

> "Medir el proceso de ingeniería sin observar el contenido de ingeniería."

La telemetría de procesos revela patrones empíricos: un workflow costoso, un fallo de verificación recurrente, una skill subutilizada o una cohorte de tareas con cycle time elevado.

Sin embargo, la telemetría observacional no demuestra que un modelo, skill o regla haya causado un resultado específico. Concluir que "la IA causó una reducción en el cycle time" a partir de telemetría observacional incurre en una falacia post hoc. La observabilidad entrega asociaciones descriptivas, no pruebas causales.

## Cuatro planos de observabilidad: una taxonomía propuesta

"Observabilidad" abarca señales con distintos owners, distinta sensibilidad y distintos puntos de recolección. Tratarlas como un único flujo lleva a dashboards que mezclan preguntas, o a un recolector que junta más contenido del que alguien pretendía. Esta guía propone cuatro planos.

!!! note "Nivel de evidencia: recomendación de la guía"
    Los cuatro planos son una taxonomía propuesta por esta guía para ordenar responsabilidades. No son un estándar establecido de la industria. Cada plano se apoya en prácticas existentes (contabilidad de uso en un gateway, tracing de ejecución, métricas de flujo de delivery, registros de corridas de jobs), y los ejemplos son neutrales respecto de la tecnología.

```mermaid
flowchart LR
    P1["1. Infraestructura de IA<br/>gateways · modelos · costo"]
    P2["2. Runtime de agentes<br/>corridas · pasos · herramientas"]
    P3["3. Delivery de ingeniería<br/>unidades de trabajo · flujo"]
    P4["4. Automatización proactiva<br/>disparadores · resultados · feedback"]
    P1 & P2 & P3 & P4 --> J["Claves de unión compartidas<br/>proyecto · corrida · unidad de trabajo"]
    J --> Q["Patrones candidatos<br/>para evaluación"]
```

### Responsabilidades y métricas representativas

| Plano | Pregunta que responde | Métricas representativas |
| --- | --- | --- |
| **1. Infraestructura de IA** | ¿Los modelos y gateways están disponibles, son rápidos y son costeables? | Volumen de requests, latencia, tasas de error y de rate limit, uso de tokens, costo por proyecto, mezcla de modelos, tasa de aciertos de caché |
| **2. Runtime de agentes** | ¿Qué hizo una corrida de un agente, paso a paso? | Pasos y llamadas a herramientas por corrida, tasa de error de herramientas, stop reasons, escalamientos, duración de la corrida, tokens por corrida, límites de presupuesto o de seguridad alcanzados |
| **3. Delivery de ingeniería** | ¿Cómo fluye el trabajo desde el inicio hasta el cambio entregado? | Unidades de trabajo, cycle time, tasa de verificación exitosa, ventanas de actividad, uso de IA como dimensión de atribución |
| **4. Automatización proactiva** | ¿Qué corrió sin que nadie lo pidiera, y valió la pena? | Corridas por resultado (entregada, nada para reportar, degradada, fallida, omitida), disponibilidad de fuentes, señales observadas frente a entregadas, llamadas al modelo por corrida, duplicados suprimidos, distribución del feedback, tiempo hasta la respuesta humana |

El plano 3 es el [Engineering Delivery Observatory](../medir-y-mejorar/engineering-delivery-observatory.md). El plano 4 es el registro del que depende el patrón de [Inteligencia proactiva](../patterns/proactive-intelligence.md): nadie mira una corrida sin supervisión, así que su registro es el único testigo.

### Identificadores de correlación

Los planos siguen siendo útiles en conjunto solo si unas pocas claves estables los unen. Preferí identificadores de trabajo y de ejecuciones, no de personas.

| Plano | Identificadores principales | Se une a los demás planos mediante |
| --- | --- | --- |
| 1. Infraestructura de IA | Identificador de request, identificador de modelo, alias de clave del proyecto | Slug de proyecto; identificador de corrida enviado como metadato del request |
| 2. Runtime de agentes | Identificador de corrida, de thread o sesión, de traza, de corrida padre | Identificador de corrida; slug de proyecto |
| 3. Delivery de ingeniería | Slug de proyecto, identificador de unidad de trabajo, commit, número de pull request | Slug de proyecto; identificador de unidad de trabajo |
| 4. Automatización proactiva | Identificador de automatización, de disparador, de corrida, clave de idempotencia, identificador de señal | Identificador de corrida; slug de proyecto |

Dos claves hacen la mayor parte del trabajo: un **slug canónico de proyecto**, ya descripto en el patrón Observatory, y un **identificador de corrida** que un agente o una automatización adjunta a los requests que le hace al modelo. Con esas dos, el costo de una automatización programada se puede leer desde el plano 1 sin que el plano 4 registre jamás un prompt.

### Consideraciones de privacidad

La sensibilidad difiere por plano, así que una única política de captura para los cuatro resulta demasiado permisiva o demasiado ciega.

| Plano | Seguro por defecto | Excluir o restringir |
| --- | --- | --- |
| 1. Infraestructura de IA | Conteos, duraciones, tokens, costo, nombres de modelos | Prompts y completions |
| 2. Runtime de agentes | Estructura de una corrida: pasos, nombres de herramientas, estados, tiempos | Contenido de mensajes y de herramientas. Si se captura para depurar, redactarlo, truncarlo, mantenerlo local y expirarlo rápido |
| 3. Delivery de ingeniería | Eventos de proceso y agregados | Código fuente, diffs, texto de tickets, rankings por persona |
| 4. Automatización proactiva | Nombre de la automatización, hora, resultado, estado de cada fuente | Todo lo leído de las fuentes: asuntos, nombres, cifras, texto de mensajes |

El plano 2 es el que más fácilmente captura contenido, y el plano 4 lee las fuentes más sensibles (correo, calendarios, chat). Ambos merecen un nivel de captura explícito en lugar de un valor implícito. El principio del Observatory vale para los cuatro: medir el proceso sin observar el contenido.

### Recolección centralizada frente a distribuida

| Plano | Punto natural de recolección | Valor por defecto razonable |
| --- | --- | --- |
| 1. Infraestructura de IA | Un gateway ya es un punto de paso obligado | Centralizada |
| 2. Runtime de agentes | Cada runtime emite sus propias trazas | Local primero; exportar a un recolector compartido como opt-in explícito |
| 3. Delivery de ingeniería | Muchos repositorios, una sola pregunta | Clientes que solo emiten en cada repositorio, un recolector central |
| 4. Automatización proactiva | Cada runtime de automatización | Un registro de corridas local y sin contenido; exportar solo agregados |

Centralizar da comparación entre proyectos y una única política de retención y acceso, al precio de concentrar datos y sumar una dependencia. Distribuir mantiene los datos cerca de su owner y funciona offline, al precio de vistas fragmentadas y esquemas que divergen. Una regla practicable: **centralizar los agregados sin contenido, mantener locales las trazas con contenido**, y hacer que toda exportación sea una configuración visible y reversible.

Como hecho de referencia, el repositorio público [`agent-starter-demo`](https://github.com/marcosdh1987/agent-starter-demo) ilustra el valor por defecto local para los planos 2 y 3: su inspector de corridas (una prueba de concepto) registra las ejecuciones localmente con un nivel de captura configurable, su emisor de telemetría de delivery está deshabilitado por defecto y no incluye backend, y su README lista la exportación por OpenTelemetry como diseñada, no construida.

## Evaluación: ¿funciona mejor?

La evaluación ejecuta casos de prueba reproducibles bajo condiciones controladas, variando un parámetro mientras mantiene constantes el prompt, el entorno y los inputs. El [Harness Lab](../reference-implementation/ai-agentic-harness-lab/index.md) ejecuta:

- **Estudios de ablación:** evaluar el rendimiento con y sin una regla o skill específica.
- **Benchmarks controlados:** ejecutar pruebas de múltiples corridas dentro de contenedores Docker aislados.
- **Scoring multidimensional:** combinar checks determinísticos, rúbricas de comportamiento y eficiencia de tokens.
- **Suites de regresión:** congelar fallos sanitizados de producción como validaciones permanentes para evitar regresiones.

El objeto de evaluación es el sistema alrededor del modelo: contexto, reglas, skills, herramientas, routing, entorno de ejecución, verificación y workflow. El modelo es una variable dentro de ese sistema.

## Un traspaso útil

1. **Observar la actividad real:** identificar un patrón, cuello de botella o anomalía de verificación en el [Patrón Engineering Delivery Observatory](../medir-y-mejorar/engineering-delivery-observatory.md) sin saltar a conclusiones causales.
2. **Sanitizar en un caso de prueba:** remover datos propietarios, aislar el contexto mínimo reproducible y definir criterios claros de éxito.
3. **Ejecutar una comparación controlada:** medir el harness baseline frente al candidato propuesto en el [Harness Lab](../reference-implementation/ai-agentic-harness-lab/index.md).
4. **Desplegar mejoras verificadas:** publicar las reglas, skills o adaptadores mejorados para el equipo una vez que la evidencia causal respalde el cambio.
5. **Proteger con suites de regresión:** incorporar el caso de prueba a la suite permanente de evaluación y monitorear la telemetría operacional futura.

!!! note "Para seguir"
    Consultá el [Patrón Engineering Delivery Observatory](../medir-y-mejorar/engineering-delivery-observatory.md) para el plano operacional y [Harness Lab](../reference-implementation/ai-agentic-harness-lab/index.md) para el plano de evaluación.
