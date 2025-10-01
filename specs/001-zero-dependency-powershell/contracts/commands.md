# Command Contracts (Phase 1)

## ConvertFrom-Html
- Input: `-String <string>` | `-Path <string>` | `-Uri <uri>` [ `-Encoding <string>` ]
- Output: `Document` (root node)
- Defaults:
  - URI failures: **terminating error** with clear message and fully-qualified error ID (override via `-ErrorAction`).
  - File encoding: detect **meta charset** if present, else **UTF-8**. `-Encoding` overrides when supplied.
- Notes: No external network unless `-Uri` is specified; honor system proxy/timeout settings.

## Find-Html
- Input: `-InputObject <Node|Node[]>` (pipeline), `-Selector <string>`, `[ -First <int> ]` `[ -All ]` `[ -Limit <int> ]`
- Behavior: Simple CSS-like subset — tag, `.class`, `#id`, `[attr]`, `[attr=value]` (case-sensitive), descendant queries.
- Scope (default): **descendant-or-self** per input node.
- Output: `Node[]` (ordered)

## Get-HtmlText
- Input: `-InputObject <Node|Node[]>`
- Output: `string[]`
- Normalization (default): **collapse whitespace and trim; ignore `<script>/<style>`**.

## Get-HtmlAttribute
- Input: `-InputObject <Node|Node[]>`, `-Name <string>`
- Output: typed value(s) | `$null` (deterministic when missing)

## ConvertTo-Html
- Input: `-InputObject <Node|Node[]>`
- Output: `string` (serialized HTML)
