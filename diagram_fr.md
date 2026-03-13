```mermaid
flowchart LR

User((Utilisateur))

subgraph Host["Machine hôte"]
C1[Conteneur - Service Web]
C2[Conteneur - Service API]
C3[Conteneur - Base de données]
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

%% Liens en rouge
linkStyle 0 stroke:#ff0000,stroke-width:2px
linkStyle 1 stroke:#ff0000,stroke-width:2px,stroke-dasharray: 5 5
linkStyle 2 stroke:#ff0000,stroke-width:2px,stroke-dasharray: 5 5

```
