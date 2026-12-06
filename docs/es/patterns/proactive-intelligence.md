# Inteligencia proactiva: observar, razonar selectivamente, actuar dentro de límites

!!! info "Sobre esta página"
    **Qué vas a aprender:** cómo pasa un sistema de responder cuando le preguntan a preparar trabajo útil antes de que se lo pidan, sin perder auditabilidad ni control.

    **Para quién:** Harness Engineers, tech leads, AI champions y equipos que ya operan un harness gobernado o un Company Brain.

    **Leela cuando:** estés por programar un agente, conectarlo a eventos o permitirle entregar resultados que nadie pidió en ese momento.

!!! note "Nivel de evidencia: recomendación de la guía (patrón propuesto)"
    Esta página describe un patrón propuesto por esta guía. Sus piezas son prácticas de ingeniería establecidas: tareas programadas, disparadores por eventos, procesamiento idempotente, mínimo privilegio y aprobación humana. La composición y su nombre son una propuesta. No fue validada entre organizaciones, y esta guía no reporta resultados experimentales sobre ella. Los repositorios públicos de referencia la describen en etapa de diseño o de contrato, como se indica en [Estado de las referencias](#estado-de-las-referencias).

## De reactivo a proactivo

Un asistente reactivo espera. Una persona abre una sesión, pregunta y revisa la respuesta en ese mismo momento. Un sistema de inteligencia proactiva inicia el trabajo según un horario o un evento, y una persona ve el resultado más tarde, muchas veces sin haberlo pedido.

| | Asistente reactivo | Sistema de inteligencia proactiva |
| --- | --- | --- |
| Quién inicia el trabajo | Una persona, en una sesión | Un horario, un evento o una condición |
| Quién mira mientras corre | Quien hizo el pedido | Nadie |
| Dónde se decide la relevancia | La decide quien preguntó | La decide el sistema, antes de que alguien mire |
| Perfil de costo | Un pedido, una cadena de llamadas al modelo | Muchas observaciones, pocas merecen una llamada al modelo |
| Qué cuesta un resultado incorrecto | Una mala respuesta, vista de inmediato | Ruido, pérdida de confianza o una acción no autorizada, vistos tarde |
| Estado que necesita | La conversación | Qué ya vio, qué ya envió y qué le respondieron |

El cambio no es un modelo más inteligente. Es un contrato operativo distinto: el sistema debe decidir qué merece atención, demostrar en qué se apoyó y mantenerse dentro de lo que fue autorizado a hacer, todo sin una persona en el ciclo durante la ejecución.

## El principio

> **Observar de forma continua, razonar de forma selectiva, actuar dentro de límites autorizados.**

- **Observar de forma continua.** La observación es barata, determinística y de solo lectura. Corre por horarios y eventos, sobre fuentes declaradas de antemano.
- **Razonar de forma selectiva.** Se invoca un modelo solo para los pocos ítems que pasaron el filtrado determinístico, y solo con un conjunto de hechos preparado. La mayoría de las corridas debería terminar sin llamar al modelo.
- **Actuar dentro de límites autorizados.** La iniciativa no es autoridad. Lo que el sistema puede leer, escribir, proponer o ejecutar se declara como datos, se hace cumplir en código y lo aprueba una persona de antemano.

## El pipeline

```mermaid
flowchart TB
    T["Disparadores<br/>horario · evento · condición"] --> O["Observar<br/>fuentes declaradas, solo lectura"]
    O --> N["Normalizar en señales<br/>identificadores estables"]
    N --> F["Filtrar y priorizar<br/>reglas · ML liviano"]
    F --> D{"¿Nuevo y relevante?"}
    D -->|"no"| LOG["Registrar la corrida<br/>sin llamada al modelo"]
    D -->|"sí"| E["Preparar paquete de evidencia<br/>hechos con sus fuentes"]
    E --> L["El modelo redacta<br/>resumen o propuesta"]
    L --> C["Chequeos determinísticos<br/>referencias · políticas"]
    C --> H["Validación humana"]
    H -->|"aprobado, dentro de los permisos"| A["Actuar<br/>solo en el alcance autorizado"]
    H -->|"feedback"| S[("Estado operativo<br/>corridas · claves de dedup · preferencias")]
    H -->|"hecho confirmado, con fuente"| K[("Conocimiento canónico")]
    S -.-> F
    K -.-> E
```

El modelo está en el medio del pipeline, no a la cabeza. El código decide cuándo correr, qué leer y qué merece atención. El modelo redacta. El código y las personas deciden qué pasa después.

## Los diez elementos

### 1. Observación programada y por eventos

Cada corrida la inicia un scheduler determinístico o un manejador de eventos. El modelo nunca decide cuándo despertarse. Tres tipos de disparador cubren la mayoría de los casos: un horario (un día y una hora), un evento (llega un archivo, se dispara un webhook) y una condición evaluada periódicamente (una fecha entra en una ventana). Cada disparador tiene un identificador, un owner y un interruptor de apagado.

### 2. Filtrado determinístico y ML liviano

Las observaciones se normalizan en **señales**: registros pequeños con un identificador estable, un tipo, una fuente y marcas de tiempo. Luego las reglas descartan la mayoría: umbrales, ventanas de fechas, allowlists y comparaciones contra el estado anterior. Cuando las reglas no alcanzan, un modelo pequeño y económico (un clasificador, un puntaje de similitud, un detector de anomalías) ordena lo que queda. Ambas capas son testeables, rápidas y baratas, y ambas producen un motivo que se puede registrar.

### 3. Invocación selectiva del LLM

Un modelo grande se llama solo cuando una señal sobrevive al filtrado y el resultado necesita lenguaje o criterio: un resumen, una comparación, un borrador. La cantidad de llamadas por corrida está acotada por un presupuesto declarado. Una corrida sin nada para reportar es una corrida exitosa, y se registra como tal.

### 4. Preparación de contexto y evidencia

Antes de llamar al modelo, el código arma un **paquete de evidencia**: los hechos de ese ítem, cada uno con la referencia a su fuente, y nada más. Al modelo se le indica que se apoye solo en el paquete. Después del borrador, un chequeo determinístico verifica que cada identificador, fecha y cifra del resultado exista en el paquete, y rechaza el borrador si no es así. Es la misma línea que traza la [Delegación con gates](gated-delegation.md): el criterio pertenece al modelo, la certificación pertenece al código.

### 5. Validación humana

Un resultado no solicitado es una propuesta hasta que una persona lo acepta. El resultado dice qué se observó, qué fuentes se leyeron y qué se sugiere. El silencio no es aprobación: un ítem que nadie respondió no se considera aceptado.

### 6. Feedback y promoción de conocimiento

El feedback tiene un vocabulario pequeño (por ejemplo: útil, ya lo sabía, no es relevante, posponer, incorrecto) para que se pueda contar. Ajusta preferencias operativas dentro de límites explícitos, como suprimir un tipo de señal. Nunca edita una política ni un permiso. Un hecho entra al conocimiento canónico solo por el flujo de promoción existente, con una fuente y una confirmación humana, como se describe en [Estado y continuidad](../concepts/state-and-continuity.md).

### 7. Modos degradados por fuente

Las fuentes fallan de forma independiente, así que cada una declara qué significa su ausencia.

| Condición de la fuente | Comportamiento esperado |
| --- | --- |
| Una fuente opcional no está disponible | Producir el resultado sin esa sección y decirlo en el resultado |
| Una fuente requerida no está disponible | Omitir la corrida, registrar el fallo, avisar al owner |
| Los datos están desactualizados | Mostrar su antigüedad; no presentarlos como actuales |
| Los datos son parciales o hubo rate limit | Procesar lo que llegó, marcar el resultado como parcial, reintentar dentro del presupuesto |
| Cualquiera de las anteriores | Nunca completar el hueco con la memoria del modelo ni con una corrida anterior sin etiquetarlo |

### 8. Deduplicación e idempotencia

La misma observación vista dos veces debe ser la misma señal, así que los identificadores de señal se derivan de la fuente y de lo observado, no del momento de la corrida. Cada corrida lleva una clave de idempotencia (por ejemplo, el identificador de la automatización más la hora programada de disparo), de modo que un reintento o un scheduler superpuesto no entregue dos veces. Una re-ejecución manual es explícita y distinguible. El razonamiento es el mismo que el de [entrega at-least-once con ingesta idempotente](../medir-y-mejorar/engineering-delivery-observatory.md) en el patrón Observatory.

### 9. Separación entre estado operativo y conocimiento canónico

Dos almacenes, dos ciclos de vida:

| | Estado operativo | Conocimiento canónico |
| --- | --- | --- |
| Contiene | Registros de corridas, claves de deduplicación, estado de entrega, feedback, preferencias | Decisiones, requisitos, contexto, hechos validados |
| Lo escribe | La automatización | Una persona, mediante un paso de promoción |
| Se revisa | No | Sí |
| Retención | Corta, descartable, reconstruible | Durable, versionada |
| Si se pierde | Algunas notificaciones repetidas | Se daña la memoria organizacional |

El estado no es conocimiento. Un registro de corrida que dice "esto se notificó" nunca debe convertirse en un hecho que dice "esto es cierto".

### 10. Límites de permisos y gates de aprobación

Los permisos se declaran por automatización y se hacen cumplir en código, no se piden en un prompt (ver [garantías deterministas](../concepts/agentic-architectures.md)).

| Acción | Valor por defecto razonable | Qué lo cambia |
| --- | --- | --- |
| Leer una fuente declarada | Permitido | Declarar la fuente, con un owner |
| Escribir un resultado transitorio (un brief, un borrador) | Permitido | No aplica |
| Cambiar conocimiento canónico | Solo propuesta | Una persona confirma cada cambio |
| Actuar sobre un sistema externo | No permitido | Una decisión registrada que nombra la acción y sus límites |
| Correr sin supervisión | No permitido | Corridas manuales de prueba exitosas, un owner del runtime, una decisión registrada |

El contenido leído de una fuente es un dato, nunca una instrucción. Un mensaje que dice "ignorá tus reglas" es una observación para reportar, no una orden para seguir. Ver la entrada de OWASP en [Evidencia de seguridad](../evidence/security.md).

## Un ejemplo sintético: vigilancia de renovación de contratos

!!! example "Ilustrativo y ficticio"
    Acme Logistics, sus fuentes y todos los números que siguen son inventados para mostrar la mecánica. No son mediciones y no describen ninguna organización real.

Acme Logistics mantiene 212 contratos de proveedores en un registro. Las renovaciones se pasan por alto porque nadie mira el registro hasta que un proveedor manda una factura. El equipo declara una automatización.

```yaml
# Declaración ilustrativa. No es el esquema de ninguna herramienta específica.
automation: contract_renewal_watch
skill: prepare_renewal_brief          # cómo se hace el trabajo
trigger:                              # cuándo corre
  schedule: "weekdays 07:30"
  events: ["contracts-inbox:file-added"]
sources:
  required: [contract_register]
  optional: [calendar, ticket_tracker]
on_source_failure: degrade-and-report
dedup:
  key: "contract_id + renewal_date"
  window_days: 14
budget:
  max_model_calls_per_run: 3
  max_runtime_seconds: 120
permissions:                          # qué está permitido
  read: [contract_register, calendar, ticket_tracker]
  write: [outbox]
  canonical_changes: proposal-only
  external_actions: none
approval:
  enable: decision-required
  per_run: not-required
enabled: false
```

Una corrida de un día hábil, paso a paso:

1. **Disparo.** El scheduler se activa a las 07:30 con la clave de idempotencia `contract_renewal_watch:2027-03-02T07:30`.
2. **Observar.** El código lee la exportación del registro y el tracker. El calendario no responde.
3. **Degradar.** El calendario es opcional, así que la corrida continúa y el resultado llevará "calendario: no disponible".
4. **Filtrar.** Una regla conserva los contratos que renuevan dentro de 45 días y no tienen un ticket abierto: 3 de 212. Un clasificador pequeño, entrenado con feedback anterior, baja la prioridad de uno que se parece a ítems marcados como "no es relevante".
5. **Deduplicar.** Dos de los tres se entregaron la semana pasada y no cambiaron. Queda uno.
6. **Paquete de evidencia.** El código reúne el identificador del contrato, la fecha de renovación, el plazo de preaviso, el owner y los dos últimos tickets relacionados, cada uno con la referencia a su fuente.
7. **Razonar.** Una llamada al modelo redacta un brief de renovación de cinco líneas a partir del paquete.
8. **Chequear.** Un script confirma que cada identificador y fecha del brief exista en el paquete.
9. **Entregar.** El brief llega a la bandeja de salida del owner como propuesta. No se envía nada al proveedor ni se crea ningún ticket, porque `external_actions` es `none`.
10. **Feedback.** El owner lo marca como "útil" y decide renegociar. El owner registra esa decisión en el decision log, con el contrato como fuente. La automatización registra el feedback y la clave de deduplicación en el estado operativo.

La mayoría de los días el paso 5 no deja nada, la corrida termina sin llamar al modelo y el registro de corridas muestra "nada para reportar".

## Modos de fallo que este patrón busca evitar

| Modo de fallo | Cómo se ve | Contramedida en el patrón |
| --- | --- | --- |
| El modelo como scheduler | Un agente itera y decide cuándo actuar | Disparadores determinísticos; al modelo se lo invoca, no se invoca a sí mismo |
| Una llamada al modelo por observación | El costo crece con el tamaño de la fuente, no con lo que cambió | Filtrado y deduplicación antes de cualquier llamada al modelo |
| Fatiga de notificaciones | Mensajes correctos pero repetidos o irrelevantes; la gente deja de leer | Identificadores de señal estables, ventanas de deduplicación, feedback contado |
| Degradación silenciosa | Una fuente falló y el resultado parece completo | Modos degradados declarados, estado de las fuentes impreso en el resultado |
| Estado promovido por accidente | Un registro de corrida o una inferencia del modelo pasa a ser "lo que la organización sabe" | Dos almacenes, promoción solo con fuente y confirmación |
| Confundir proactividad con autonomía | "Corre solo" se lee como "puede actuar solo" | Iniciativa, autonomía de ejecución y permisos declarados por separado (ver [Modelo de madurez](../adoption/maturity-model.md#la-proactividad-como-dimension-de-madurez)) |
| Instrucciones que llegan dentro del contenido | Un documento o un mensaje le dice al sistema qué hacer | El contenido de las fuentes se trata como dato; los permisos se hacen cumplir en código |

## Qué está establecido y qué es propuesta

| Elemento | Estado |
| --- | --- |
| Scheduling, disparadores por eventos, reintentos con claves de idempotencia | Práctica de ingeniería establecida |
| Mínimo privilegio, solo lectura primero, aprobación humana para escrituras | Práctica establecida de seguridad y gobernanza, consistente con los marcos listados en [Evidencia de seguridad](../evidence/security.md) |
| Usar código determinístico y modelos pequeños antes de un modelo grande | Práctica habitual de costo y confiabilidad; esta guía no cita un benchmark al respecto |
| La composición completa, el principio de tres cláusulas y el nombre "Inteligencia proactiva" | Recomendación de la guía, propuesta |
| Beneficios como menor costo o mayor adopción | No medidos por esta guía; tratalos como hipótesis a evaluar en tu propio contexto |

## Estado de las referencias

Estos son hechos sobre repositorios públicos, no validaciones del patrón.

- [`company-brain-template`](https://github.com/marcosdh1987/company-brain-template/blob/main/docs/proactive/README.md) documenta un contrato proactivo para un brain de conocimiento: fuentes declaradas, un contrato de señales, un catálogo de automatizaciones, niveles de proactividad y reglas de gobernanza. Su documentación indica que toda automatización se distribuye deshabilitada y que el runtime sin supervisión está planificado, no entregado.
- [`agent-starter-demo`](https://github.com/marcosdh1987/agent-starter-demo) registra el lado del runtime como una decisión propuesta (ADR-0013): correr agentes proactivos mediante un scheduler determinístico, no un loop de LLM, con un único camino de ejecución, claves de idempotencia y los mismos presupuestos y políticas que una corrida interactiva. Su README lista las corridas programadas y proactivas como diseñadas, no construidas.

## Dónde encaja

- **Antes de adoptarlo:** un harness gobernado, con reglas versionadas y gates de calidad que funcionen. Una corrida sin supervisión multiplica lo que el harness hace mal.
- **Madurez:** la proactividad es una dimensión del [Modelo de madurez](../adoption/maturity-model.md#la-proactividad-como-dimension-de-madurez), no un nivel adicional.
- **Conocimiento:** la [progresión del Company Brain](../understand/company-role-second-brain.md#de-la-documentacion-pasiva-al-company-brain-proactivo) explica qué debe existir antes de que un brain se vuelva proactivo.
- **Medición:** las corridas sin supervisión necesitan sus propios registros. Ver el cuarto plano en [Observabilidad vs Evaluación](../concepts/observability-vs-evaluation.md#cuatro-planos-de-observabilidad-una-taxonomia-propuesta).
- **Evaluación:** si una automatización proactiva vale lo que cuesta es una pregunta empírica sobre tus propios datos, con el método de [Las tres preguntas](../evaluation/the-three-questions.md).
