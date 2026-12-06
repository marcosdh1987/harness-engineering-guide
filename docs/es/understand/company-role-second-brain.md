# Company Brain, Role Brain y Second Brain

!!! info "Sobre esta página"
    **Qué vas a aprender:** cómo distinguir alcances de conocimiento, ownership y límites de privacidad, y cómo evoluciona un brain de la documentación pasiva a la asistencia proactiva.

    **Para quién:** managers, PMs, AI champions, knowledge workers y equipos que diseñan contexto compartido.

    **Leela cuando:** estés decidiendo qué conocimiento compartir, especializar o mantener personal.

Estos nombres describen alcances de contexto. No exigen cuatro repositorios, cuatro productos ni una única jerarquía física.

| Concepto | Alcance | Ownership | Contenido habitual |
| --- | --- | --- | --- |
| Company Brain | Conocimiento organizacional | Organización | Políticas, decisiones, sistemas, convenciones y fuentes confiables |
| Team Brain | Contexto de equipo | Equipo | Forma de trabajo, objetivos actuales, decisiones locales y runbooks |
| Role Brain | Contexto funcional | Rol o función | Responsabilidades, workflows recurrentes y conocimiento específico |
| Second Brain | Contexto personal | Individuo | Notas, proyectos, fuentes, preferencias, decisiones y aprendizajes |

## Un modelo de composición

```mermaid
flowchart TB
    BASE["Base común"] --> SHARED["Contexto compartido"]
    SHARED --> ROLE["Contexto del rol"]
    ROLE --> PERSONAL["Contexto personal"]
    BASE -. puede reutilizarse con límites .-> PERSONAL
```

Las capas pueden componerse lógicamente. No tienen que implementarse como repositorios anidados. La búsqueda, el retrieval, los conectores, las skills, las reglas, la provenance y la seguridad pueden compartirse, mientras los datos, el acceso, la retención y los owners permanecen diferenciados.

## De la documentación pasiva al Company Brain proactivo

Un Company Brain no nace proactivo, y la mayoría no debería apurarse a serlo. La progresión que sigue es una escalera conceptual propuesta por esta guía. Cada etapa es útil por sí misma, y cada una es la precondición de la siguiente.

```mermaid
flowchart LR
    P["1. Documentación pasiva<br/>la leen las personas"] --> A["2. Base de conocimiento potenciada con IA<br/>los agentes la leen a pedido"]
    A --> O["3. Company Brain operativo<br/>las skills corren workflows gobernados"]
    O --> R["4. Company Brain proactivo<br/>las automatizaciones inician el trabajo"]
```

| Etapa | Qué es | Quién inicia el trabajo | Qué debe existir antes | Fallo típico si se apura |
| --- | --- | --- | --- | --- |
| 1. Documentación pasiva | Wikis, carpetas compartidas, notas de decisiones | Una persona que busca | Alguien que deja las cosas por escrito | Nadie confía en el contenido ni lo encuentra |
| 2. Base de conocimiento potenciada con IA | El mismo contenido, estructurado para que un agente pueda navegarlo y citarlo | Una persona que le pregunta a un agente | Fuentes, estados y provenance, para que las respuestas se puedan verificar | Respuestas fluidas construidas sobre páginas desactualizadas o sin verificar |
| 3. Company Brain operativo | El trabajo recurrente corre mediante skills gobernadas que leen y actualizan el brain | Una persona que invoca una skill | Registros canónicos, un flujo de promoción, gates de validación | Skills que escriben contenido sin revisar en archivos canónicos |
| 4. Company Brain proactivo | Las automatizaciones observan fuentes declaradas y preparan información antes de que se la pidan | Un horario, un evento o una condición | Todo lo anterior, más fuentes declaradas, permisos, estado operativo y feedback | Ruido, alertas duplicadas o acciones que nadie autorizó |

La etapa 4 es la aplicación, del lado del conocimiento, del patrón de [Inteligencia proactiva](../patterns/proactive-intelligence.md). Pasar a ella cambia quién toma la iniciativa. No cambia quién decide: la promoción a conocimiento canónico sigue siendo un paso confirmado por una persona en todas las etapas.

## Skills, automatizaciones, políticas y conocimiento

Un brain operativo o proactivo mantiene separadas cuatro cosas. Mezclarlas es la fuente más común de sistemas que nadie puede auditar.

| Elemento | Responde | Es | Cambia cuando | Ejemplo sintético |
| --- | --- | --- | --- | --- |
| **Skill** | ¿Cómo se ejecuta esta capacidad? | Un procedimiento versionado | Mejora la forma de hacer el trabajo | "Preparar un brief de renovación": qué hechos reunir, en qué orden, con qué formato |
| **Automatización** | ¿Cuándo corre y bajo qué condiciones? | Una declaración: disparador, fuentes, presupuesto, entrega | Cambian el horario, las condiciones o los destinatarios | "Días hábiles a las 07:30, si el registro de contratos está accesible, entregar al owner del contrato" |
| **Política** | ¿Qué está permitido? | Una regla que se hace cumplir fuera del modelo | La organización cambia lo que permite | "Esta automatización puede leer el registro y escribir borradores. No puede contactar proveedores" |
| **Conocimiento** | ¿Qué se mantiene como fuente canónica de verdad? | Contenido revisado, con fuente y estado | Un hecho se confirma, se reemplaza o se corrige | "El contrato C-118 renueva el 2027-04-10 (confirmado, fuente: adenda firmada)" |

De ahí salen tres consecuencias:

- Una skill funciona sin automatización: una persona puede correrla a demanda. Una automatización sin skill no tiene nada que ejecutar.
- Una automatización nunca se otorga permisos a sí misma. Referencia una política, y la política se aprueba por separado.
- Ni las skills ni las automatizaciones son conocimiento. Lo que una corrida observó o produjo es estado operativo hasta que una persona lo promueve.

## Obsidian como interfaz humana opcional

Un brain en Markdown se puede abrir como vault en [Obsidian](https://obsidian.md/) para recorrer links, backlinks, el grafo y canvas visuales. Es útil para quienes navegan mejor de forma visual que por rutas, y puede servir como superficie de feedback: quien lee marca un brief como útil o incorrecto en la misma nota, y esa marca se convierte en insumo de una propuesta.

Tratalo como una interfaz, no como una dependencia:

- **Opcional.** El brain debe seguir siendo completamente usable como Markdown plano en git, con cualquier editor o sin ninguno. Los agentes, la validación y las automatizaciones no requieren Obsidian.
- **Las vistas no son fuentes.** Un canvas o un grafo muestra cómo llegar a un documento. Lo que es cierto es el documento, con su fuente y su estado.
- **El feedback es una propuesta.** Una marca escrita en una nota se recolecta como feedback. No edita por sí sola una política, una configuración ni un hecho canónico.
- **La configuración local queda local.** El estado personal del workspace no pertenece al repositorio compartido.

El [`company-brain-template`](https://github.com/marcosdh1987/company-brain-template) sigue este enfoque: su documentación indica que el brain funciona sin ninguna configuración de Obsidian, y que la fuente de verdad es el Markdown, no el canvas.

## Adopción sin infraestructura

La adopción conceptual puede comenzar con un registro de fuentes, un decision log, reglas de ownership y un hábito de revisión. Una implementación de referencia resulta útil cuando un equipo necesita automatización repetible, conectores, validación o acceso de agentes.

!!! warning "Privacidad y confianza"
    El conocimiento organizacional compartido, el conocimiento personal privado, la telemetría operacional y la gestión de performance son categorías distintas. Un Second Brain no se convierte automáticamente en un activo organizacional. La telemetría individual tampoco es automáticamente una señal de performance.

Para el template técnico, consultá [company-brain-template](../reference-implementation/company-brain-template/index.md).
