
# Implementation Plan: Zero-dependency PowerShell HTML parser

**Branch**: `001-zero-dependency-powershell` | **Date**: 2025-10-01 | **Spec**: C:\Git\my-repos\from-html\specs\001-zero-dependency-powershell\spec.md
**Input**: Feature specification from `C:\Git\my-repos\from-html\specs\001-zero-dependency-powershell\spec.md`

## Execution Flow (/plan command scope)
```
1. Load feature spec from Input path
   → If not found: ERROR "No feature spec at {path}"
2. Fill Technical Context (scan for NEEDS CLARIFICATION)
   → Detect Project Type from file system structure or context (web=frontend+backend, mobile=app+api)
   → Set Structure Decision based on project type
3. Fill the Constitution Check section based on the content of the constitution document.
4. Evaluate Constitution Check section below
   → If violations exist: Document in Complexity Tracking
   → If no justification possible: ERROR "Simplify approach first"
   → Update Progress Tracking: Initial Constitution Check
5. Execute Phase 0 → research.md
   → If NEEDS CLARIFICATION remain: ERROR "Resolve unknowns"
6. Execute Phase 1 → contracts, data-model.md, quickstart.md, agent-specific template file (e.g., `CLAUDE.md` for Claude Code, `.github/copilot-instructions.md` for GitHub Copilot, `GEMINI.md` for Gemini CLI, `QWEN.md` for Qwen Code or `AGENTS.md` for opencode).
7. Re-evaluate Constitution Check section
   → If new violations: Refactor design, return to Phase 1
   → Update Progress Tracking: Post-Design Constitution Check
8. Plan Phase 2 → Describe task generation approach (DO NOT create tasks.md)
9. STOP - Ready for /tasks command
```

**IMPORTANT**: The /plan command STOPS at step 7. Phases 2-4 are executed by other commands:
- Phase 2: /tasks command creates tasks.md
- Phase 3-4: Implementation execution (manual or via tools)

## Summary
Build a zero‑dependency, cross‑platform PowerShell module for parsing HTML into a lightweight object model, selecting nodes via simple CSS‑like selectors (tag, class, id, [attr], [attr=value]), extracting text/attributes with deterministic typed outputs, and serializing back to HTML. Defaults: descendant‑or‑self selection, fail‑fast URI errors (overridable via -ErrorAction), encoding detection via meta charset else UTF‑8, and normalized text (collapse/trim, ignore script/style).

## Technical Context
**Language/Version**: PowerShell 7.4 LTS (develop on 7.5 RC; maintain 7.4 compatibility)  
**Primary Dependencies**: None (only .NET runtime and built‑in PowerShell)  
**Storage**: N/A  
**Testing**: Manual smoke checks during MVP; formal tests added post‑MVP  
**Target Platform**: Windows, Linux, macOS (PowerShell 7.4+)  
**Project Type**: Single project PowerShell module  
**Performance Goals**: Prefer O(n) operations; provide -First/-Limit to bound traversals  
**Constraints**: No external modules/CLIs; offline by default; no disk writes unless user directs; no telemetry  
**Scale/Scope**: Typical automation HTML snippets and reports (KB–few MB)

## Constitution Check
*GATE: Must pass before Phase 0 research. Re-check after Phase 1 design.*

Project gates derived from `.specify/memory/constitution.md`:
- Zero external dependencies: No third‑party modules/CLIs introduced; only .NET + built‑in PowerShell.
- Status: PASS (PowerShell‑only; no external deps)
- Cross‑platform: No OS‑specific code paths without guarded checks and inline comments.
- Status: PASS (no platform‑specific APIs planned)
- Idiomatic PowerShell UX: Approved verbs, Verb‑Noun naming, pipeline support where natural; use SupportsShouldProcess for mutating ops.
- Status: PASS (cmdlets: ConvertFrom/Find/Get/Get/ConvertTo)
- Deterministic outputs: Declare OutputType; emit typed objects; no mixed host/object output.
- Status: PASS (typed outputs; no host writes)
- Robust errors: Use specific terminating errors for unrecoverable states; consistent, actionable error records with FQIDs.
- Status: PASS (fail‑fast URI fetch; clear messages)
- Secure by default: No plaintext secrets; no unsafe eval/exec; no telemetry/analytics.
- Status: PASS
- Performance bounds: Prefer O(n) patterns; offer -First/-Limit to bound traversals in designs.
- Status: PASS
- Backward‑compatibility: Flag breaking changes to commands/parameters/output with MAJOR bump rationale.
- Status: PASS

## Project Structure

### Documentation (this feature)
```
specs/[###-feature]/
├── plan.md              # This file (/plan command output)
├── research.md          # Phase 0 output (/plan command)
├── data-model.md        # Phase 1 output (/plan command)
├── quickstart.md        # Phase 1 output (/plan command)
├── contracts/           # Phase 1 output (/plan command)
└── tasks.md             # Phase 2 output (/tasks command - NOT created by /plan)
```

### Source Code (repository root)
<!--
  ACTION REQUIRED: Replace the placeholder tree below with the concrete layout
  for this feature. Delete unused options and expand the chosen structure with
  real paths (e.g., apps/admin, packages/something). The delivered plan must
  not include Option labels.
-->
```
module/
├── JVD.PowerShell.Utility.Html.psd1
├── Public/
│   ├── ConvertFrom-Html.ps1
│   ├── Find-Html.ps1
│   ├── Get-HtmlText.ps1
│   ├── Get-HtmlAttribute.ps1
│   └── ConvertTo-Html.ps1
├── Private/
│   ├── Tokenizer.ps1
│   ├── Parser.ps1
│   ├── NodeModel.ps1
│   ├── Selector.ps1
│   └── Serializer.ps1
└── tests/
    ├── ConvertFrom-Html.Tests.ps1
    ├── Find-Html.Tests.ps1
    ├── Get-HtmlText.Tests.ps1
    ├── Get-HtmlAttribute.Tests.ps1
    └── RoundTrip.Tests.ps1

specs/001-zero-dependency-powershell/
├── plan.md
├── research.md
├── data-model.md
├── quickstart.md
└── contracts/
    └── commands.md
```

**Structure Decision**: Single PowerShell module with Public/Private separation to support idiomatic packaging and maintainability.

## Phase 0: Outline & Research
1. **Extract unknowns from Technical Context** above:
   - For each NEEDS CLARIFICATION → research task
   - For each dependency → best practices task
   - For each integration → patterns task

2. **Generate and dispatch research agents**:
   ```
   For each unknown in Technical Context:
     Task: "Research {unknown} for {feature context}"
   For each technology choice:
     Task: "Find best practices for {tech} in {domain}"
   ```

3. **Consolidate findings** in `research.md` using format:
   - Decision: [what was chosen]
   - Rationale: [why chosen]
   - Alternatives considered: [what else evaluated]

**Output**: research.md with all NEEDS CLARIFICATION resolved (created)

## Phase 1: Design & Contracts
*Prerequisites: research.md complete*

1. **Extract entities from feature spec** → `data-model.md`:
   - Entity name, fields, relationships
   - Validation rules from requirements
   - State transitions if applicable

2. **Generate API contracts** from functional requirements:
   - For each user action → endpoint
   - Use standard REST/GraphQL patterns
   - Output OpenAPI/GraphQL schema to `/contracts/`

3. **Generate contract tests** from contracts:
   - One test file per endpoint
   - Assert request/response schemas
   - Tests must fail (no implementation yet)

4. **Extract test scenarios** from user stories:
   - Each story → integration test scenario
   - Quickstart test = story validation steps

5. **Update agent file incrementally** (O(1) operation):
   - Run `.specify/scripts/powershell/update-agent-context.ps1 -AgentType copilot`
     **IMPORTANT**: Execute it exactly as specified above. Do not add or remove any arguments.
   - If exists: Add only NEW tech from current plan
   - Preserve manual additions between markers
   - Update recent changes (keep last 3)
   - Keep under 150 lines for token efficiency
   - Output to repository root

**Output**: data-model.md, /contracts/*, quickstart.md, agent-specific file (created)

## Phase 2: Task Planning Approach
*This section describes what the /tasks command will do - DO NOT execute during /plan*

**Task Generation Strategy**:
- Load `.specify/templates/tasks-template.md` as base
- Generate tasks from Phase 1 design docs (contracts, data model, quickstart)
- Each contract → contract test task [P]
- Each entity → model creation task [P] 
- Each user story → integration test task
- Implementation tasks to make tests pass

**Ordering Strategy**:
- TDD order: Tests before implementation 
- Dependency order: Models before services before UI
- Mark [P] for parallel execution (independent files)

**Estimated Output**: ~20 numbered, ordered tasks in tasks.md (created)

**IMPORTANT**: This phase is executed by the /tasks command, NOT by /plan

## Phase 3+: Future Implementation
*These phases are beyond the scope of the /plan command*

**Phase 3**: Task execution (/tasks command creates tasks.md)  
**Phase 4**: Implementation (execute tasks.md following constitutional principles)  
**Phase 5**: Validation (run tests, execute quickstart.md, performance validation)

## Complexity Tracking
*Fill ONLY if Constitution Check has violations that must be justified*

| Violation                  | Why Needed         | Simpler Alternative Rejected Because |
| -------------------------- | ------------------ | ------------------------------------ |
| [e.g., 4th project]        | [current need]     | [why 3 projects insufficient]        |
| [e.g., Repository pattern] | [specific problem] | [why direct DB access insufficient]  |


## Progress Tracking
*This checklist is updated during execution flow*

**Phase Status**:
- [x] Phase 0: Research complete (/plan command)
- [x] Phase 1: Design complete (/plan command)
- [x] Phase 2: Task planning complete (/plan command - describe approach only)
- [ ] Phase 3: Tasks generated (/tasks command)
- [ ] Phase 4: Implementation complete
- [ ] Phase 5: Validation passed

**Gate Status**:
- [x] Initial Constitution Check: PASS
- [x] Post-Design Constitution Check: PASS
- [x] All NEEDS CLARIFICATION resolved
- [ ] Complexity deviations documented

---
*Based on current Constitution - See `.specify/memory/constitution.md`*
