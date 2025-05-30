# 3.1 Arquitetura do Backend

## Diagrama de Arquitetura

### Arquitetura Geral
```mermaid
graph TB
    %% External Systems
    subgraph EXT["External Systems"]
        ERP["ERP Systems<br/>(SAP, 3C, PPMS)"]
        B["Aplicação Frontend"]
        T["Plataforma EU TRACES"]
    end
    
    subgraph "Camada API"
        C["REST API"]
    end
    
    subgraph "Camada de Serviço"
        D["Serviços de Rastreabilidade"]
        E["Serviços de Autorização"]
        P["Produtores de Mensagens"]
    end
    
    subgraph "Processamento de Mensagens"
        Q["Message Broker"]
        W["Serviços Worker"]
    end
    
    subgraph "Camada de Repositório"
        F["Repositórios de Entidades"]
        G["Repositórios de Consultas Personalizadas"]
        M["Repositórios de Mensagens"]
        R["Repositórios de Integração TRACES"]
    end
    
    subgraph "Camada de Dados"
        H[(Base de Dados MySQL)]
        I[(Cache Redis)]
    end
    
    ERP -->|"APIs de Integração / Operações de Escrita"| C
    B -->|"Operações de Leitura"| C
    C --> D
    D --> E
    D --> P
    D --> R
    P -->|"Produzir Eventos"| Q
    Q -->|"Consumir Eventos"| W
    W --> R
    W --> F
    W --> G
    D --> F
    D --> G
    R <-->|"Integração SOAP"| T
    F --> H
    G --> H
    M --> H
    D <-->|Operações de Cache| I
```

### Camada de Serviços
```mermaid
graph TB
    %% External Systems
    subgraph EXT["External Systems"]
        ERP["ERP Systems<br/>(SAP, 3C, PPMS)"]
        TRACES["TRACES NT<br/>(EU System)"]
    end

    %% Authentication
    KC["Keycloak<br/>Auth Service"]

    %% Core Services
    subgraph CORE["Core Services"]
        IRS["IRS<br/>Reference Manager<br/>(Orchestrator)"]
        DDSMS["DDSMS<br/>DDS Manager"]
        TSWS["TSWS<br/>TRACES Worker"]
        UDS["UDS<br/>Document Manager"]
        TES["TES<br/>Event Logger"]
    end

    %% Infrastructure
    KAFKA["Kafka<br/>Message Broker"]
    DB["Microsoft SQL Server<br/>Database"]

    %% Connections
    ERP --> KC
    KC -.-> ERP
    
    ERP --> IRS
    IRS <--> DDSMS
    IRS <--> UDS
    IRS --> TES
    
    DDSMS <--> KAFKA
    KAFKA <--> TSWS
    TSWS <--> TRACES
    
    DDSMS --> TES
    UDS --> TES
    TSWS --> TES
    
    IRS --> DB
    DDSMS --> DB
    TSWS --> DB
    UDS --> DB
    TES --> DB

    %% Styling
    classDef external fill:#ffcccc,stroke:#ff0000,stroke-width:2px
    classDef auth fill:#ccffcc,stroke:#00cc00,stroke-width:2px
    classDef core fill:#cceeff,stroke:#0066cc,stroke-width:2px
    classDef infra fill:#f0f0f0,stroke:#666666,stroke-width:2px

    class ERP,TRACES external
    class KC auth
    class IRS,DDSMS,TSWS,UDS,TES core
    class KAFKA,DB infra
```

## Padrões Arquiteturais e Princípios de Design

A arquitetura do backend segue uma abordagem em camadas, promovendo a separação de responsabilidades, modularidade e escalabilidade. Os principais padrões e princípios de design incluem:

### Camadas da Arquitetura

- **Camada API**: Expõe endpoints REST para operações de rastreabilidade, gerencia formatação e validação de pedidos/respostas, e encaminha pedidos para os serviços apropriados. Retorna referências internas imediatamente com acompanhamento do estado do pedido.

- **Camada de Serviço**: Implementa a lógica de negócio para operações de rastreabilidade, gerencia transações e consistência de dados. Atua como produtor de mensagens para processamento assíncrono no TRACES e implementa estratégias de cache utilizando Redis. Cria e retorna referências internas imediatamente e pode aceder aos repositórios de integração TRACES quando necessário.

- **Camada de Processamento de Mensagens**: Fornece entrega fiável de mensagens via Kafka, desacoplando o tempo de submissão do processamento TRACES. Permite capacidades de reprocessamento para operações falhadas, escala independentemente com base na necessidade de processamento, mantém o estado da operação para polling pelo cliente e processa operações TRACES assíncronas.

- **Camada de Repositório**: Fornece abstrações de acesso a dados para as entidades, implementa consultas especializadas para percorrer o grafo de lineage e mantém limites de transação. Otimiza padrões de acesso a dados para operações comuns e inclui repositórios de integração TRACES (partilhados pela camada de serviço e workers), além de repositórios de persistência de mensagens.

- **Camada de Dados**: Utiliza uma Base de Dados MySQL para armazenamento persistente e Redis para cache de consultas frequentes. Kafka é usado para entrega e processamento de mensagens.

### Padrões de Acesso a Dados

A camada de acesso a dados foi desenhada para garantir um acesso eficiente, seguro e desacoplado à base de dados, assegurando a integridade e consistência das operações. A abordagem adotada combina padrões bem definidos, uso de ORM (Object-Relational Mapping) e técnicas de otimização de queries.

- **Padrão Repository**: Promove a separação entre lógica de negócio e persistência. Em alguns casos específicos, o padrão DAO (Data Access Object) é utilizado para maior controlo sobre queries complexas. Os repositórios encapsulam o acesso a entidades da base de dados e oferecem uma interface clara e reutilizável.

- **Estratégia de Mapeamento Objeto-Relacional (ORM)**: A aplicação utiliza uma camada de ORM para mapear entidades Java para tabelas da base de dados de forma transparente. As entidades são modeladas com anotações declarativas que especificam as relações e restrições. Utilização de DTOs (Data Transfer Objects) e mapeadores para separar a camada de persistência da camada de apresentação/API. Evita-se o carregamento excessivo de dados com o uso consciente de fetch types (lazy vs eager).

- **Técnicas de Otimização de Queries**: Escrita de queries nativas ou personalizadas nos repositórios quando as operações exigem maior eficiência ou complexidade. Utilização de projeções parciais, análise e melhoria de planos de execução, utilização adequada de índices e paginação de resultados.

- **Gestão de Transações**: Utilização de anotações declarativas (@Transactional) para definir os limites das transações nos métodos de serviço. Separação clara entre métodos de leitura (transações read-only) e métodos de escrita (commit/rollback). As transações são propagadas de forma controlada, e em cenários críticos, são definidos comportamentos específicos para rollback de exceções.

## Interações entre Componentes

As interações entre os componentes do backend e com sistemas externos são cruciais para o funcionamento da solução. Estas interações seguem padrões bem definidos para garantir segurança, fiabilidade e escalabilidade.

### Pontos de Integração

- **Integração com o Frontend**: A comunicação entre o frontend (React) e o backend é realizada exclusivamente via APIs RESTful, utilizando Axios para chamadas HTTP. A autenticação do utilizador é feita através de OpenID Connect (OIDC) com o Authorization Code Flow com PKCE, gerido via Keycloak, que autentica contra o diretório LDAP empresarial. O Access Token (JWT) é incluído em todas as chamadas ao backend para autenticação e autorização.

- **Integração com Sistemas Externos**:
  - **API TRACES (Comissão Europeia)**: A integração com a API TRACES é assíncrona e permite cumprir os requisitos regulamentares da EUDR. A autenticação é feita via Access Token JWT obtido através do Client Credentials Flow do OAuth 2.0. Mensagens são estruturadas em XML/JSON e validadas por esquemas XSD. Uma biblioteca interna partilhada encapsula a gestão de autenticação, envio/validação de mensagens, tratamento de erros e logging.
  - **Keycloak + LDAP**: O backend integra-se com o Keycloak para autenticar utilizadores e serviços contra um diretório LDAP corporativo. Utilizadores humanos autenticam-se via OIDC, enquanto serviços M2M utilizam Client ID/Secret para obter Access Tokens JWT. Os tokens são validados pelo backend através de middleware no Spring Security.
  - **Sistemas ERP**: Sistemas de ERP comunicam com a API de Rastreabilidade utilizando o modelo Client Credentials Flow do OAuth 2.0, com autenticação via Keycloak e LDAP.
  - **Apache Kafka**: Utilizado como plataforma de mensageria distribuída para suportar integrações assíncronas e com elevado desacoplamento. Permite comunicação assíncrona entre microserviços, garantindo tolerância a falhas e reprocessamento. Mensagens persistidas em tópicos garantem rastreabilidade e fiabilidade.

### Padrões de Fluxo de Dados

- **Fluxo de Criação de Referência Assíncrona**: Este fluxo é utilizado para operações que envolvem a plataforma TRACES, onde a referência interna é criada imediatamente e a integração com o TRACES ocorre de forma assíncrona.

```mermaid
sequenceDiagram
    participant ERP as Sistema ERP
    participant API as Camada API
    participant SVC as Camada de Serviço
    participant MSG as Message Broker
    participant WRK as Serviço Worker
    participant REPO as Repositório TRACES
    participant TRACES as Plataforma EU TRACES
    participant DB as Base de Dados MySQL
    
    ERP->>API: Submeter Criação de Referência
    API->>SVC: Processar Pedido
    SVC->>DB: Criar DDS & Referência Interna (estado SUBMITTED)
    SVC->>MSG: Produzir Evento de Submissão DDS
    SVC->>API: Retornar ID de Referência Interna + ID de Pedido
    API->>ERP: Retornar Resposta com Referência Interna
    
    MSG->>WRK: Consumir Evento
    WRK->>REPO: Processar Integração TRACES
    REPO->>TRACES: SOAP: submitDds
    TRACES->>REPO: Retornar RN/VN
    REPO->>WRK: Retornar Resultado
    WRK->>DB: Atualizar DDS com RN/VN e Estado (AVAILABLE)
    
    Note over ERP,DB: Cliente pode fazer polling do estado
    ERP->>API: Polling do Estado (por ID de Referência ou ID de Pedido)
    API->>SVC: Obter Estado da Operação
    SVC->>DB: Consultar Estado
    DB->>SVC: Retornar Estado Atual
    SVC->>API: Retornar Estado com RN/VN se AVAILABLE
    API->>ERP: Retornar Resposta de Estado
```

- **Fluxo de Operação TRACES Iniciada pelo Serviço**: Embora a camada de serviço possa realizar operações TRACES diretas usando os repositórios partilhados, todas as operações expostas para o cliente ainda seguem o padrão assíncrono com a criação imediata de referência internas.

```mermaid
sequenceDiagram
    participant SVC as Camada de Serviço
    participant REPO as Repositório TRACES
    participant TRACES as Plataforma EU TRACES
    participant DB as Base de Dados MySQL
    
    SVC->>REPO: Integração TRACES Direta
    REPO->>TRACES: Operação SOAP
    TRACES->>REPO: Retornar Resultado
    REPO->>SVC: Retornar Resposta
    SVC->>DB: Atualizar Entidades
```

- **Fluxo de Pesquisa de Lineage**: Este fluxo permite a visualização da cadeia de custódia e rastreabilidade dos produtos.

```mermaid
erDiagram
    due_diligence_stmt {
        uuid dds_id PK
        varchar dds_identifier
        varchar reference_number
        varchar verification_number
        varchar status
        varchar issuer
        varchar activity_type
        date statement_date
        varchar operator_name
        varchar operator_vat
        timestamptz created_at
        varchar created_by
    }
    
    reference {
        uuid ref_id PK
        uuid dds_id FK
        char ref_type
        varchar status
        timestamptz created_at
    }
    
    ref_lineage {
        uuid child_ref_id PK,FK
        uuid parent_ref_id PK,FK
        timestamptz created_at
    }
    
    doc_reference_link {
        varchar system_code PK
        varchar doc_id PK
        uuid ref_id PK,FK
        timestamptz created_at
    }
    
    site_reference_balance {
        varchar site_code PK
        uuid ref_id PK,FK
        varchar commodity_type
        numeric qty_on_hand
        varchar uom
        timestamptz last_txn_ts
    }
    
    integration_request {
        uuid request_id PK
        varchar request_type
        varchar operation_type
        varchar status
        int retry_count
        text payload
        text error_details
        uuid correlation_id
        timestamptz created_at
        timestamptz updated_at
        timestamptz completed_at
    }
    
    entity_request_link {
        uuid request_id PK,FK
        uuid entity_id PK
        varchar entity_type
        timestamptz created_at
    }
    
    due_diligence_stmt ||--o{ reference : "owns"
    reference ||--o{ ref_lineage : "is_parent_of"
    reference ||--o{ ref_lineage : "is_child_of"
    reference ||--o{ doc_reference_link : "is_referenced_by"
    reference ||--o{ site_reference_balance : "has_balance_at"
    integration_request ||--o{ entity_request_link : "relates_to"
    due_diligence_stmt ||--o{ entity_request_link : "referenced_by"
    reference ||--o{ entity_request_link : "referenced_by"
```

Este modelo forma uma estrutura de _directed acyclic graph_ (DAG) através da tabela `ref_lineage`, com referências internas utilizáveis imediatamente, permitindo a travessia ascendente e descendente, reconstrução completa do caminho de _lineage_ e validação de balanço de massa ao longo da cadeia de abastecimento.