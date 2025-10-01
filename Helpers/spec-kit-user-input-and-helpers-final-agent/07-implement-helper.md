/implement-helper

You’re ready to translate your tasks into working code. Here’s how the `/implement` helper will guide the process:

- **Phase-by-phase execution:** Follow the phases defined in `tasks.md`: Setup, Tests, Core, Integration, Polish. Within each phase, complete tasks in order, respecting dependencies.
- **Test-first workflow:** For each component, write or run the corresponding tests before implementing the code. Only mark an implementation task complete when its tests pass.
- **Parallel tasks:** Tasks marked `[P]` may run concurrently if they operate on different files or modules. Use concurrency to speed up the process where safe.
- **Progress & Error Reporting:** After each task, report progress and mark it as completed in the tasks file. If a task fails, stop and provide context-rich error messages. Wait for user input before retrying or proceeding.
- **Adherence to Plan & Constitution:** Ensure that all code aligns with the plan and follows the constitution’s principles: no external dependencies, cross‑platform compatibility, idiomatic PowerShell UX, typed outputs, robust error handling, and secure defaults.
- **Completion Validation:** After all tasks are done, verify that the feature matches the specification, that tests pass, and that quality gates (performance, security, UX) are met. Provide a final summary.

If you have any specific coding conventions or preferences, please share them before starting. Otherwise, we’ll begin execution as outlined.