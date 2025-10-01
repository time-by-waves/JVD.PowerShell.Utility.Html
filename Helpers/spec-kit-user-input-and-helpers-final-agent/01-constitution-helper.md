/constitution-helper

Let’s work together to draft a project constitution. I’ll ask you structured questions one by one; answer in plain language and don’t worry about the final formatting—I’ll assemble a clean `/constitution` input at the end.

**Step 1 – Basics**
- What’s the project name?
- Provide a one‑sentence summary.
- Who are the primary users (roles, personas)?
- What domain or problem space does it address?

**Step 2 – Context & Constraints**
- List supported platforms or environments.
- Specify required language/runtime versions (e.g., PowerShell 7.4 LTS).
- State whether external dependencies are allowed. If not, clarify permissible built‑ins.
- Describe the security sensitivity (low/medium/high).
- Define the versioning scheme (SemVer, CalVer, etc.).
- Note any environmental limits (e.g., no network calls, no disk writes, no telemetry).

**Step 3 – Principles (aim for 5–10)**
For each principle:
- Name it succinctly.
- Write 1–3 rules using MUST/SHOULD/MAY language.
- Add a brief rationale (why this principle exists).

Common themes include dependencies, cross‑platform compatibility, user experience conventions, deterministic output, error handling, security posture, performance expectations, and backward compatibility.

**Step 4 – Non‑Functional Priorities**
- Outside of core features, what values matter most (simplicity, readability, maintainability, discoverability, parity, error reporting)?

**Step 5 – Exclusions (optional)**
- Are there sections or concerns you explicitly want to leave out of the constitution (e.g., documentation, packaging, telemetry)?

**Step 6 – Governance**
- What is the constitution version (start with 0.1.0)?
- Set the ratification date.
- Define the amendment procedure (PATCH for clarifications, MINOR for new principles, MAJOR for breaking changes).

**Step 7 – Enforcement & Precedence**
- Define how to resolve conflicts (e.g., Security > Correctness > Compatibility > Performance > Convenience).
- Describe how deviations are flagged (e.g., via `/analyze`) and how changes are authorised.

Once you’ve answered these questions, I’ll compile a structured constitution with clear sections: context, principles, priorities, exclusions, governance, and enforcement.