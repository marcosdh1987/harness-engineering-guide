# Modelo de madurez del Agentic SDLC

El **Modelo de madurez del Agentic SDLC** es una propuesta metodológica para comprender y guiar la evolución de una organización de ingeniería desde el uso individual y desarticulado de la IA hacia un ciclo de vida de desarrollo asistido por agentes gobernado, evaluado y en mejora continua.

> [!NOTE]
> **Propuesta metodológica**: Este modelo de madurez es un marco propuesto desarrollado dentro de la metodología de Harness Engineering. Funciona como herramienta de diagnóstico y hoja de ruta, no como un estándar normativo impuesto por la industria.

---

```mermaid
flowchart TB
    L5["<b>Nivel 5 — Agentic SDLC en mejora continua</b><br/>Incidentes alimentan suites de eval; propuestas automáticas; regresiones blindadas"]
    L4["<b>Nivel 4 — Harness evaluado</b><br/>Suites internas de eval; benchmarks A/B en sandboxes; ablaciones de skills; comparativas de modelos"]
    L3["<b>Nivel 3 — Harness observable</b><br/>Trazas de tokens/costo; telemetría de pasos; atribución estructurada (skills usadas vs disponibles)"]
    L2["<b>Nivel 2 — Harness gobernado</b><br/>Reglas versionadas en .github/; skills gobernadas; adaptadores multi-herramienta; gates de CI"]
    L1["<b>Nivel 1 — Instrucciones compartidas</b><br/>Librerías de prompts compartidas; CLAUDE.md / AGENTS.md básicos; copiar y pegar manual"]
    L0["<b>Nivel 0 — IA Ad-hoc</b><br/>Uso individual sin reglas comunes; evaluación por percepción subjetiva; aprendizaje efímero"]

    L0 --> L1 --> L2 --> L3 --> L4 --> L5
```

---

## Las 6 etapas de madurez organizacional

### Nivel 0, IA Ad-hoc
*Experimentación individual sin estándares comunes.*

- **Características**: Cada desarrollador elige sus herramientas de IA (ChatGPT, GitHub Copilot, Claude, Cursor) sin coordinación. Los prompts se introducen de forma manual e improvisada en chats.
- **Evaluación**: Puramente subjetiva y anecdótica ("Claude parece responder más rápido hoy", "Copilot tuvo una alucinación extraña").
- **Modo de fallo**: Aprendizaje efímero. Cuando un agente genera código incorrecto o comete violaciones arquitectónicas, el desarrollador lo corrige a mano; no queda ningún aprendizaje en la organización.
- **Artefactos clave**: Ninguno.

---

### Nivel 1, Instrucciones compartidas
*Aparición de prompts compartidos y archivos de instrucciones básicos.*

- **Características**: Los equipos empiezan a documentar prompts comunes en Notion o a compartir archivos de instrucciones base (`CLAUDE.md`, `AGENTS.md`, `.github/copilot-instructions.md`) en la raíz de los repositorios.
- **Evaluación**: Discusiones informales entre pares durante standups o revisiones de código.
- **Modo de fallo**: Drift de instrucciones. Los archivos divergen entre distintas herramientas y proyectos; las modificaciones de prompts no se auditan ni se validan.
- **Artefactos clave**: Archivos Markdown estáticos con instrucciones, hojas de trucos (cheatsheets) de prompts.

---

### Nivel 2, Harness gobernado
*Reglas centralizadas, skills estructuradas y control automatizado de drift.*

- **Características**: Las reglas de arquitectura, los límites de capas y las skills modulares se centralizan en `.github/` como fuente única de verdad. Adaptadores automatizados proyectan las reglas a todas las herramientas compatibles. Gates de CI automatizados (`make check`, `make check-sync`) garantizan la integridad de los lockfiles y bloquean cambios no comprometidos.
- **Evaluación**: Verificación mediante suites de tests unitarios e integrados estándar en los PRs generados por agentes.
- **Modo de fallo**: Ausencia de visibilidad sobre el comportamiento. El equipo sabe si el código compila y pasa CI, pero desconoce qué skills fueron consultadas o por qué el agente tuvo dificultades.
- **Artefactos clave**: Capa centralizada de reglas, `.github/skills/`, adaptadores automatizados de herramientas, scripts de control de drift, pre-commit hooks.
- **Ejemplo de referencia**: [`marcosdh1987/ml-python-base`](https://github.com/marcosdh1987/ml-python-base).

---

### Nivel 3, Harness observable
*Telemetría, trazas de ejecución y atribución estructurada.*

- **Características**: Toda ejecución del agente queda instrumentada. Se registran logs paso a paso, consumo de tokens, costo económico, latencia, herramientas ejecutadas y tasas de error en plataformas de observabilidad (ej. OpenTelemetry, Langfuse).
- **Atribución**: El sistema mide la **atribución usada vs disponible**, identificando qué reglas, documentación y skills consultó y ejecutó el agente durante su interacción multi-paso.
- **Modo de fallo**: El equipo posee alta observabilidad ("qué ocurrió"), pero carece de validación objetiva sobre si los cambios mejoraron el rendimiento del agente ("si el resultado fue bueno").
- **Artefactos clave**: Parsers de logs de pasos, integraciones de tracing, matrices de atribución, dashboards de consumo y costos.

---

### Nivel 4, Harness evaluado
*Suites internas de evaluación, benchmarks en sandboxes y pruebas A/B controladas.*

- **Características**: La organización dispone de un repositorio de **casos de evaluación reproducibles** representativos de su código y arquitectura. Las pruebas de agentes se corren en **sandboxes aislados en contenedores Docker** con límites estrictos de recursos.
- **Experimentación**: Se ejecutan evaluaciones A/B controladas y **ablaciones de skills** (ej. *Baseline* vs *Baseline + Skill X*), manteniendo constantes el modelo, el prompt y el entorno para aislar el impacto del harness.
- **Evaluadores**: Caja de herramientas con evaluadores objetivos de código, auditores de comportamiento mediante LLMs y evaluación humana calibrada.
- **Modo de fallo**: La creación de casos de evaluación es manual y no está conectada directamente con los incidentes cotidianos de producción.
- **Artefactos clave**: Suites de evaluación interna, imágenes base para runners en contenedores, rúbricas de scoring multidimensional, harness de ablaciones.
- **Ejemplo de referencia**: [Harness Lab](https://github.com/marcosdh1987/ai-agentic-harness-lab).

---

### Nivel 5, Agentic SDLC en mejora continua
*Ciclo de retroalimentación cerrado: los fallos se acumulan como capacidades organizacionales.*

- **Características**: El ciclo está totalmente integrado. Cuando un agente falla en producción o en una revisión de PR:
  1. El fallo se sanitiza en un caso de evaluación reproducible.
  2. Se mide el rendimiento del baseline.
  3. Se genera una propuesta de mejora del harness.
  4. La skill o regla modificada se evalúa bajo condiciones controladas y múltiples ejecuciones.
  5. El cambio se publica mediante un release versionado y el caso pasa a formar parte permanente de la **suite de regresión**.
- **Resultado**: La capacidad de desarrollo con IA de la organización **se acumula de forma compuesta**, constituyendo un activo técnico estratégico y defendible.
- **Artefactos clave**: Generadores automáticos de propuestas, flujos de issues sanitizados, releases inmutables con SemVer, suites de regresión permanentes.

---

## Matriz de evaluación de madurez

| Dimensión | Nivel 0 | Nivel 1 | Nivel 2 | Nivel 3 | Nivel 4 | Nivel 5 |
|---|---|---|---|---|---|---|
| **Capa de instrucciones** | Ad-hoc en chat | Markdown compartido | Centralizado en `.github/` | Centralizado en `.github/` | Catálogo versionado | Staged y ablacionable |
| **Adaptación a herramientas** | Ninguna | Copias manuales | Sincronización automática | Sincronización automática | Overlays controlados | Inyección dinámica |
| **Quality Gates en CI** | Ninguno | Opcional | Obligatorio | Obligatorio | Obligatorio | Obligatorio |
| **Telemetría y costos** | Sin registrar | Sin registrar | Sin registrar | Trazas completas | Trazas completas | Costo por condición eval |
| **Atribución** | Ninguna | Ninguna | Ninguna | Usada vs Disponible | Usada vs Disponible | Diferencial por ablación |
| **Entorno de ejecución** | Host local | Host local | Host local | Host local | Sandboxes Docker | Sandboxes Docker |
| **Método de evaluación** | Percepción/Vibes | Anecdótico | Pruebas unitarias | Revisión de trazas | Evals A/B en sandbox | Regresiones multi-run |
| **Gestión de incidentes** | Corrección local | Consejo en Slack | Edición manual de doc | Edición manual de doc | Nuevo caso de eval | Ciclo cerrado integral |

---

## La proactividad como dimensión de madurez

Los seis niveles describen qué tan bien una organización gobierna, observa y evalúa su harness. No dicen quién inicia el trabajo. Una organización en cualquier nivel puede correr agentes solo a demanda, o dejar que algunos se inicien por horario. Por eso la proactividad es una **dimensión transversal a los niveles**, no un séptimo nivel ni una segunda escalera.

> [!NOTE]
> **Propuesta metodológica**: los tres ejes que siguen son una propuesta de esta guía, en el mismo espíritu que el resto del modelo. Describen sistemas de [Inteligencia proactiva](../patterns/proactive-intelligence.md) y no son un estándar de la industria.

"Proactivo" esconde tres preguntas independientes. Respondé cada una por separado, por automatización.

| Eje | Pregunta | Desde | Hasta |
|---|---|---|---|
| **Iniciativa** | ¿Quién inicia el trabajo? | Una persona lo pide, en una sesión | Lo inicia un horario, un evento o una condición |
| **Autonomía de ejecución** | ¿Hasta dónde llega una corrida sin una persona en el ciclo? | Cada paso se supervisa | La corrida termina sin supervisión, hasta su resultado declarado |
| **Permisos de acción** | ¿Qué puede cambiar la corrida? | Solo lectura | Escribir resultados transitorios, luego proponer cambios, luego ejecutar acciones preautorizadas dentro de límites establecidos |

**Un sistema proactivo no está necesariamente autorizado a actuar de forma autónoma.** Los ejes se mueven de forma independiente:

| Ejemplo | Iniciativa | Autonomía de ejecución | Permisos de acción |
|---|---|---|---|
| Sesión interactiva de programación con acceso a shell | A demanda | Supervisada | Amplios (edita archivos, corre comandos) |
| Digest programado entregado como borrador | Programada | Sin supervisión | Lee fuentes, escribe un resultado transitorio |
| Pipeline de ticket a PR ([Delegación con gates](../patterns/gated-delegation.md)) | A demanda (una persona escribe el ticket) | Sin supervisión hasta la revisión | Escribe una rama; el merge sigue siendo humano |
| Propuesta disparada por un evento para actualizar un registro | Por evento | Sin supervisión hasta la propuesta | Solo propuesta; la aplica una persona |

Mucha iniciativa con permisos acotados es una combinación frecuente y segura. Subir la iniciativa nunca sube los permisos por implicación: cada aumento en cualquier eje es una decisión separada y registrada.

### Qué le exige cada eje a los niveles

Los niveles existentes funcionan como prerrequisitos. Esta tabla es una recomendación de la guía, no un umbral medido.

| Antes de subir | El harness ya debería estar en | Porque |
|---|---|---|
| Iniciativa (corridas programadas o por eventos) | Nivel 2, Gobernado | Los disparadores, las fuentes y los interruptores de apagado deben estar versionados y ser revisables |
| Autonomía de ejecución (corridas sin supervisión) | Nivel 3, Observable | Nadie mira la corrida, así que el registro de la corrida es el único testigo |
| Permisos de acción más allá de propuestas, en corridas sin supervisión | Nivel 4, Evaluado | Una acción preautorizada necesita evidencia de que se comporta correctamente, no confianza |
| Cualquiera de los tres, de forma continua | Nivel 5 | Los fallos de las corridas sin supervisión alimentan el mismo ciclo de regresión que cualquier otro fallo de agente |

Una implementación de referencia puede publicar su propia escala más fina. El [`company-brain-template`](https://github.com/marcosdh1987/company-brain-template/blob/main/docs/proactive/README.md) documenta seis niveles de proactividad para un brain de conocimiento, desde un brain pasivo hasta una autonomía acotada y gobernada. Esa escala es específica de ese template y combina estos ejes para un tipo de sistema. No reemplaza los niveles de esta página.

---

!!! note "Evaluar la madurez con honestidad"
    Dos reglas evitan que una evaluación de madurez se convierta en un folleto. Primero, en los Niveles 4-5 la unidad de trabajo es el **experimento** (una pregunta enunciada, brazos declarados, un modo que licencia su conclusión (ver [Las tres preguntas](../evaluation/the-three-questions.md)), no la corrida individual. Segundo, la evaluación misma se mantiene **humana y respaldada por evidencia**: un nivel reclamado por encima de "gobernado" debería apuntar a corridas y experimentos concretos, y una dimensión sin evidencia se reporta como *desconocida*, nunca se puntúa por intuición) la metodología aplica también a evaluar tu propia madurez.


### Próximos pasos
- Aprende a **[Construir una suite de evaluación interna](internal-evaluation-suite.md)**.
- Comprende la analogía **[De fallos de agentes a casos de regresión](failures-to-regression-cases.md)**.
- Explora el ciclo de **[Mejora continua del harness](continuous-harness-improvement.md)**.
- Lee el patrón de **[Inteligencia proactiva](../patterns/proactive-intelligence.md)** antes de programar un agente.
