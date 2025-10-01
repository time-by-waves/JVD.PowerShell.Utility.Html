PROJECT_NAME: JVD.PowerShell.Utility.Html
SUMMARY: Lightweight, zero‑dependency HTML parser for PowerShell. Cross‑platform, idiomatic UX, focused on scriptability.
DOMAIN: HTML parsing and selection
PRIMARY_USERS: Sysadmins, SRE/DevOps engineers, developers needing structured HTML parsing in scripts

CONTEXT & CONSTRAINTS:
- PLATFORMS: Windows, Linux, macOS; no platform‑specific code expected.
- POWERSHELL_VERSIONS: Develop on 7.5 RC; target compatibility 7.4 LTS.
- DEPENDENCIES: None (no external modules or third‑party libraries; only .NET and PowerShell built‑ins).
- SECURITY_SENSITIVITY: low
- VERSIONING_SCHEME: SemVer
- ENV_LIMITS:
  - No network calls beyond optional URI input fetch; honor system proxies and timeouts if used.
  - No disk writes unless explicitly requested by the user (e.g., output redirection).
  - No telemetry, analytics, or usage tracking.

EXCLUDE_SECTIONS:
- Testing (no test plans or mentions)
- Documentation (no docs or help generation sections)
- Examples
- Build/Packaging/Tools
- Formal GitHub files (CONTRIBUTING.md, CODE_OF_CONDUCT.md, SECURITY.md, LICENSE, issue/PR templates)
- Publishing target
- Telemetry
- Release channels
- Licensing

GUIDANCE:
- Do not reference or create the excluded sections anywhere in the constitution. Keep scope minimal and implementation‑focused.

PRINCIPLES_COUNT: 8
PRINCIPLES:

- NAME: Zero external dependencies
  RULES:
    - The module MUST NOT rely on third‑party libraries or external CLIs.
    - Only .NET runtime and built‑in PowerShell features MAY be used.
  RATIONALE: Ensures portability, minimal footprint, and straightforward installation.

- NAME: Cross‑platform compatibility
  RULES:
    - The module MUST run on Windows, Linux, and macOS without code changes.
    - Any platform divergences MUST be guarded and documented inline in code comments.
  RATIONALE: Maximizes usability across environments with minimal maintenance.

- NAME: Idiomatic PowerShell UX
  RULES:
    - Public commands MUST use approved verbs and Verb‑Noun naming.
    - Pipeline input SHOULD be supported where natural; stable object output is REQUIRED.
    - Mutating operations MUST implement SupportsShouldProcess for ‑WhatIf/‑Confirm.
  RATIONALE: Delivers a predictable, native PowerShell experience.

- NAME: Deterministic, typed outputs
  RULES:
    - Functions MUST emit consistent, typed objects with declared OutputType.
    - Do not mix host writes with object output; prefer Write‑Output/Verbose/Debug.
  RATIONALE: Enables composition, predictability, and easy downstream processing.

- NAME: Robust error handling
  RULES:
    - Use specific terminating errors for unrecoverable states; avoid swallow‑catch.
    - Provide actionable, consistent error records with fully‑qualified error IDs.
  RATIONALE: Improves debuggability and reliability in automation.

- NAME: Secure by default
  RULES:
    - No plaintext secret handling; never echo or log sensitive data.
    - Avoid unsafe eval/exec patterns; sanitize/escape when shelling out (rare).
    - No telemetry or analytics; never collect or transmit usage data.
  RATIONALE: Reduces risk when running in shared or CI environments.

- NAME: Performance within practical bounds
  RULES:
    - Favor linear‑time operations on typical inputs; avoid quadratic patterns on large documents.
    - Provide parameters such as ‑First/‑Limit to constrain expensive traversals.
  RATIONALE: Keeps the parser responsive for common scripting scenarios.

- NAME: Backward‑compatible public contract (pre‑1.0)
  RULES:
    - Breaking changes to public commands/parameters/output MUST bump MAJOR (even pre‑1.0).
    - Deprecations SHOULD include warnings and migration notes inline.
  RATIONALE: Protects consumers and stabilizes early adoption.

NON_FUNCTIONAL PRIORITIES:
- Simplicity over feature breadth.
- Discoverable UX (`Get‑Help`, tab completion).
- Readability and maintainability.
- Cross‑platform parity.
- Clear error reporting.

GOVERNANCE:
- CONSTITUTION_VERSION: 0.1.0
- RATIFICATION_DATE: 2025‑09‑29
- LAST_AMENDED_DATE: 2025‑09‑29
- AMENDMENT_PROCEDURE:
    * PATCH for clarifications/wording.
    * MINOR for new principles or expanded guidance.
    * MAJOR for removals/redefinitions of principles or compatibility‑impacting changes.

ENFORCEMENT & PRECEDENCE:
- When rules conflict, precedence is: Security > Correctness > Compatibility > Performance > Convenience.
- `/analyze` MUST flag deviations; changes that violate this constitution MUST be explicitly authorized by a maintainer and recorded in CHANGELOG notes.