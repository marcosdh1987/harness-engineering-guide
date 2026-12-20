# Agentes autónomos y roles

> [!NOTE]
> **Contenido generado**: Esta página se genera automáticamente a partir del snapshot de la plantilla.
> - **Commit de referencia**: [6eab195](https://github.com/marcosdh1987/ml-python-base/commit/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6) en la rama `main`
> - **Última sincronización**: `2026-12-20T03:43:33.209259Z`
> - **Artefactos de referencia**:
>   - [.github/agents/](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/)
> *Nota: Este es un resumen de estudio e índice. La implementación y gobernanza autoritativas permanecen en el repositorio de origen.*
## Roles de agentes gobernados

La implementación de referencia define personas de agentes especializados bajo `.github/agents/`. El motor de sincronización compila y proyecta estas definiciones en las configuraciones de subagentes objetivo (por ejemplo, subagentes Markdown de Claude Code, archivos de configuración TOML de Codex, etc.).

### Personas de agentes detectadas

| Persona del agente | Ruta de configuración | Enlace de GitHub |
|---|---|---|
| `tester` | `.github/agents/tester.md` | [Link](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/tester.md) |
| `documenter` | `.github/agents/documenter.md` | [Link](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/documenter.md) |
| `implementer` | `.github/agents/implementer.md` | [Link](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/implementer.md) |
| `planner` | `.github/agents/planner.md` | [Link](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/planner.md) |
| `reviewer` | `.github/agents/reviewer.md` | [Link](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/reviewer.md) |
| `orchestrator` | `.github/agents/orchestrator.md` | [Link](https://github.com/marcosdh1987/ml-python-base/blob/6eab195e1e5039e6eea24ea0feda8f9eae66cfe6/.github/agents/orchestrator.md) |

### Roles y capacidades de los agentes

Según los metadatos de la plantilla, se asignan los siguientes roles:
- **orchestrator**: Coordina tareas entre subagentes especializados y realiza el seguimiento de checklists de implementación.
- **planner**: Analiza la estructura del repositorio, interpreta requisitos y elabora planes de implementación.
- **documenter**: Gestiona los sitios de documentación generados y garantiza el cumplimiento de los estándares de legibilidad.
- **reviewer**: Realiza revisiones estrictas de calidad de código frente a los límites de arquitectura y dominio.
- **tester**: Genera suites de pruebas unitarias, de integración y E2E basadas en los cambios.
- **implementer**: Se encarga de las modificaciones de código reales y aplica patrones de código limpio.
