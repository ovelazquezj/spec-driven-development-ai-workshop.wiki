# El método

Cuatro papeles: **la pareja decide y aprueba**; **el chat pregunta y redacta**; **el agente de código ejecuta y prueba**;
**el cliente** (el instructor) **fija las reglas del negocio**.

## Las fases
| Fase | Qué se hace | Qué queda | Dónde |
|---|---|---|---|
| 0 · Fundamentos | El chat recibe el prompt socrático como primer mensaje y abre la bitácora | `BITACORA` | Chat |
| 1 · Explorar | Qué hace el usuario, lo mínimo que ya sirve, qué pasa cuando sale mal, qué queda fuera y con qué se construye | `VISION-00` | Chat |
| — | Las reglas del agente de código y el repositorio | `AGENTS.md`, repositorio en GitHub | Laptop y GitHub |
| 2 · Especificar | Requisitos comprobables, cada uno con ejemplos con números | `SRS-01` | Chat |
| 3 · Diseñar | Cómo se organiza, cada decisión con la alternativa descartada | `SDD-01`, `ADR` | Chat |
| 4 · Descomponer | De 4 a 5 tareas pequeñas, cada una con cómo se comprueba | `SDD-01` §6 | Chat |
| 5 · Implementar | Una tarea por instrucción y por commit | código | Agente de código |
| 6 · Verificar | Pruebas que pueden fallar y revisión de seguridad | `BITACORA` §2 y §3 | Agente y pareja |
| 7 · Consolidar | Los cambios entran por un CR; nada aprobado se edita | `CR-001`, versiones nuevas | Chat, agente y pareja |

Entre fase y fase hay una **compuerta humana**: la pareja lee, cuestiona, corrige y aprueba antes de seguir.

## Las reglas de cada IA
- **El chat** trabaja con el [prompt socrático](https://github.com/ovelazquezj/spec-driven-development-ai-workshop/blob/main/participante/prompt-socratico.md): una pregunta por mensaje, opciones con su consecuencia, `[PARA EL CLIENTE]` para las reglas del negocio, lo que nadie sabe se pregunta y cada decisión con su dueño `(cliente)`, `(pareja)` o `(supuesto)`.
- **El agente de código** lee [`AGENTS.md`](https://github.com/ovelazquezj/spec-driven-development-ai-workshop/blob/main/participante/plantillas/AGENTS.md) desde la raíz del repositorio: confirmar antes de construir, una tarea a la vez, todas las pruebas, bitácora, commit y push.

## Los documentos
Todas las plantillas tienen la misma forma: encabezado con ID, estado y versión; preguntas guía; ejemplo; y trazabilidad. Están en
[`participante/plantillas/`](https://github.com/ovelazquezj/spec-driven-development-ai-workshop/tree/main/participante/plantillas). El estándar completo, con las reglas de los IDs y los estados,
está en [`docs/estandar-sdd-taller.md`](https://github.com/ovelazquezj/spec-driven-development-ai-workshop/blob/main/docs/estandar-sdd-taller.md).

El método es una síntesis del autor a partir de Spec Kit, Kiro, OpenSpec y BMAD; no tiene validación empírica propia.

## Usar el método en tus proyectos: plugin para Claude Code
Fuera del taller, el estándar está empaquetado como un plugin de Claude Code, `sdd-ia`, para usarlo en cualquier proyecto: las 8 fases,
los 7 documentos, los IDs, las plantillas, el prompt socrático y el script de auditoría de trazabilidad, generalizado a cualquier lenguaje.
Trae un comando para cada paso (`/sdd-ia:iniciar`, `/sdd-ia:vision`, `/sdd-ia:srs`, `/sdd-ia:disenar`, `/sdd-ia:tareas`,
`/sdd-ia:implementar T-nn`, `/sdd-ia:verificar`, `/sdd-ia:cr`, `/sdd-ia:relevo`, `/sdd-ia:auditar`) y pide confirmación humana antes de
editar un documento con `estado: aprobado`: los cambios entran por un CR.

Es un complemento **opcional**, recomendación del autor para quien ya usa Claude Code; no es un requisito del estándar. El taller no lo
necesita: se imparte con un chat y Copilot en Codespaces, y los participantes trabajan con el kit.

```
/plugin marketplace add ovelazquezj/sdd-ia-plugin
/plugin install sdd-ia@sdd-ia
```
Repositorio: [ovelazquezj/sdd-ia-plugin](https://github.com/ovelazquezj/sdd-ia-plugin) · código MIT; documentación y plantillas CC BY 4.0.
