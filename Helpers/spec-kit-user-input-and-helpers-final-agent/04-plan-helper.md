/plan-helper

It’s time to design the technical implementation for your feature. I’ll help you capture the key architectural decisions. Answer the following questions:

1. **Technology Stack**
   - Which programming language(s) and runtimes will you use? Include versions if important.
   - Are you relying on any frameworks or libraries? If your constitution restricts external dependencies, state that explicitly.

2. **Architecture & Structure**
   - What are the main components or modules, and how will they interact? For example, will there be a parser module, a node model, a selector engine, and separate command functions?
   - If there’s a data model, sketch out the core entities and their relationships.
   - How will you expose functionality (CLI commands, API endpoints, library functions)?

3. **Non‑Functional Requirements**
   - How will you meet performance, security, and reliability goals? Mention strategies like linear algorithms, parameter limits, or error handling patterns.
   - How will you ensure cross‑platform parity and adherence to any environment constraints (e.g., no disk writes unless requested, offline operation)?

4. **Trade‑offs and Alternatives**
   - Are there notable alternatives you considered (e.g., using a third‑party parser vs. writing your own)? Why did you choose your approach?
   - Note any risks or unknowns that might affect implementation.

Your answers will be used to generate a high‑level `plan.md` that sets the direction for task generation. Keep responses at an architectural level—implementation details come later.