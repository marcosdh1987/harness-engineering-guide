# Control de drift

El drift aparece cuando reglas, skills, docs, adapters y automatización dejan de coincidir entre sí.

## Por qué importa

El drift hace que las herramientas de IA sean menos confiables y que las revisiones humanas sean más lentas. Las personas dejan de confiar en el proceso documentado cuando los artefactos generados ya no coinciden con la intención fuente.

## Cómo reducirlo

Usa verificaciones de CI, comandos de sincronización, revisiones de documentación y pequeños ciclos de mantenimiento para mantener alineado el harness.

## La inicialización es una migración

El drift no se acumula solo a lo largo de meses. Se puede crear con un solo comando, cuando un proyecto se genera a partir de un template. Un inicializador renombra un paquete, selecciona opciones y elimina lo que el proyecto nuevo no necesita. Eso es una migración de cada artefacto que hace referencia a la identidad del template, y merece la misma verificación que cualquier otra migración.

La regla: **un proyecto generado debe validarse de forma independiente, después de la inicialización, como el proyecto que ahora es.**

### Por qué un template en verde no certifica el proyecto generado

Una suite de tests que pasa en el template es evidencia sobre el template. Dice poco sobre lo que produjo el inicializador, por cuatro motivos:

1. **Los tests corrieron antes de la transformación.** Ejercitaron los nombres, las rutas y el conjunto de opciones del template, no los que tiene el proyecto nuevo.
2. **Muchos artefactos del harness fallan en silencio.** Una regla de IA con alcance por ruta cuyo glob ya no coincide con ningún archivo simplemente nunca se carga. Ningún test falla, ninguna herramienta reporta un error, y el agente trabaja sin la regla.
3. **El inicializador reescribe menos archivos que los que mencionan la identidad.** El código suele estar cubierto. Las reglas, los diagramas, la documentación, la configuración de CI y los nombres de contenedores se pasan por alto con facilidad.
4. **Quitar una opción puede quitar sus tests.** La suite sigue en verde porque se achicó, no porque la combinación restante haya sido verificada.

```mermaid
flowchart LR
    T["Template<br/>pasa su propio gate"] --> I["Inicializar<br/>renombrar · seleccionar · eliminar"]
    I --> G["Proyecto generado"]
    G --> V{"Validación independiente<br/>clon limpio, gate propio"}
    V -->|"pasa"| R["Publicar o entregar"]
    V -->|"falla"| X["Corregir el inicializador<br/>sumar un test de regresión"]
    X --> T
```

### Qué verificar en el proyecto generado

| Superficie | Qué se rompe después de inicializar | Chequeo independiente |
| --- | --- | --- |
| **Renombrado del paquete** | Imports, entry points, claves de configuración y nombres de contenedores e imágenes conservan el nombre anterior | Buscar la identidad anterior en todo el árbol, no solo en el código fuente; instalar y correr desde un clon limpio |
| **Reglas de IA con alcance por ruta** | Los globs de las reglas siguen apuntando a la ruta del paquete anterior, así que las reglas nunca se cargan | Un test que afirma que cada glob de regla coincide con al menos un archivo existente |
| **Diagramas de arquitectura** | Los diagramas describen opciones que se eliminaron o una estructura que se renombró | Generar los diagramas desde el código y hacer fallar el gate cuando el archivo versionado difiere |
| **Gates de calidad** | Los gates referencian rutas, ramas base o targets que no existen en el proyecto nuevo | Correr el gate completo en el proyecto generado, incluidos los chequeos de drift de archivos generados |
| **Referencias a configuración privada** | Valores por defecto que apuntan a un upstream privado, un registry o un servicio interno | Un proyecto que funciona desde un clon limpio, sin acceso al template ni a ningún servicio privado |
| **Capacidades opcionales** | Una capacidad eliminada deja imports o documentación atrás; una conservada se carga cuando debería quedar inerte | Un test que verifica que el camino por defecto no carga ninguna dependencia opcional ni abre ninguna conexión |
| **Tests de regresión** | Un defecto encontrado después de inicializar se corrige a mano en el proyecto generado y reaparece en el siguiente | Corregirlo en el inicializador y fijarlo con un test que viaja con el template |

### Evidencia de un repositorio público

La lección surge de la preparación de [`agent-starter-demo`](https://github.com/marcosdh1987/agent-starter-demo), un proyecto público generado a partir de un template privado de agentes y luego preparado como repositorio independiente. Estos son hechos que se pueden leer en ese repositorio:

- Su test de la configuración de la herramienta de IA afirma que cada regla con alcance por ruta coincide con un archivo que existe, y registra el motivo: un renombrado del paquete dejó una vez dos reglas apuntando a la ruta del paquete anterior.
- Su diagrama de arquitectura se genera a partir del grafo compilado del agente, y un test falla cuando el diagrama versionado tiene drift.
- Un test de footprint falla si un agente por defecto carga una dependencia opcional o abre un socket.
- Sus notas de procedencia indican que el proyecto no necesita acceso al template ni a ningún servicio privado, y el índice de sus registros de decisión marca los mecanismos exclusivos del template que los registros heredados todavía mencionan.

Se trata de un proyecto y un template. Respalda la regla como recomendación de la guía, no como un resultado medido entre equipos.

### Una práctica mínima

1. En el CI del template, correr el inicializador en un directorio temporal para cada conjunto de opciones soportado.
2. Correr ahí el gate propio del proyecto generado, desde un entorno limpio.
3. Buscar en el árbol generado la identidad del template y referencias privadas.
4. Cuando un proyecto generado revela un defecto, corregir el inicializador, sumar el test de regresión al template y regenerar.
