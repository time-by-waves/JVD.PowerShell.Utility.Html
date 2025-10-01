<!--
Sync Impact Report
- Version change: N/A → 0.1.0
- Modified principles: Initialized with 8 core principles
- Added sections: Context & Constraints; Non-Functional Priorities
- Removed sections: None
- Templates requiring updates:
	✅ .specify/templates/plan-template.md (reference + Constitution Check gates)
	✅ .specify/templates/spec-template.md (reviewed; no change needed)
	✅ .specify/templates/tasks-template.md (reviewed; no change needed)
	⚠  .specify/templates/commands/*.md (no command templates present; N/A)
- Follow-up TODOs: None (all placeholders resolved)
-->

# JVD.PowerShell.Utility.Html Constitution

## Core Principles

### Zero external dependencies
- The module MUST NOT rely on third‑party libraries or external CLIs.
- Only .NET runtime and built‑in PowerShell features MAY be used.

Rationale: Ensures portability, minimal footprint, and straightforward installation.

### Cross‑platform compatibility
- The module MUST run on Windows, Linux, and macOS without code changes.
- Any platform divergences MUST be guarded and documented inline in code comments.

Rationale: Maximizes usability across environments with minimal maintenance.

### Idiomatic PowerShell UX
- Public commands MUST use approved verbs and Verb‑Noun naming.
- Pipeline input SHOULD be supported where natural; stable object output is REQUIRED.
- Mutating operations MUST implement SupportsShouldProcess for ‑WhatIf/‑Confirm.

Rationale: Delivers a predictable, native PowerShell experience.

### Deterministic, typed outputs
- Functions MUST emit consistent, typed objects with declared OutputType.
- Do not mix host writes with object output; prefer Write‑Output/Verbose/Debug.

Rationale: Enables composition, predictability, and easy downstream processing.

### Robust error handling
- Use specific terminating errors for unrecoverable states; avoid swallow‑catch.
- Provide actionable, consistent error records with fully‑qualified error IDs.

Rationale: Improves debuggability and reliability in automation.

### Secure by default
- No plaintext secret handling; never echo or log sensitive data.
- Avoid unsafe eval/exec patterns; sanitize/escape when shelling out (rare).
- No telemetry or analytics; never collect or transmit usage data.

Rationale: Reduces risk when running in shared or CI environments.

### Performance within practical bounds
- Favor linear‑time operations on typical inputs; avoid quadratic patterns on large documents.
- Provide parameters such as ‑First/‑Limit to constrain expensive traversals.

Rationale: Keeps the parser responsive for common scripting scenarios.

### Backward‑compatible public contract (pre‑1.0)
- Breaking changes to public commands/parameters/output MUST bump MAJOR (even pre‑1.0).
- Deprecations SHOULD include warnings and migration notes inline.

Rationale: Protects consumers and stabilizes early adoption.

## Context & Constraints

- Platforms: Windows, Linux, macOS; no platform‑specific code expected.
- PowerShell versions: Develop on 7.5 RC; target compatibility 7.4 LTS.
- Dependencies: None (no external modules or third‑party libraries; only .NET and PowerShell built‑ins).
- Security sensitivity: Low.
- Versioning scheme: SemVer.
- Environment limits:
	- No network calls beyond optional URI input fetch; honor system proxies and timeouts if used.
	- No disk writes unless explicitly requested by the user (e.g., output redirection).
	- No telemetry, analytics, or usage tracking.

## Non‑Functional Priorities

- Simplicity over feature breadth.
- Discoverable UX (Get‑Help, tab completion).
- Readability and maintainability.
- Cross‑platform parity.
- Clear error reporting.

## Governance

- Constitution supersedes conflicting practices in this project. Compliance is reviewed during code review and feature planning.
- Amendment procedure:
	* PATCH for clarifications/wording.
	* MINOR for new principles or expanded guidance.
	* MAJOR for removals/redefinitions of principles or compatibility‑impacting changes.
- Enforcement & precedence:
	* When rules conflict, precedence is: Security > Correctness > Compatibility > Performance > Convenience.
	* The planning/analysis process MUST flag deviations; changes that violate this constitution MUST be explicitly authorized by a maintainer and recorded in CHANGELOG notes.
- Versioning and dates policy:
	* Ratification date is the original adoption date.
	* Last amended date records the latest approved change to this document.
	* Version increments follow the amendment procedure above.

**Version**: 0.1.0 | **Ratified**: 2025-09-29 | **Last Amended**: 2025-10-01