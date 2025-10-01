# Research (Phase 0)

## Unknowns resolved from spec
- Attribute selectors MVP: presence [attr] and equals [attr=value] (case-sensitive).
- URI fetch failures: default terminating error; user can override with -ErrorAction.
- File encoding default: detect meta charset if present, else UTF-8.
- Selection scope default: descendant-or-self per input node.
- Text normalization default: collapse/trim; ignore script/style.

## Best practices references
- PowerShell cmdlet design: Verb-Noun naming, SupportsShouldProcess for mutating operations.
- Performance: Provide -First/-Limit to constrain traversals.
- Error design: Use terminating errors with fully-qualified error IDs.

## Decisions
- No dependencies: implement tokenizer/parser/serializer in PowerShell using .NET primitives only.
- Object model: PSObject/class with TagName, Attributes (hashtable), Children (list), Text.
- Selector engine: support tag, .class, #id, [attr], [attr=value], descendant queries.

## Alternatives considered
- Using HTML Agility Pack: Rejected (external dependency).
- Full CSS/XPath engine: Rejected for MVP; complexity/performance cost.
