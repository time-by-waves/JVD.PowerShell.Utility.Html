When generating the `tasks.md` for JVD.PowerShell.Utility.Html, please ensure that each task is atomic, clearly scoped, and tied to a specific file or unit of work. Use numbered IDs (e.g., T001, T002) and group tasks into phases (Setup, Tests, Core, Integration, Polish). Indicate tasks that can run in parallel by appending `[P]` at the end of the task title.

Guidance for task generation:

1. **Setup tasks:** Initialise the project structure, create module manifest (`.psd1`) and module file (`.psm1`), set up linter configuration, and prepare test scaffolding. Include a task to scaffold comment‑based help templates for each command.

2. **Test tasks [P]:** For each public command and for the node model, write tests or Pester test scripts that validate expected behaviour. Create integration tests for the example scenarios and ensure selectors function correctly. Mark each of these tasks `[P]` where they do not share files.

3. **Core tasks:** One task per major component described in the plan: implement the HTML tokenizer and parser, build the node object model, implement each command (`ConvertFrom‑Html`, `Find‑Html`, `Get‑HtmlText`, `Get‑HtmlAttribute`, `ConvertTo‑Html`), and implement the selector engine.

4. **Integration tasks:** Add error handling and logging, cross‑platform test runs, and parameters like `‑First`/`‑All`. Include performance optimization tasks to constrain traversals using `‑Limit`.

5. **Polish tasks [P]:** Write unit tests for edge cases, ensure comment‑based help is complete and discoverable via `Get‑Help`, finalise module packaging, and update documentation placeholders if allowed by the constitution.

6. **Dependency ordering:** Setup tasks must precede all others. Test tasks should be written before their corresponding implementation tasks to support test‑driven development. Tasks affecting the same file or module must be sequential; tasks affecting separate files can run in parallel and should be marked `[P]`. Use dependency notes to indicate prerequisites explicitly.

The resulting tasks list should be immediately executable by the implementation agent without requiring additional context.