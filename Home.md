---
aliases:
  - Architecture
chapter: Backend Documentation
title: 3.1 Arquitetura
---

Este documento detalha a arquitetura do backend, cobrindo os seguintes aspetos:

*   **Diagrama de Arquitetura**: Representação visual da estrutura geral e da camada de serviços.
*   **Padrões Arquiteturais e Princípios de Design**: Descrição dos padrões e princípios que guiam o desenvolvimento do backend.
*   **Interações entre Componentes**: Documentação das interações entre os diversos componentes do sistema.
*   **Estrutura de Pastas do Backend**: Visão geral da organização dos diretórios e microsserviços.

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

## Estrutura de Pastas do Backend

A estrutura de pastas do backend reflete uma arquitetura baseada em microsserviços e bibliotecas partilhadas. Cada pasta de nível superior no diretório raiz do projeto representa um componente distinto do sistema backend.

Com base na estrutura visualizada, os principais diretórios incluem:

*   `dds-management-service`: Serviço responsável pela gestão de DDS (Due Diligence Statements).
*   `internal-reference-service`: Serviço para gestão de referências internas.
*   `library-common`: Biblioteca com código comum partilhado entre os serviços.
*   `library-domain`: Biblioteca contendo modelos de domínio partilhados.
*   `library-traces-client`: Cliente para interação com a API TRACES.
*   `traceability-event-service`: Serviço para processamento de eventos de rastreabilidade.
*   `traces-submission-worker-service`: Serviço worker para submissão de dados ao TRACES.
*   `upstream-document-service`: Serviço relacionado com documentos a montante.

Esta organização facilita a modularidade, o desenvolvimento independente e a escalabilidade dos diferentes componentes do backend.