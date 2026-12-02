# Roadmap de Penfold

Estado real al 2026-11-23: **prototipo 0.1 ejecutable de extremo a extremo**.
Fases 0–6 implementadas y verificadas; la fase 7 está parcialmente cubierta
(ejemplos, demo y tests ya funcionan; quedan CI, retención, revisión de
seguridad y release). La fase 8 (app de escritorio Tauri) tiene su MVP
implementado. Los hitos sin marcar **no** deben considerarse terminados.

## Fase 0 — Fundación del monorepo (HECHA)

- [x] `pyproject.toml` con Python `>=3.11`, `uv`, dependencias y entry point
      `penfold = penfold.cli.main:app`.
- [x] Contrato HTTP versionado en
      [docs/development/API_CONTRACT.md](docs/development/API_CONTRACT.md).
- [x] Estructura `src/penfold/{cli,server,execution,workflows,agents,runtimes,config,integrations}`

- [x] Documentación base de producto y arquitectura.
- [ ] CI mínima: `ruff`, `pytest`.

## Fase 1 — Configuración, init y doctor (HECHA)

- [x] `penfold init`: crea `.orchestrator/` con `config.yaml`, `agents/`,
      `workflows/`, `state/`, `runs/`, `artifacts/` y SQLite inicializado.
- [x] Carga y validación de `config.yaml` con Pydantic v2.
- [x] `penfold doctor`: comprueba Python, dependencias, Git, puerto y proyecto
      inicializado.
- [x] Token local persistido en `.orchestrator/state/server.token` (0600).
- [x] `.gitignore` para `.orchestrator/state`, `runs` y `artifacts`.

## Fase 2 — Modelo de workflow y validación (HECHA)

- [x] Modelos Pydantic v2 de `WorkflowDefinition`, `WorkflowNode`,
      `WorkflowEdge` y `AgentDefinition`.
- [x] Carga/guardado de YAML con PyYAML y validación de contratos con
      `jsonschema`.
- [x] Reglas de validación de grafo: ids únicos, referencias existentes, nodos
      desconectados, ciclos sin límite y esquemas de salida.
- [x] Endpoints `/api/workflows` (GET/PUT/POST validate/DELETE) y
      `/api/agents` (GET/PUT).

## Fase 3 — Motor de ejecución (HECHA)

- [x] `GraphWorkflowEngine` con bucle de ejecución, checkpoints, cancelación,
      reanudación y aprobaciones, detrás del protocolo `ExecutionEngine`.
- [x] Los seis tipos de nodo: `input`, `agent`, `command`, `condition`,
      `approval`, `output`.
- [x] Resolución de mapeos `$inputs` / `$nodes`, operadores de condición,
      ramas `pass`/`fail`, unión explícita de ramas y bucles con
      `max_iterations` + límite global.
- [x] Persistencia en `runs`, `node_states`, `events` y `approvals`.

## Fase 4 — Runtimes (HECHA)

- [x] `MockRuntime` determinista con `mock.output` y marca `simulated: true`.
- [x] `CommandRuntime` con `shlex.split`, sin shell, `cwd` validado, timeout,
      redacción de secretos y reintentos.
- [x] Validación de `outputs.schema` y contrato `AgentRuntime.healthcheck` /
      `validate` / `execute` (ver
      [EXTENDING.md](docs/development/EXTENDING.md)).
- [x] Registro extensible de runtimes.

## Fase 5 — Servidor local y SSE (HECHA)

- [x] FastAPI + uvicorn en `127.0.0.1:8765` con token
      (`X-Penfold-Token` / `?token=` en SSE y artefactos).
- [x] Endpoints `/api/runs` (crear, listar, detalle, eventos, cancelar,
      reanudar, aprobar) y `/api/artifacts`.
- [x] SSE con replay por `after=<seq>` y heartbeat de 15 s.
- [x] Arranque con runs `running` → `paused` y recuperación desde checkpoints.

## Fase 6 — Interfaz de terminal (HECHA; editor web retirado)

- [x] Dashboard Rich (`penfold tui`): workflows, agentes e historial de runs.
- [x] Ejecución de workflows con entradas, estados de nodos y eventos en vivo.
- [x] Aprobación humana desde la terminal (`approve`/`reject`/`modify`/`cancel`).
- [x] Cancelación y reanudación desde checkpoints.
- [x] El editor React servido desde FastAPI fue eliminado; la definición se edita en YAML o desde el editor visual de la app Tauri.

## Fase 7 — Demo, endurecimiento y release 0.1 (EN CURSO)

- [x] Ejemplos `examples/simple`, `examples/feature-development` y
      `examples/approval-demo`.
- [x] Demo de extremo a extremo por terminal (ejecutar, ver estados, aprobar y
      recuperar el historial desde SQLite).
- [x] Tests de integración (`pytest`, `httpx`, `pytest-asyncio`) y de la TUI.
- [ ] Política de retención y purga de runs/artefactos.
- [ ] Revisión de seguridad final según [SECURITY.md](SECURITY.md) y release
      0.1.
- [ ] CI con `ruff` y `pytest`.

## Fase 8 — App de escritorio (MVP HECHO; ADR-0008)

- [x] Shell Tauri v2 + frontend TypeScript/Vite en `apps/desktop/`.
- [x] Backend como proceso hijo: arranque, lectura del token local y apagado al
      cerrar la ventana.
- [x] Lista de workflows y editor visual de grafos (nodos, aristas, handles
      `pass`/`fail`, configuración JSON) que guarda el YAML vía API.
- [x] Ejecución con entradas, eventos SSE, aprobaciones y cancelación/reanudación.
- [x] Historial de runs y pantalla de ajustes del proyecto/backend.
- [x] Orígenes Tauri añadidos al CORS sin tocar el contrato HTTP.
- [ ] Empaquetado y firma automatizados para Windows/macOS/Linux en CI.
- [ ] Tests automatizados del frontend (unitarios y e2e con WebView).

## Fuera del roadmap de 0.1

- LangGraph u otros frameworks externos de grafos.
- Docker, contenedores o sandbox del SO.
- Nube, multiusuario, cuentas o sincronización.
- Integraciones concretas con CLIs de IA de terceros.
- Worktrees aislados por run conectados al motor (el helper Git existe pero no
  está integrado en la ejecución).
