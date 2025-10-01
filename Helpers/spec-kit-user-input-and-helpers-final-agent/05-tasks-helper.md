/tasks-helper

We’re going to break your implementation plan into a clear, actionable task list. To prepare, think through the following:

1. **Setup Tasks**
   - What scaffolding is needed to start the project (folder structure, module manifests, configuration files, test framework setup)?

2. **Test Tasks**
   - For each public command or module component, what tests should be written first? Include unit tests, integration tests, and any edge cases. Mark tests that can run in parallel with `[P]`.

3. **Core Implementation Tasks**
   - Identify one task per major component: parser/tokenizer, node model, selector engine, each CLI command, etc.
   - Ensure each task is atomic and tied to a specific file or module.

4. **Integration and Polish Tasks**
   - List tasks for error handling, cross‑platform validation, parameter support (e.g., `‑First`, `‑Limit`), performance tuning, and completing comment‑based help.
   - Include packaging and final QA tasks. Mark those that can be parallelised `[P]`.

5. **Dependencies & Parallelism**
   - Note which tasks depend on others (tests before implementation, models before commands). Use sequential numbering and dependency notes.
   - Mark tasks that can be executed concurrently with `[P]` if they operate on separate files or modules.

Once you provide this structure, I’ll generate a numbered `tasks.md` grouped by phase, with parallelisable tasks flagged and dependency notes included. This list should be ready for an LLM to execute without additional clarification.