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

%% Styles
style User fill:#ffffff,stroke:#000000,color:#000000,stroke-width:2px
style C1 fill:#ffffff,stroke:#000000,color:#000000,stroke-width:2px
style C2 fill:#ffffff,stroke:#000000,color:#000000,stroke-width:2px
style C3 fill:#ffffff,stroke:#000000,color:#000000,stroke-width:2px
style Host fill:#ffffff,stroke:#000000,color:#000000,stroke-width:2px

%% Red arrows
linkStyle 0 stroke:#ff0000,stroke-width:2px
linkStyle 1 stroke:#ff0000,stroke-width:2px,stroke-dasharray: 5 5
linkStyle 2 stroke:#ff0000,stroke-width:2px,stroke-dasharray: 5 5
```
