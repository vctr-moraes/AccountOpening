# AccountOpening

## Diagrama de Classes
![[alt text](artifacts/class diagram.png "Diagrama de Classes")](https://raw.githubusercontent.com/vctr-moraes/AccountOpening/refs/heads/master/artifacts/class%20diagram.png)


## Relação entre as camadas
```mermaid
flowchart LR
    Consumer(["Consumidor da API"])

    subgraph Inbound["ENTRADA · AccountOpening.API"]
        direction TB
        Controller["ClientController<br/>HTTP / ASP.NET Core"]
    end

    subgraph Core["NÚCLEO · AccountOpening.Core"]
        direction TB
        DrivingPort(["Porta de entrada<br/>IUseCase&lt;TInput, TOutput&gt;"])
        UseCases["Casos de uso<br/>Cadastro e consulta"]
        DomainModel["Modelo de domínio<br/>Client · Account · Agency<br/>Address · ApplicationMetadata"]
        RepositoryPorts(["Portas de saída<br/>IClientRepository<br/>IAgencyRepository"])
    end

    subgraph Outbound["SAÍDA · AccountOpening.Infrastructure"]
        direction TB
        Repositories["Adaptadores de persistência<br/>ClientRepository · AgencyRepository"]
        DbContext["AccountOpeningDbContext<br/>Entity Framework Core"]
    end

    Database[("SQL Server")]

    Consumer -->|"HTTP / HTTPS"| Controller
    Controller -->|"invoca via IUseCase&lt;,&gt;"| UseCases
    UseCases -.->|"implementa"| DrivingPort
    UseCases -->|"coordena"| DomainModel
    UseCases -->|"depende dos contratos"| RepositoryPorts
    Repositories -.->|"implementam"| RepositoryPorts
    Repositories --> DbContext
    DbContext -->|"EF Core"| Database

    classDef actor fill:#fff,stroke:#596579,color:#17212f,stroke-width:1.5px
    classDef entry fill:#e7f5ee,stroke:#28734c,color:#173b2a,stroke-width:1.5px
    classDef port fill:#fff1cc,stroke:#9b6a00,color:#4b3500,stroke-width:2px
    classDef core fill:#eaf1fb,stroke:#365f91,color:#1e3554,stroke-width:1.5px
    classDef adapter fill:#fce9e5,stroke:#a54a3f,color:#51251f,stroke-width:1.5px
    classDef database fill:#edf0f3,stroke:#495563,color:#202a35,stroke-width:1.5px

    class Consumer actor
    class Controller entry
    class DrivingPort,RepositoryPorts port
    class UseCases,DomainModel core
    class Repositories,DbContext adapter
    class Database database

    style Inbound fill:#f5fbf7,stroke:#85b99b,stroke-width:1px
    style Core fill:#f7f9fd,stroke:#8fa8c9,stroke-width:1.5px
    style Outbound fill:#fff8f6,stroke:#d2a098,stroke-width:1px
```


## Estrutura de diretórios
```
AccountOpening/
├── AccountOpening.slnx
├── README.md
├── artifacts/
└── src/
    ├── AccountOpening.API/
    │   ├── Controllers/
    │   │   └── ClientController.cs
    │   ├── GraphQL/
    │   │   ├── Mutations/
    │   │   └── Queries/
    │   ├── Filters/
    │   ├── Middleware/
    │   ├── Dependencies/
    │   ├── Program.cs
    │   └── appsettings*.json
    │
    ├── AccountOpening.Core/
    │   ├── Application/
    │   │   ├── Common/
    │   │   ├── DTOs/
    │   │   │   ├── Request/
    │   │   │   └── Response/
    │   │   ├── Ports/
    │   │   │   ├── DrivingPorts/
    │   │   │   └── DrivenPorts/
    │   │   │       └── DTOs/
    │   │   └── UseCases/
    │   │       ├── GetClientByIdUseCase.cs
    │   │       ├── GetClientsUseCase.cs
    │   │       ├── RegisteringAddressUseCase.cs
    │   │       ├── RegisteringApplicationMetadataUseCase.cs
    │   │       ├── RegisteringClientContactsUseCase.cs
    │   │       ├── RegisteringClientUseCase.cs
    │   │       └── UseCase.cs
    │   └── Domain/
    │       ├── Common/
    │       ├── Entities/
    │       ├── Enums/
    │       ├── Events/
    │       ├── Exceptions/
    │       ├── Interfaces/
    │       │   └── Repositories/
    │       │       ├── IAgencyRepository.cs
    │       │       ├── IClientRepository.cs
    │       │       └── IRepository.cs
    │       ├── Services/
    │       └── ValueObjects/
    │
    └── AccountOpening.Infrastructure/
        ├── Container/
        │   └── DependencyInjection.cs
        ├── ExternalServices/
        ├── Messaging/
        │   ├── Consumers/
        │   └── Publishers/
        └── Persistence/
            ├── Data/
            │   ├── AccountOpeningDbContext.cs
            │   └── Configurations/
            ├── Migrations/
            └── Repositories/
                ├── AgencyRepository.cs
                └── ClientRepository.cs
    