/analyze-helper

Before coding begins, we need to ensure alignment across your specification, plan, and tasks. Here’s what the `/analyze` command will do:

- Read `spec.md` for context, functional and non‑functional requirements, user stories, and edge cases.
- Read `plan.md` for architecture, data model choices, and technical constraints.
- Read `tasks.md` for the full task list, phases, dependencies, and parallel markers.
- Cross‑check that each requirement has at least one associated task and vice versa.
- Detect duplication, ambiguity, underspecification, terminology drift, and constitution violations.
- Classify findings by severity (Critical, High, Medium, Low) and propose recommendations.
- Summarise coverage and metrics (total requirements, tasks, coverage %, ambiguity count, etc.).

You don’t need to provide input unless you want to highlight a specific area of concern. Once the report is generated, you’ll be asked whether you’d like concrete remediation suggestions. Remember: this command doesn’t edit files—it just produces a report.