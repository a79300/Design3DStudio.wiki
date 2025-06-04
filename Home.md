---
aliases:
   - Service Layer
chapter: Backend Documentation
title: 3.8 Camada de Serviços
---

A Camada de Serviços é responsável por encapsular a lógica de negócio da solução de rastreabilidade, atuando como ponte entre os controladores de API e as integrações com sistemas externos ou persistência de dados. Cada serviço aplica boas práticas de design, garantindo **reutilização, testabilidade e separação de responsabilidades**.

A arquitetura organiza os serviços de forma modular e orientada a responsabilidades, com uso extensivo de eventos de negócio e comunicação assíncrona entre componentes.

---

## Arquitetura da Camada de Serviços

Cada serviço implementa funcionalidades específicas com foco coeso e atua como orquestrador (IRS) ou processador especializado (DDSMS, TSWS).

### Padrões de Design

* **Service-Oriented Design** – Serviços organizados por responsabilidades de negócio.
* **Transaction Script** – Métodos de serviço encapsulam fluxos completos de negócio.
* **DTOs (Data Transfer Objects)** – Utilizados para isolamento e validação de entrada/saída.
* **Event Logging (TES)** – Eventos emitidos para garantir rastreabilidade.
* **Orquestração vs. Coreografia** – A IRS orquestra, enquanto DDSMS e TSWS atuam de forma assíncrona e desacoplada.

### Diagrama de Componentes

O diagrama abaixo ilustra a organização e as interações entre os serviços e sistemas externos:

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
````

---

## Principais Serviços e Responsabilidades

| Serviço                              | Responsabilidades                                                                                                               |
| ------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| **IRS – Internal Reference Service** | Orquestra derivações, transferências e movimentações de referências internas. Garante integridade de dados e regras de negócio. |
| **DDSMS – DDS Management Service**   | Criação, persistência e gestão de submissões DDS. Coordena envios via Kafka para o TRACES Worker.                               |
| **TSWS – TRACES Submission Worker**  | Consumidor Kafka que realiza chamadas SOAP ao TRACES NT, lida com confirmações e envia atualizações de estado.                  |
| **UDS – Document Service**           | Associado a documentos (PDFs, certificados, etc.) relevantes aos fluxos de rastreabilidade.                                     |
| **TES – Traceability Event Service** | Registra eventos de negócio com granularidade e estrutura para fins de auditoria e observabilidade.                             |

---

## Interações e Fluxos de Serviço

O diagrama de sequência abaixo representa o fluxo completo de um cenário de transferência intercompany com DDS e integração ao TRACES:

```mermaid
sequenceDiagram
    participant SAP as SAP MM<br/>(M2M Client)
    participant KC as Keycloak<br/>(Auth)
    participant IRS as Internal Reference<br/>Service (IRS)
    participant TES as Traceability Event<br/>Service (TES)
    participant DDSMS as DDS & TRACES<br/>Management Service
    participant KAFKA as Kafka<br/>(Message Broker)
    participant TSWS as TRACES Submission<br/>Worker Service
    participant TRACES as TRACES NT<br/>(External System)

    Note over SAP, TRACES: Inter-company Transfer: NPF Pallet → TNC Ownership
    Note over SAP, TRACES: Original: irs-uuid-pallet-npf-001 → New: irs-uuid-pallet-tnc-002

    rect rgb(240, 248, 255)
        SAP->>KC: OAuth 2.0<br/>(JWT)
        KC-->>SAP: JWT Token
    end

    rect rgb(248, 255, 248)
        SAP->>+IRS: Derive Reference<br/>(SALE_INTERCOMPANY)
        IRS->>TES: Log INIT Event
    end

    rect rgb(255, 248, 240)
        IRS->>IRS: Processa derivação,<br/>atualiza referências, cria transações
    end

    rect rgb(255, 240, 255)
        IRS->>+DDSMS: Solicita DDS para nova referência
        DDSMS->>TES: DDS_REQUEST_RECEIVED
        DDSMS->>KAFKA: Enfileira Task
        DDSMS->>TES: DDS_TASK_QUEUED
        DDSMS-->>-IRS: Status inicial
    end

    rect rgb(248, 255, 248)
        IRS->>TES: Log DDS Requested
        IRS-->>-SAP: Referência derivada retornada
    end

    rect rgb(240, 255, 240)
        KAFKA->>+TSWS: Task DDS
        TSWS->>+TRACES: submitDds (SOAP)
        TRACES-->>-TSWS: DDS Identifier
        TSWS->>KAFKA: Result (Success)
    end

    rect rgb(255, 248, 240)
        KAFKA->>+DDSMS: Resultado
        DDSMS->>TES: DDS_SUBMITTED_TO_TRACES
    end

    rect rgb(255, 255, 240)
        SAP->>IRS: Poll status EUDR
        IRS->>DDSMS: Poll status EUDR
        DDSMS-->>IRS: EUDR RN (se disponível)
        IRS-->>SAP: EUDR RN
    end

    rect rgb(248, 248, 255)
        TSWS->>TRACES: Poll final
        TRACES-->>TSWS: EUDR RN final
        TSWS->>KAFKA: Status Final
        KAFKA->>DDSMS: Status Final
    end
```

---

## Gestão de Transações

### Níveis de Garantia de Consistência

1. **Transações Atômicas**

   * Aplicadas na IRS, DDSMS e UDS.
   * Utilização do mecanismo nativo de transações do SQL Server para persistência.

2. **Processamento Assíncrono**

   * DDSMS e TSWS interagem via Kafka, garantindo resiliência e desacoplamento.
   * DDSMS trata idempotência e reprocessamento em caso de falha.

3. **Eventual Consistency**

   * A consistência entre o estado interno e o TRACES NT é eventual e controlada via polling e callbacks do TSWS.

4. **Event Logging**

   * TES atua como trilha de auditoria e base para debugging de fluxos.