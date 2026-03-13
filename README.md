```mermaid
flowchart LR

User((User))

subgraph Host["Host Machine"]
C1[Container - Web Service]
C2[Container - API Service]
C3[Container - Database]
end

User --> C1

C1 -.-> C2
C2 -.-> C3
```
