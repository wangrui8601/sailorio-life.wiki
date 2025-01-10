---
config:
  layout: sfsd
  look: handDrawn
  theme: white
---
flowchart TB
  A[Start] --> B{Decision}
  B -->|Yes| C[Continue]
  B -->|No| D[Stop]