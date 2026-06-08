# PIDP Workflow Diagrams

This document provides visual representations of the PIDP workflows using Mermaid diagrams.

## Workflow Comparison (Side by Side)

```mermaid
%%{init: {'theme': 'neutral', 'flowchart': {'curve': 'basis'}}}%%
flowchart TD
    subgraph "Application Workflow"
        direction TB
        A_Start([Start]) --> A_Validation[Validation]
        A_Start --> A_BridgeCrew[BridgeCrew]
        
        A_Validation --> A_Build[Build]
        A_Validation --> A_IntegrationTest[IntegrationTest]
        
        A_Build --> A_Push[Push]
        A_IntegrationTest --> A_Push
        A_BridgeCrew --> A_Push
        A_DependencyGraph[DependencyGraph] --> A_Push
        A_Validation --> A_Push
        
        style A_Validation fill:#f9f,stroke:#333,stroke-width:2px
        style A_Build fill:#f9f,stroke:#333,stroke-width:2px
        style A_IntegrationTest fill:#f9f,stroke:#333,stroke-width:2px
        style A_Push fill:#f9f,stroke:#333,stroke-width:2px
    end
    
    subgraph "JVM Library Gradle Workflow"
        direction TB
        L_Start([Start]) --> L_Validation[Validation]
        
        L_Validation --> L_Build[Build]
        
        L_Build --> L_Publish[Publish]
        L_DependencyGraph[DependencyGraph] --> L_Publish
        L_Validation --> L_Publish
        
        style L_Validation fill:#bbf,stroke:#333,stroke-width:2px
        style L_Build fill:#bbf,stroke:#333,stroke-width:2px
        style L_Publish fill:#bbf,stroke:#333,stroke-width:2px
    end
```

## Detailed Workflow Diagrams

### Build Kotlin Application Workflow

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    A[Start] --> B[Validation]
    A --> C[BridgeCrew]
    
    B --> D[Build]
    B --> E[IntegrationTest]
    
    D --> F[Push]
    E --> F
    C --> F
    G[DependencyGraph] --> F
    B --> F
    
    subgraph "Validation"
        B1[Checkout Repo] --> B2[PIDP Validate Action]
        B2 --> B3[Extract service-name, namespace, version]
    end
    
    subgraph "Build"
        D1[Checkout Repo] --> D2[Setup Java]
        D2 --> D3[Setup Gradle]
        D3 --> D4[Setup Docker Buildx]
        D4 --> D5[Build Application]
        D5 --> D6[SonarQube Scan]
        D6 --> D7[Build Docker Image]
        D7 --> D8[Scan Image]
        D8 --> D9[Upload Docker Image]
    end
    
    subgraph "Push"
        F1[Checkout Repo] --> F2[Configure AWS Credentials]
        F2 --> F3[Download Docker Image]
        F3 --> F4[Load Image]
        F4 --> F5[Authenticate to ECR]
        F5 --> F6[Push Image to ECR]
    end
    
    classDef main fill:#f9f,stroke:#333,stroke-width:2px;
    class B,D,E,F main;
```

### Build JVM Library Gradle Workflow

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart TD
    A[Start] --> B[Validation]
    
    B --> D[Build]
    
    D --> P[Publish]
    G[DependencyGraph] --> P
    B --> P
    
    subgraph "Validation"
        B1[Checkout Repo] --> B2[Parse PIDP YAML]
        B2 --> B3[Extract library-group, artifact-id]
    end
    
    subgraph "Build"
        D1[Checkout Repo] --> D2[Generate Version]
        D2 --> D3[Setup Java]
        D3 --> D4[Setup Gradle]
        D4 --> D5[Build Library]
        D5 --> D6[SonarQube Scan]
    end
    
    subgraph "Publish"
        P1[Checkout Repo] --> P2[Setup Java]
        P2 --> P3[Setup Gradle]
        P3 --> P4[Publish to Artifactory]
        P4 --> P5[Create GitHub Release]
    end
    
    classDef main fill:#bbf,stroke:#333,stroke-width:2px;
    class B,D,P main;
```

## Key Differences Between Workflows

```mermaid
%%{init: {'theme': 'neutral'}}%%
flowchart LR
    subgraph "Application Workflow"
        A1[Validation] --> A2[version from pidp.yaml]
        A3[Build] --> A4[Docker Image]
        A5[Push] --> A6[ECR Repository]
    end
    
    subgraph "JVM Library Gradle Workflow"
        L1[Build] --> L2[version from version.txt + git tags]
        L3[Build] --> L4[JAR Artifact]
        L5[Publish] --> L6[Artifactory + GitHub Release]
    end
    
    classDef app fill:#f9f,stroke:#333,stroke-width:1px;
    classDef lib fill:#bbf,stroke:#333,stroke-width:1px;
    class A1,A2,A3,A4,A5,A6 app;
    class L1,L2,L3,L4,L5,L6 lib;
```
