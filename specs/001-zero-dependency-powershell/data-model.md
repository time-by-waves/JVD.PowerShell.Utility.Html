# Data Model (Phase 1)

## Entities

### Document
- Properties: Children: Node[]
- Methods: Serialize()

### Node (abstract)
- Properties: Parent: Node?, Children: Node[]

### ElementNode : Node
- Properties: TagName: string, Attributes: hashtable, Children: Node[]

### TextNode : Node
- Properties: Text: string

### Selection/NodeSet
- Properties: Items: Node[] (ordered)
- Notes: Returned by Find-Html; supports further querying

## Constraints
- Deterministic typed outputs with OutputType on public cmdlets
- No mixed host/object output
- Cross-platform compatible
