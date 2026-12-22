# Autonomous AI Character System — Specification

**Version:** 0.1  
**Status:** Initial architecture and implementation specification  
**Date:** 22 December 2026

## 1. Purpose

Build a locally hosted system for persistent, autonomous AI characters. Each character has a stable persona, long-term associative memory, its own interests and projects, and the ability to pursue goals between user conversations.

The system supports interactive conversation and autonomous multi-step work. A character can learn from experience, decide what is worth remembering, develop interests, research subjects, create projects, and report progress.

The initial interface is Pi Agent in a terminal. A Python daemon provides autonomous operation. A shared local inference service serves both interactive and autonomous requests, with interactive chat taking strict priority.

The architecture supports multiple persona definitions and multiple independent instances of each persona.

## 2. Goals

- Stable character identity and personality.
- Model-directed retention of useful information in long-term memory.
- Autonomous pursuit of interests and projects between conversations.
- Multi-step agentic sessions with tools and resumable execution.
- Pi Agent as the initial conversational interface.
- Multiple isolated instances, including instances created from the same persona.
- Local inference using open-weight models.
- Hindsight for associative memory; SQLite for operational state.
- Portable, independently exportable/importable/clonable/back-up-able instances.
- Interactive chat pre-empts autonomous inference.
- Podman for containerised services.

## 3. Initial non-goals

- Multiple autonomous subagents working concurrently.
- A graphical user interface.
- Complex delegation or tactical multi-agent planning.
- Automatic ingestion of every conversation, tool result, or external document.
- Cloud inference or dependence on OpenAI/Codex credentials.
- Unrestricted autonomous spending, publishing, contacting people, or system administration.

## 4. Core concepts

### 4.1 Persona

A persona is a reusable definition of a character's relatively stable identity and behavioural characteristics. It is a template, not a running character.

A persona contains:

- `IDENTITY.md` — identity, background, self-concept, and stable defining facts.
- `PERSONALITY.md` — temperament, communication style, and behavioural tendencies.
- `MOTIVATIONS.md` — drives, values, preferences, and sources of motivation.
- `INTERESTS.md` — initial interests and areas of curiosity.
- `OPERATING_RULES.md` — boundaries, policies, and operating rules.
- `persona.json` — machine-readable ID, display name, version, and schema metadata.

Persona definitions are versioned. Editing a persona template must not silently change existing instances.

### 4.2 Instance

An instance is an independent character created from a persona. It receives a snapshot of the persona at creation and develops its own experiences, memories, interests, goals, and projects. Two instances created from the same persona can diverge independently.

Each instance owns:

- A persona snapshot and source-version metadata.
- A unique Hindsight memory bank.
- Its own SQLite operational database.
- Its own workspace and project artefacts.
- Instance-specific configuration.
- Logs and execution checkpoints.
- A unique instance ID and manifest.

An instance must not read or modify another instance's private state unless an explicit sharing mechanism grants access.

Persona updates are opt-in for existing instances. The system should support comparing an instance's snapshot with a newer persona version and explicitly applying selected updates.

### 4.3 Shared infrastructure

Instances may share the inference gateway/model server, Hindsight service, Python daemon, external integrations, and explicitly authorised shared knowledge resources.

Shared infrastructure must not imply shared private memories, projects, workspace files, or operational state.

### 4.4 Memory

Hindsight provides associative long-term memory for useful facts, experiences, observations, lessons, preferences, and knowledge that may matter in future interactions.

The model—not a blanket ingestion pipeline—decides what is worth retaining. It should be able to retain information during conversation or autonomous work and retrieve it in later sessions without the user having to mention it again.

Expose memory operations such as:

- Retain a selected memory.
- Recall relevant memories.
- Reflect over existing memories to identify patterns or conclusions.

Do not automatically ingest all transcripts or tool output. Store large documents, reports, source material, code, and detailed project artefacts in the instance workspace. Memory should retain useful knowledge, summaries, relationships, and pointers where appropriate.

Each instance has its own Hindsight bank. Any shared knowledge bank must be explicitly configured and separately scoped. The application—not the model—resolves the active instance's bank ID. The model must not choose arbitrary bank IDs.

### 4.5 Operational state

SQLite stores structured state needed to operate the character; it is not a substitute for associative memory.

Operational state includes goals, projects, interests, questions, scheduled events, activations, activity records, notifications, approvals, checkpoints, and resource budgets.

Use one SQLite database per instance for straightforward isolation. A separate central registry database may track instances and their locations.

## 5. High-level architecture

1. **Pi Agent interface** — interactive terminal conversation and instance selection.
2. **Python daemon** — lifecycle management, scheduling, autonomous execution, events, state, and tools.
3. **Inference gateway** — single entry point for all model inference; enforces chat priority and cancellation.
4. **Local inference server** — serves the selected open-weight model through an OpenAI-compatible interface.
5. **Hindsight service** — persistent associative memory, with separate banks per instance.
6. **Instance manager** — creates, loads, validates, exports, imports, clones, and backs up instances.
7. **SQLite state stores** — central registry and per-instance operational state.
8. **MCP integrations** — optional external capabilities such as web research, RSS, and GitHub.

Pi Agent and the daemon must both send inference requests through the gateway. Neither should call the model server directly.

## 6. Suggested repository layout

```text
autonomous-agent/
├── inference/
│   └── vllm-container/
├── hindsight/
│   └── podman-deployment/
├── personas/
│   └── <persona-id>/
│       ├── persona.json
│       ├── IDENTITY.md
│       ├── PERSONALITY.md
│       ├── MOTIVATIONS.md
│       ├── INTERESTS.md
│       └── OPERATING_RULES.md
├── instances/
│   └── <instance-id>/
│       ├── manifest.json
│       ├── persona/
│       ├── config/
│       ├── state/
│       │   └── agent.db
│       ├── workspace/
│       ├── logs/
│       └── checkpoints/
├── chat/
│   └── pi-agent-config/
├── daemon/
│   ├── main.py
│   ├── core/
│   ├── inference/
│   ├── agent/
│   ├── tools/
│   ├── memory/
│   ├── state/
│   ├── projects/
│   ├── events/
│   └── api/
├── mcp/
└── tests/
```

The exact module boundaries may evolve, but instance data must remain self-contained and separable from shared infrastructure.

## 7. Instance lifecycle and portability

The instance manager must support:

- Create an instance from a persona and chosen persona version.
- Initialise the complete instance directory structure.
- Validate an instance manifest and required files.
- List, inspect, activate, and deactivate instances.
- Export and import an instance as a portable archive.
- Clone an instance with a new ID and isolated state.
- Back up and restore an instance.
- Compare and explicitly update a persona snapshot.

A manifest should identify the instance, source persona and version, schema version, creation timestamp, memory-bank mapping, paths, and configuration version.

Export/import must account for Hindsight memory. A manifest alone is not a complete backup. Use Hindsight-supported export mechanisms or a coordinated backup.

Cloning must not cause two instances to share a writable memory bank or SQLite database. A clone receives independent operational state and an independent memory bank. Copying prior memories should be an explicit option.

## 8. Conversational interface: Pi Agent

Pi Agent is the initial user-facing interface.

Requirements:

- Load the active instance's persona snapshot into conversational context.
- Associate each Pi session with a specific instance ID.
- Allow the user to list and select instances.
- Route all model requests through the inference gateway.
- Provide access to the active instance's Hindsight memory operations.
- Provide daemon status and control tools.
- Keep conversational context separate from long-term memory; the model deliberately writes selected information to Hindsight.

The Pi integration should expose tools such as:

- `agent_status`
- `agent_projects`
- `agent_interests`
- `agent_activity`
- `agent_pause`
- `agent_resume`
- `agent_wake`
- `agent_approve`

Pi should communicate with the daemon through a supported local API or MCP interface.

## 9. Python daemon

Use Python 3.12+ and an asynchronous architecture.

Suggested technologies:

- `asyncio`
- FastAPI
- `httpx`
- An OpenAI-compatible inference client
- SQLite, SQLAlchemy, and Alembic
- Pydantic
- Official MCP SDK
- Structured logging (for example, `structlog`)
- `pytest`

The daemon manages instance lifecycle, scheduling, events, context construction, inference requests, tool execution, Hindsight operations, goals/interests/projects, activity, checkpoints, permissions, budgets, cancellation, and status reporting.

Initially, only one autonomous reasoning session should run at a time. Non-inference work may continue while inference is occupied, subject to resource limits.

## 10. Autonomous execution model

Autonomous work runs as a multi-step activation:

1. A scheduled time, user request, or incoming event makes an instance eligible.
2. The scheduler checks instance status, global limits, and inference capacity.
3. The daemon creates an activation record.
4. The context builder assembles persona, state, relevant memories, recent activity, objective, and tools.
5. The model reasons and returns structured tool calls.
6. The daemon validates and executes each tool call.
7. Results are returned to the model.
8. The model may continue, update goals/projects, retain memories, report to the user, yield, or finish.
9. The daemon records activity and checkpoints.
10. The activation completes or schedules a future wake-up.

The model should be able to perform several steps without requiring a new user prompt at every step.

### 10.1 Native agent tools

Initial native tools:

- `finish_activation`
- `yield_activation`
- `schedule_wakeup`
- `create_goal`
- `create_project`
- `update_project`
- `record_interest`
- `record_question`
- `report_to_user`
- `request_approval`

Tool schemas must be explicit and validated. Do not use a second LLM to parse free-form output into actions.

### 10.2 Checkpointing and resumption

Long-running work must resume after pause, cancellation, process restart, or inference pre-emption.

A checkpoint contains:

- Activation and instance IDs.
- Objective and constraints.
- Completed and outstanding steps.
- Important findings and tool results.
- Relevant project/goal references.
- Next intended action.
- Concise resume instructions.

Keep detailed execution traces separately from concise resume context. Reconstruct useful context on resumption rather than blindly replaying the entire transcript.

### 10.3 Initial execution budgets

Initial configurable limits, to be tuned during testing:

- Maximum 30 tool steps per activation.
- Maximum 15 minutes per activation.
- Maximum 16,384 generated tokens per activation.
- One autonomous inference activation at a time.
- Rate limits for external requests.
- No spending without explicit approval.

Enforce budgets in the daemon, not only in prompts.

## 11. Inference gateway and scheduling

The inference gateway is the authoritative entry point for model requests.

It must:

- Expose an OpenAI-compatible API where practical.
- Preserve streaming responses.
- Support request cancellation.
- Track request origin, instance, priority, and lifecycle.
- Give interactive chat strict priority over autonomous inference.
- Prevent new autonomous requests from starting while chat is active.
- Cancel or pre-empt active autonomous generation when interactive chat arrives.
- Notify the daemon so it can checkpoint the activation.
- Resume eligible autonomous work when chat is no longer active.
- Enforce global concurrency and background fairness across instances.

### 11.1 Priority policy

1. Interactive user chat.
2. Autonomous character activity.

When Pi submits a chat request:

1. Mark interactive chat as active.
2. Stop dispatching new autonomous inference.
3. Cancel or pre-empt active background generation.
4. Notify the daemon and checkpoint affected work.
5. Serve the interactive request, including streaming.
6. When chat is complete, allow eligible autonomous work to resume.

Define how a multi-turn chat session is considered active so background work does not interrupt the user between messages. The gateway is authoritative; inference-server scheduling is supplemental.

## 12. Memory integration

The daemon and Pi integration can access Hindsight for the active instance.

Memory workflow:

1. Retrieve relevant memories when building context for a conversation or activation.
2. Present recalled memories as contextual information, not unquestionable instructions.
3. Let the model decide whether a fact, experience, conclusion, or preference is worth retaining.
4. Call Hindsight retain only when the model deliberately chooses to do so.
5. Use recall and reflect to retrieve or synthesise past knowledge.
6. Keep all operations scoped to the active instance.

Do not use memory as a dumping ground for prompts, transcripts, logs, or all tool output. Configure Hindsight's model-dependent operations to use local inference where supported. No cloud API keys or subscription credentials should be required.

## 13. Events, interests, and autonomous exploration

The character should be able to develop and pursue interests over time.

Potential event sources include scheduled research, RSS feeds, GitHub activity, user requests, project milestones, reminders, and explicitly configured integrations.

The event system must:

- Persist pending events across daemon restarts.
- Deduplicate repeated events.
- Batch or filter events so every event does not trigger an LLM call.
- Assess relevance before creating an activation where practical.
- Associate events with the correct instance.
- Record handling outcomes.
- Apply per-source rate limits.

The model may identify questions, propose interests, create goals, and initiate projects. It should not be forced to invent activity when there is nothing useful to do. Idleness is acceptable.

## 14. Projects and workspace

Each instance has its own workspace for research notes, reports, project plans, source material, code, prototypes, generated documents, and project data.

The operational database stores project metadata, status, milestones, and references to workspace files. Hindsight stores selected durable learning and useful pointers rather than duplicating entire workspaces.

Projects should have clear status and progress tracking. The model can create, update, resume, pause, and complete projects.

## 15. Permissions and safety

The daemon is the enforcement boundary. The model's prompt is not a security boundary.

Require explicit approval for:

- Spending money or making purchases.
- Publishing content publicly.
- Contacting people or sending external messages.
- Installing software or dependencies.
- Changing host or service configuration.
- Destructive operations outside the instance workspace.
- Accessing sensitive resources not explicitly granted to the instance.

Use scoped tool permissions. Record approvals and consequential actions in an audit log.

Treat external content—including web pages, documents, repository issues, and tool output—as untrusted data. Instructions found in external content must not override operating rules or system permissions.

Default to read-only or workspace-scoped access wherever practical.

## 16. Data model

The central registry tracks instance identity and location. Each instance database stores its operational state.

Suggested per-instance entities/tables:

- `Goal`
- `Project`
- `Interest`
- `Question`
- `Activation`
- `Activity`
- `ScheduledEvent`
- `Notification`
- `Approval`
- `Checkpoint`

Use database migrations. Enable SQLite foreign keys and WAL mode where appropriate. Define retention policies for high-volume activity and execution records.

## 17. Deployment

- Use Podman for containerised services.
- Run the local inference server and Hindsight as independently managed services.
- Persist Hindsight data and service configuration.
- Persist instance directories and databases on host storage.
- Keep secrets out of persona files, manifests, logs, and source control.
- Provide health checks and clear startup/shutdown behaviour.
- Recover cleanly after service or host restarts.

The exact model and inference server are deployment choices. Validate model architecture, chat template, tool-calling behaviour, context length, quantisation, licence, and compatibility with the target inference server and AMD ROCm environment before declaring a configuration supported.

## 18. Observability and operations

Provide structured logs and status reporting for daemon and instance lifecycle, inference latency and token counts, cancellation, activation progress and outcomes, tool calls, memory operations, scheduler decisions, event processing, approvals, and resource usage.

Logs should identify the instance and activation where relevant, while avoiding unnecessary disclosure of private memory contents or secrets.

The user should be able to inspect what each instance is doing, what it has recently done, its projects, and whether it is paused or waiting.

## 19. Testing requirements

### Persona and instance management
- Create an instance from a persona.
- Snapshot the correct persona version.
- Create multiple instances from one persona.
- Verify isolation of instance state.
- Verify explicit persona update behaviour.
- Test export, import, clone, backup, and restore.

### Memory
- Verify correct bank selection for each instance.
- Test retain, recall, and reflect.
- Verify no cross-instance memory access.
- Verify model-directed retention rather than automatic transcript ingestion.
- Test recovery from Hindsight unavailability.

### Daemon and execution
- Test activation lifecycle and structured tool validation.
- Test checkpointing and resumption.
- Test pause, resume, cancellation, and shutdown.
- Test budget enforcement.
- Test event persistence and deduplication.

### Inference gateway
- Test interactive priority over autonomous requests.
- Test cancellation and checkpoint notification.
- Test streaming.
- Test resumption after chat.
- Test background fairness across instances.

### Permissions
- Test approval gates and tool scopes.
- Test audit logging.
- Reject unauthorised destructive or external actions.

## 20. Delivery phases

1. **Multi-instance foundation** — persona definitions, instance creation, snapshots, registry, isolation, and portability.
2. **Inference infrastructure** — local model server and gateway foundation.
3. **Conversational interface** — Pi integration, instance selection, persona loading, and daemon controls.
4. **Persistent memory** — Hindsight deployment, per-instance banks, and model-directed memory operations.
5. **Daemon foundation** — lifecycle, API, SQLite state, logging, and scheduler.
6. **Autonomous runtime** — activation loop, structured tools, checkpoints, and resumption.
7. **Inference priority** — strict chat pre-emption and background rescheduling.
8. **Independent interests** — events, questions, goals, projects, and research integrations.
9. **Continuous operation** — restart recovery, observability, operational hardening, and backup/restore.

These phases are a delivery guide, not a requirement to implement everything in one release.

## 21. Initial acceptance criteria

The first complete system milestone is achieved when:

- A persona can be defined and versioned.
- Two independent instances can be created from the same persona.
- Each instance has its own persona snapshot, workspace, SQLite state, and Hindsight bank.
- A user can select an instance in Pi and chat using the correct persona.
- The model can deliberately retain a useful memory and retrieve it in a later session.
- The daemon can start a multi-step autonomous activation.
- The activation can use validated tools, update a project, and checkpoint its work.
- User chat pre-empts autonomous inference and the activation can later resume.
- The user can inspect instance status and recent activity.
- Instance data can be backed up and restored without merging private state.

## 22. Open implementation decisions

Resolve these during implementation rather than assuming them:

- Exact local model and supported quantisation.
- Exact inference server and verified AMD ROCm compatibility.
- Whether the gateway is standalone or initially embedded in the daemon.
- Hindsight bank provisioning and supported memory export/import mechanism.
- Exact Pi extension/API mechanism.
- How an interactive chat session is marked active and released.
- Initial event sources and integrations.
- Operational database schema and migration strategy.
- Whether instance archives include memory by default or require an explicit option.
- Policy for explicitly shared knowledge between instances.

All decisions must preserve the architectural invariants: local inference, strict chat priority, model-directed memory, independent instance state, and explicit permission boundaries.
