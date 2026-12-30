# Why the language selector cannot decide the law

A tenant can ask in Turkish about an apartment in Amsterdam. Translating the request into Turkish says nothing about where the property is. This is the design problem behind the following conceptual workflow.

```mermaid
flowchart LR
  D[Document versions] --> C[Compare passages]
  C --> J{Jurisdiction clear?}
  J -->|No| A[Ask for context]
  A --> J
  J -->|Yes| S[Check official source]
  S --> R[Draft for review]
  L[Preferred language] --> R
  R --> H[Human review and case tracking]
```

The language setting affects presentation. Jurisdiction constrains source selection. A source link still needs review for relevance, amendments and exceptions.

## A test worth keeping

Hold the location constant and switch the question from Turkish to English. The answer language should change while the jurisdiction stays fixed. Next keep the language and change the property location. Recheck the applicable source. If the location is missing, ask for it.

This describes a design and test scenario, not measured accuracy or a map of production infrastructure.
