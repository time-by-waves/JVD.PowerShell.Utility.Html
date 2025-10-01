# Tasks: Zero-dependency PowerShell HTML parser

**Input**: Design documents from `specs/001-zero-dependency-powershell/`
**Prerequisites**: plan.md (required), research.md, data-model.md, contracts/

## Phase 3.1: Setup
- [ ] T001 Create module skeleton under `module/` (Public, Private, tests, psd1)
- [ ] T002 Create public cmdlet files:
      - `module/Public/ConvertFrom-Html.ps1`
      - `module/Public/Find-Html.ps1`
      - `module/Public/Get-HtmlText.ps1`
      - `module/Public/Get-HtmlAttribute.ps1`
      - `module/Public/ConvertTo-Html.ps1`
- [ ] T003 [P] Create private component files:
      - `module/Private/Tokenizer.ps1`
      - `module/Private/Parser.ps1`
      - `module/Private/NodeModel.ps1`
      - `module/Private/Selector.ps1`
      - `module/Private/Serializer.ps1`

## Phase 3.2: Tests First (TDD)
- [ ] T004 [P] Add Pester tests: `module/tests/ConvertFrom-Html.Tests.ps1`
      - Parse from -String, -Path, -Uri
      - Encoding: meta charset → UTF-8 fallback
      - URI: fail-fast default; `-ErrorAction Continue` override
- [ ] T005 [P] Add Pester tests: `module/tests/Find-Html.Tests.ps1`
      - Selectors: tag, `.class`, `#id`, `[attr]`, `[attr=value]` (case-sensitive)
      - Queries: descendant, default scope is descendant-or-self
      - Limits: `-First`, `-All`, `-Limit`
- [ ] T006 [P] Add Pester tests: `module/tests/Get-HtmlText.Tests.ps1`
      - Collapse whitespace and trim; ignore `<script>/<style>`
- [ ] T007 [P] Add Pester tests: `module/tests/Get-HtmlAttribute.Tests.ps1`
      - Typed outputs; deterministic behavior when missing
- [ ] T008 Add Pester tests: `module/tests/RoundTrip.Tests.ps1`
      - `ConvertTo-Html` preserves structure (with intended changes)

## Phase 3.3: Core Implementation
- [ ] T009 Implement `module/Private/Tokenizer.ps1`
- [ ] T010 Implement `module/Private/Parser.ps1`
- [ ] T011 Implement `module/Private/NodeModel.ps1`
- [ ] T012 Implement `module/Private/Selector.ps1` (presence + equals only)
- [ ] T013 Implement `module/Private/Serializer.ps1`
- [ ] T014 Implement `module/Public/ConvertFrom-Html.ps1`
- [ ] T015 Implement `module/Public/Find-Html.ps1`
- [ ] T016 Implement `module/Public/Get-HtmlText.ps1`
- [ ] T017 Implement `module/Public/Get-HtmlAttribute.ps1`
- [ ] T018 Implement `module/Public/ConvertTo-Html.ps1`

## Phase 3.4: Integration & Quality
- [ ] T019 [P] Cross-platform validation on PowerShell 7.4+ (Win/Linux/macOS)
- [ ] T020 [P] Performance pass: near O(n) typical; enforce `-Limit`
- [ ] T021 [P] UX & Help: comment-based help, approved verbs, `OutputType` attributes
- [ ] T022 [P] Security: no telemetry; no secrets in logs

## Dependencies
- T001 → T002, T003
- T003 → T009–T013
- T009 → T010 → T011 → T012–T018
- Tests precede implementations: T004–T008 before T014–T018
- Round-trip requires serializer: T013 → T018

## Notes
- Keep module zero-dependency and cross-platform.
- Adhere to constitution gates in implementation.
