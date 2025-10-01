PROJECT_NAME: JVD.PowerShell.Utility.Html
SUMMARY: A zero-dependency HTML parser for PowerShell, enabling simple DOM-style parsing, selection, and extraction across platforms.

DOMAIN: HTML parsing, query, and transformation in scripting environments

PRIMARY_USERS:
- System administrators and SRE/DevOps engineers working with HTML output in automation.
- PowerShell developers writing utilities that need structured HTML parsing.

PROBLEM_STATEMENT:
PowerShell lacks a lightweight, idiomatic, dependency‑free way to parse and query HTML. Existing approaches rely on .NET interop, regex hacks, or external modules. This tool fills the gap by providing a native experience consistent with PowerShell conventions.

GOALS:
- Parse HTML content into a lightweight, scriptable object model.
- Support node selection via simple CSS‑like selectors (tag, class, id, attribute presence).
- Extract text and attributes with predictable, typed output.
- Re‑emit HTML when needed, maintaining structure.
- Ensure usability across Windows, Linux, and macOS (PowerShell 7.4+).

SUCCESS_CRITERIA:
- Users can accomplish common HTML parsing tasks in fewer than five lines of script.
- Commands integrate cleanly with the PowerShell pipeline and `Get‑Help`.
- Output is stable and predictable for downstream tools.

CAPABILITIES:

- **ConvertFrom‑Html**
  - Input: string, file path, or URI.
  - Output: lightweight DOM‑like object graph.

- **Find‑Html**
  - Input: node set and selector string.
  - Behavior: supports tag, class, id, attribute selectors; `-First`, `-All`, and descendant queries.

- **Get‑HtmlText**
  - Input: node(s).
  - Output: normalized text content.

- **Get‑HtmlAttribute**
  - Input: node(s), attribute name.
  - Output: stable, typed values.

- **ConvertTo‑Html**
  - Input: node(s).
  - Output: serialized HTML string.

CONSTRAINTS:
- No external modules, CLIs, or libraries.
- Must run offline; network fetches only when explicitly passed a URI (honoring proxy and timeout settings).
- No disk writes unless the user directs output.
- No telemetry or analytics.

OUT_OF_SCOPE:
- JavaScript execution or dynamic DOM emulation.
- Full CSS/XPath engines or HTML5 compliance validation.
- Browser automation or scraping flows (login, forms, pagination).
- Visual rendering or styling concerns.

PRIORITIES:
- Simplicity over feature breadth.
- Predictable, idiomatic PowerShell UX (`Verb‑Noun` naming, `SupportsShouldProcess`, pipeline support).
- Cross‑platform parity.
- Maintainability and readability.

EXAMPLE_SCENARIOS:

1. **Extracting a download link**
   - A sysadmin fetches a release page, pipes it to `Find‑Html` for `.zip` links, and extracts `href` values.

2. **Processing an HTML report**
   - A DevOps engineer parses a local report with `ConvertFrom‑Html`, then uses `Get‑HtmlText` to pull out metrics.

3. **Round‑tripping markup**
   - A developer parses a snippet with `ConvertFrom‑Html`, modifies nodes, and re‑serializes with `ConvertTo‑Html`.