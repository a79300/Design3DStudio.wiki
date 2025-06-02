---

aliases:
  - Architecture
chapter: Backend Documentation
title: 3.1 Arquitetura

---

Este subcapítulo descreve a arquitetura do backend da Solução de Rastreabilidade, proporcionando uma visão clara da estrutura do sistema, dos padrões arquiteturais aplicados e das principais interações entre os seus componentes. Destina-se a membros da equipa que pretendem compreender o desenho técnico subjacente à solução.

---

## Diagrama de Arquitetura

A arquitetura segue uma abordagem em camadas, com separação clara de responsabilidades e integração com mecanismos de cache e comunicação assíncrona. O diagrama seguinte fornece uma representação de alto nível da estrutura do backend:

```mermaid
graph TB
    subgraph EXT["Sistemas Externos e Frontend"]
        ERP["Sistemas Terceiros<br/>(ex: SAP, plataformas externas)"]
        Frontend["Aplicação de Frontend"]
    end

    subgraph "Camada de API"
        API["REST API"]
    end

    subgraph "Camada de Serviço"
        Servicos["Serviços de Negócio"]
        Produtores["Produtores de Eventos"]
    end

    subgraph "Mensageria e Processamento"
        Broker["Message Broker"]
        Worker1["Worker: Integrações"]
        Worker2["Worker: Persistência"]
        Worker3["Worker: Consultas"]
        Worker4["Worker: Registos e Auditoria"]
    end

    subgraph "Camada de Repositório"
        Repos["Repositórios<br/>(Entidades, Integração, Consultas)"]
    end

    subgraph "Camada de Dados"
        DB[(Base de Dados Relacional)]
        Cache[(Cache Redis / In-Memory)]
    end

    ERP -->|"Operações de Escrita"| API
    Frontend -->|"Consultas e Submissões"| API
    API --> Servicos
    Servicos --> Repos
    Servicos --> Cache
    Servicos --> Produtores
    Produtores --> Broker
    Broker --> Worker1
    Broker --> Worker2
    Broker --> Worker3
    Broker --> Worker4
    Worker1 --> Repos
    Worker2 --> Repos
    Worker3 --> Repos
    Worker4 --> Repos
    Repos --> DB
    Servicos <-->|Operações de Leitura/Escrita em Cache| Cache
```

---

## Padrões Arquiteturais e Princípios de Design

A solução implementa uma arquitetura modular e escalável, baseada nos seguintes princípios:

### Organização em Camadas

* **Camada de API**: Responsável por expor endpoints REST, tratar validações e encaminhar as requisições para os serviços internos.
* **Camada de Serviço**: Contém a lógica de negócio principal, gere transações e integrações, e coordena o acesso a repositórios e cache.
* **Camada de Mensageria**: Utiliza um broker (como Kafka) para publicar e consumir mensagens, permitindo processamento assíncrono e tolerância a falhas.
* **Camada de Repositório**: Fornece uma interface consistente para acesso a dados, aplicando padrões como Repository e, quando necessário, DAO.
* **Camada de Dados**: Responsável pela persistência de longo prazo (base de dados relacional) e armazenamento temporário ou frequente (Redis).

### Princípios e Padrões Aplicados

* **Separação de Responsabilidades**: Cada componente possui um papel claro, facilitando testes, manutenção e escalabilidade.
* **Orientação a Eventos**: Comunicação assíncrona desacoplada, baseada em eventos de negócio.
* **Repository Pattern**: Encapsulamento do acesso a dados e queries especializadas.
* **DTOs e Mapeadores**: Abstração entre dados persistentes e dados expostos.
* **Gestão de Transações**: Uso de transações declarativas, com controlo rigoroso sobre escrita, leitura e rollback.
* **Optimização de Acesso a Dados**: Aplicação de técnicas como uso de índices, paginação, e queries nativas quando necessário.

---

## Interações entre Componentes

A arquitetura promove interações controladas, escaláveis e resilientes entre os seus componentes:

* **Camada de API** atua como porta de entrada para pedidos externos, tratando validações e encaminhando chamadas para os serviços apropriados.
* A **Camada de Serviço** executa a lógica de negócio e atua como coordenadora dos fluxos de dados. Esta camada também gere o acesso a repositórios e cache e produz eventos para operações que serão processadas de forma assíncrona.
* A comunicação assíncrona é gerida por um **Message Broker**, que garante entrega fiável e permite o desacoplamento entre quem envia (produtor) e quem processa (consumidor).
* **Workers especializados** consomem mensagens do broker e executam tarefas como:

  * Integrações com sistemas externos.
  * Escrita e transformação de dados em lote.
  * Execução de consultas personalizadas.
  * Geração de logs, auditoria e notificações.
* Os **Repositórios** centralizam a lógica de acesso a dados, com suporte a entidades do domínio, integração com sistemas externos (ex: via SOAP), e consultas analíticas complexas.
* O **sistema de cache** (Redis) é utilizado tanto para melhorar a performance de leitura como para armazenar estados temporários (ex: status de processamento de pedidos).
* As **operações críticas** seguem um modelo transacional com controlo de consistência e suporte a rollback, garantindo a integridade dos dados em caso de falha.