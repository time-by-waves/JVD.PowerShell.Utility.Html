Target tech stack and architecture for JVD.PowerShell.Utility.Html:

- **Language & Platform:** Pure PowerShell module targeting PowerShell 7.4 LTS and later. Use only .NET runtime and built‑in PowerShell features; no external dependencies. Development can occur on 7.5 RC as long as compatibility with 7.4 LTS is maintained.

- **Parser Design:** Implement a lightweight HTML parser in PowerShell without third‑party libraries. Represent each HTML element as a custom `PSObject` (or class) with properties `TagName`, `Attributes` (hashtable), `Children` (list of node objects), and `Text`. Build a simple tokenizer and parser capable of handling typical HTML structures encountered in automation scripts.

- **Command Architecture:** Expose public commands matching the specification: `ConvertFrom‑Html`, `Find‑Html`, `Get‑HtmlText`, `Get‑HtmlAttribute`, and `ConvertTo‑Html`. Each command should follow Verb‑Noun naming conventions, support pipeline input where natural, and emit stable, typed outputs with declared `OutputType` attributes. Commands that mutate state must implement `SupportsShouldProcess` to respect `‑WhatIf`/`‑Confirm` semantics.

- **Selector Engine:** For `Find‑Html`, implement a simple CSS‑like selector engine supporting tag selectors (`div`), ID selectors (`#id`), class selectors (`.class`), attribute presence selectors (`[attr]`), and basic descendant queries (e.g., `div .item`). The engine should operate on the node model and return matching nodes.

- **Non‑Functional Considerations:**
  - Cross‑platform parity: ensure no Windows‑specific APIs are used; test on Windows, Linux, and macOS.
  - Performance: Favor linear time algorithms and provide parameters like `‑First`/`‑Limit` to constrain expensive traversals.
  - Error handling: Use terminating errors for unrecoverable conditions with clear, fully qualified error IDs.
  - Security: Avoid echoing secrets; do not evaluate arbitrary HTML content beyond parsing and selection.
  - UX: Provide idiomatic cmdlet help via comment‑based help and ensure objects work naturally in the pipeline.

- **Trade‑offs & Alternatives:** Because no dependencies are allowed, we cannot rely on existing libraries like HTML Agility Pack. We trade off complete HTML5 compliance for simplicity and a smaller footprint. The parser should handle well‑formed and common real‑world HTML but may not support every edge case. Consider adding fallback parsing rules for malformed HTML common in automation contexts.