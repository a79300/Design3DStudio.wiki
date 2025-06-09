---
title: 4.9 Regras de Validação de Dados
---
## Visão Geral

Esta secção descreve as regras fundamentais de validação de dados implementadas na Solução de Rastreabilidade para garantir a integridade dos dados e a conformidade com os requisitos do _EUDR_. Foca-se nas validações ao nível da base de dados e inclui considerações específicas para o processamento assíncrono de mensagens.

## Camadas de Validação

```mermaid
graph TD
    A[Camadas de Validação] --> B[Restrições de Base de Dados]
    A --> C[Validação de Repositório]
    A --> D[Validação de Serviço]
    A --> E[Validação de Mensagens]
    
    B --> B1[Chave Primária]
    B --> B2[Chave Estrangeira]
    B --> B3[Restrições Check]
    B --> B4[Restrições Unique]
    
    C --> C1[Validação de Entidade]
    C --> C2[Validação de Relacionamento]
    
    D --> D1[Regras de Negócio]
    D --> D2[Validação Entre Entidades]
    
    E --> E1[Estrutura de Mensagem]
    E --> E2[Validação de Payload]
    E --> E3[Transições de Estado]
```

Esta secção foca-se principalmente nas validações ao nível da base de dados, com referências a validações de nível superior onde relevante para o contexto.

## Regras de Validação a Nível de Entidade

### due_diligence_stmt

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| dds_identifier | Exigido eventualmente, único quando presente | Restrição _UNIQUE_ permitindo _NULLs_ |
| activity_type | Deve ser um valor de enumeração válido | Restrição _CHECK_ |
| status | Deve ser um valor de estado válido | Restrição _CHECK_ |
| statement_date | Exigido, não pode estar no futuro | _NOT NULL_, verificação na aplicação |
| operator_name | Exigido | Restrição _NOT NULL_ |
| created_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |
| created_by | Exigido, valida contra utilizadores do sistema | _NOT NULL_, verificação na aplicação |

### reference

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| dds_id | Exigido, deve referenciar um DDS válido | _NOT NULL_, _FOREIGN KEY_ |
| ref_type | Deve ser 'RN' ou 'INT' | Restrição _CHECK_ |
| status | Deve ser 'ACTIVE', 'SUPERSEDED', ou 'CANCELLED' | Restrição _CHECK_ |
| created_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |

### ref_lineage

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| child_ref_id | Exigido, deve referenciar uma referência válida | _NOT NULL_, _FOREIGN KEY_ |
| parent_ref_id | Exigido, deve referenciar uma referência válida | _NOT NULL_, _FOREIGN KEY_ |
| par criança/pai | Deve ser único | Restrição _PRIMARY KEY_ |
| auto-referência | Criança não pode ser igual ao pai | Restrição _CHECK_ |
| created_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |

### doc_reference_link

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| system_code | Exigido, deve ser um código de sistema válido | _NOT NULL_, verificação na aplicação |
| doc_id | Exigido | Restrição _NOT NULL_ |
| ref_id | Exigido, deve referenciar uma referência válida | _NOT NULL_, _FOREIGN KEY_ |
| chave tripla | Deve ser única para operações idempotentes | Restrição _PRIMARY KEY_ |
| created_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |

### site_reference_balance

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| site_code | Exigido, deve ser um código de local válido | _NOT NULL_, verificação na aplicação |
| ref_id | Exigido, deve referenciar uma referência válida | _NOT NULL_, _FOREIGN KEY_ |
| commodity_type | Exigido, deve ser um tipo válido | _NOT NULL_, verificação na aplicação |
| qty_on_hand | Exigido, deve ser não-negativo | _NOT NULL_, restrição _CHECK_ |
| last_txn_ts | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |

### integration_request

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| request_id | Exigido, único | Restrição _PRIMARY KEY_ |
| request_type | Exigido, deve ser um tipo de pedido válido | _NOT NULL_, restrição _CHECK_ |
| operation_type | Exigido, deve ser um tipo de operação válido | _NOT NULL_, restrição _CHECK_ |
| status | Exigido, deve ser um valor de estado válido | _NOT NULL_, restrição _CHECK_ |
| retry_count | Exigido, não-negativo | _NOT NULL_, restrição _CHECK_ |
| payload | Exigido, deve ser _JSON_ válido | _NOT NULL_, verificação na aplicação |
| created_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |
| updated_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |
| completed_at | Exigido se o estado for concluído | Verificação na aplicação |

### entity_request_link

| **Campo** | **Regra de Validação** | **Implementação** |
|-----------|------------------------|-------------------|
| request_id | Exigido, deve referenciar um pedido válido | _NOT NULL_, _FOREIGN KEY_ |
| entity_id | Exigido, deve ser um _UUID_ válido | _NOT NULL_, restrição |
| entity_type | Exigido, deve ser um tipo de entidade válido | _NOT NULL_, restrição _CHECK_ |
| created_at | Exigido, definido automaticamente | _NOT NULL_, valor por omissão |

## Regras de Validação Entre Entidades

Estas regras abrangem múltiplas entidades e são principalmente aplicadas ao nível do repositório ou da camada de serviço:

| **Descrição da Regra** | **Entidades Envolvidas** | **Nível de Implementação** |
|------------------------|--------------------------|----------------------------|
| Referência deve estar ligada a um DDS ativo | reference, due_diligence_stmt | Repositório |
| Linhagem não pode criar ciclos | reference, ref_lineage | Serviço |
| Referência pai deve estar ACTIVE para criação de linhagem | reference, ref_lineage | Serviço |
| Referência só pode ser associada a código de local válido | reference, site_reference_balance | Serviço |
| Ligação de documento deve referenciar referência ACTIVE | reference, doc_reference_link | Repositório |
| Ligação de entidade deve referenciar tipo de entidade válido | entity_request_link, integration_request | Repositório |
| Estado do pedido deve estar alinhado com o estado da entidade | integration_request, due_diligence_stmt | Serviço |

## Regras de Transição de Estado

### Transições de Estado do DDS

```mermaid
graph LR
    A[SUBMITTED] --> B[PROCESSING]
    B --> C[AVAILABLE]
    B --> D[REJECTED]
    C --> E[CANCELLED]
    C --> F[WITHDRAWN]
    C --> G[ARCHIVED]
```

| **Estado Atual** | **Estados Seguintes Permitidos** | **Nível de Implementação** |
|------------------|----------------------------------|----------------------------|
| SUBMITTED | PROCESSING | Serviço |
| PROCESSING | AVAILABLE, REJECTED | Serviço |
| AVAILABLE | CANCELLED, WITHDRAWN, ARCHIVED | Serviço |
| REJECTED | SUBMITTED (resubmissão) | Serviço |
| CANCELLED | Nenhum (estado terminal) | Serviço |
| WITHDRAWN | Nenhum (estado terminal) | Serviço |
| ARCHIVED | Nenhum (estado terminal) | Serviço |

### Transições de Estado de Referência

```mermaid
graph LR
    A[ACTIVE] --> B[SUPERSEDED]
    B --> C[CANCELLED]
    A --> C
```

| **Estado Atual** | **Estados Seguintes Permitidos** | **Nível de Implementação** |
|------------------|----------------------------------|----------------------------|
| ACTIVE | SUPERSEDED, CANCELLED | Serviço |
| SUPERSEDED | CANCELLED | Serviço |
| CANCELLED | Nenhum (estado terminal) | Serviço |

### Transições de Estado do Pedido de Integração

```mermaid
graph TD
    A[PENDING] --> B[PROCESSING]
    B --> C[COMPLETED]
    B --> D[FAILED]
    D -->|Reprocessamento Disponível| B
    D -->|Máx Tentativas| E[TERMINAL_FAILURE]
    E -->|Reprocessamento Manual| B
```

| **Estado Atual** | **Estados Seguintes Permitidos** | **Nível de Implementação** |
|------------------|----------------------------------|----------------------------|
| PENDING | PROCESSING | Serviço/Worker |
| PROCESSING | COMPLETED, FAILED | Worker |
| FAILED | PROCESSING, TERMINAL_FAILURE | Worker/Serviço |
| COMPLETED | Nenhum (estado terminal) | N/A |
| TERMINAL_FAILURE | PROCESSING (reprocessamento manual) | Serviço |

## Validação Específica por Tipo

### Validação de Tipo de Referência

| **ref_type** | **Validação Específica** | **Nível de Implementação** |
|--------------|--------------------------|----------------------------|
| RN | Deve ter formato _TRACES_ válido | Serviço |
| RN | Deve ter verification_number correspondente no DDS | Serviço |
| INT | Gerado internamente, segue padrões de formato interno | Serviço |

### Validação de Tipo de Atividade

| **activity_type** | **Validação Específica** | **Nível de Implementação** |
|-------------------|--------------------------|----------------------------|
| IMPORT | Requer elementos de metadados específicos | Serviço |
| HARVEST_PT/ES | Código de país deve corresponder ao tipo de atividade | Serviço |
| PURCHASE_EXT | Requer informação de operador externo | Serviço |
| PURCHASE_INT | Requer código de empresa interno | Serviço |

### Validação de Tipo de Pedido

| **request_type** | **Validação Específica** | **Nível de Implementação** |
|------------------|--------------------------|----------------------------|
| DDS_SUBMIT | Requer informação completa de DDS | Serviço |
| DDS_AMEND | Requer identificador DDS existente | Serviço |
| DDS_RETRACT | Requer DDS existente em estado AVAILABLE | Serviço |
| REFERENCE_CREATE | Requer referências pai | Serviço |

## Validação de Payload de Mensagem

Validação específica para processamento de mensagens:

```mermaid
graph TD
    A[Validação de Mensagem] --> B[Validação de Estrutura]
    A --> C[Validação de Tipo]
    A --> D[Validação de Regras de Negócio]
    A --> E[Validação de Idempotência]
    
    B --> B1[Campos Obrigatórios]
    B --> B2[Formatos de Campo]
    B --> B3[Versão de Esquema]
    
    C --> C1[Verificações de Tipo de Dados]
    C --> C2[Valores de Enumeração]
    C --> C3[Restrições de Intervalo]
    
    D --> D1[Regras Entre Campos]
    D --> D2[Relacionamentos de Entidade]
    D --> D3[Requisitos Regulamentares]
    
    E --> E1[Deteção de Duplicados]
    E --> E2[Consistência de Estado]
```

## Tratamento de Erros de Validação

Os erros de validação são tratados de forma diferente dependendo da camada:

| **Camada de Validação** | **Abordagem de Tratamento de Erro** |
|-------------------------|-------------------------------------|
| Restrição de Base de Dados | Erro SQL com nome da restrição, _rollback_ da transação |
| Nível de Repositório | Exceção específica de domínio com informação de contexto |
| Nível de Serviço | Exceção de negócio com código de erro e mensagem amigável |
| Processamento de Mensagem | Captura detalhada de erro no registo de pedido, reprocessamento ou fila de mensagens mortas |

### Tratamento de Erro de Validação de Mensagem

Considerações especiais para erros de processamento de mensagens:

1. **Erros Transitórios vs. Permanentes**:
   - Erros transitórios (rede, _timeout_) desencadeiam re-processamento
   - Erros de validação são permanentes e passam para TERMINAL_FAILURE
2. **Preservação de Erro**:
   - Informação detalhada de erro armazenada em error_details
   - Informação de contexto para resolução de problemas
   - _Stack traces_ para erros de sistema
3. **Relatório de Erro**:
   - Resumos de erro acessíveis ao cliente
   - Logs detalhados de erro interno
   - Atribuição de categoria de de erro para análise

## Validação de Processamento Idempotente

Regras de validação para garantir processamento idempotente de mensagens:

1. **Deteção de Pedido Duplicado**:
   - Verificar pedidos existentes com o mesmo correlation_id
   - Verificar estado da entidade antes do processamento
   - Retornar resultados existentes para pedidos duplicados
2. **Proteção de Transição de Estado**:
   - Validar estado atual antes de aplicar alterações
   - Atualizações condicionais baseadas no estado esperado
   - Isolamento de transação para prevenir modificações concorrentes

## Considerações de Desempenho

As regras de validação são implementadas tendo em conta o desempenho:

1. **Restrições de Base de Dados**: Para regras fundamentais de integridade
2. **Verificações de Repositório**: Para validações específicas de entidade
3. **Validações de Serviço**: Para regras complexas de negócio
4. **Processamento de Mensagem**: Equilíbrio entre validação _pre-queueing_ e tempo de processamento

Operações críticas em termos de desempenho podem implementar validações apenas em camadas específicas para equilibrar integridade e velocidade.

## Integração com Processamento de Mensagens

Estratégia de validação para processamento de mensagens:

1. **Validação _pre-queueing_**:
   - Validação básica de estrutura e tipo
   - Validação de campos obrigatórios
   - Validação de regras de negócio quando possível
2. **Validação em Tempo de Processamento**:
   - Validação profunda com contexto de base de dados
   - Validação de relacionamento entre entidades
   - Validação de transição de estado
   - Validação específica do _TRACES_
3. **Validação Pós-Processamento**:
   - Verificação de consistência
   - Verificações de alinhamento de estado
   - Validação de conformidade regulamentar

## Manutenção de Regras de Validação

As regras de validação são mantidas como parte do esquema geral:

1. **Documentação**: Regras documentadas no esquema e código
2. **Testes**: Regras de validação cobertas por testes automatizados
3. **Evolução**: Regras atualizadas como parte das migrações de esquema
4. **Responsabilidade**: Equipa de desenvolvimento é proprietária das regras de validação

### Versionamento de Esquema de Mensagem

À medida que os esquemas de mensagem evoluem, as regras de validação devem adaptar-se:

1. **Validação _Version Aware_**:
   - Regras de validação dependem da versão do _schema_
   - Compatibilidade retroativa para versões mais antigas
   - Compatibilidade futura para versões mais recentes
2. **Registo de Esquema (TBD)**:
   - Repositório central de regras de validação por versão
   - Documentação de campos obrigatórios e opcionais
   - Histórico de alterações de regras de validação

## Registo de Esquema

O Registo de Esquema é um componente centralizado que gere as definições de esquemas de mensagens e as regras de validação associadas, assegurando consistência e versionamento adequado ao longo do ciclo de vida da aplicação.

### Arquitetura do Registo de Esquema

```mermaid
graph TD
    A[Schema Registry] --> B[Esquemas de Mensagem]
    A --> C[Regras de Validação]
    A --> D[Metadados de Versão]
    
    B --> B1[Esquemas JSON Schema]
    B --> B2[Esquemas Avro]
    B --> B3[Esquemas de Payload]
    
    C --> C1[Validações por Versão]
    C --> C2[Compatibilidade]
    C --> C3[Regras de Migração]
    
    D --> D1[Histórico de Alterações]
    D --> D2[Matriz de Compatibilidade]
    D --> D3[Documentação de API]
    
    E[Kafka Connect] --> A
    F[API Gateway] --> A
    G[Message Processors] --> A
```

### Estrutura de Versionamento

| **Versão** | **Formato** | **Compatibilidade** | **Descrição** |
|------------|-------------|---------------------|---------------|
| v1.0.x | Patch | Retroativa e Futura | Correções de bugs, clarificações |
| v1.x.0 | Minor | Retroativa | Adição de campos opcionais |
| vx.0.0 | Major | Quebra compatibilidade | Alterações estruturais significativas |

### Esquemas de Mensagem por Domínio

#### Esquemas DDS (Due Diligence Statement)
```json
{
  "name": "dds-message-schema",
  "version": "1.2.0",
  "type": "object",
  "properties": {
    "messageId": {"type": "string", "format": "uuid"},
    "version": {"type": "string", "pattern": "^\\d+\\.\\d+\\.\\d+$"},
    "timestamp": {"type": "string", "format": "date-time"},
    "payload": {
      "$ref": "#/definitions/DDSPayload"
    }
  },
  "required": ["messageId", "version", "timestamp", "payload"],
  "additionalProperties": false
}
```

#### Esquemas de Referência
```json
{
  "name": "reference-message-schema",
  "version": "1.1.0",
  "type": "object",
  "properties": {
    "messageId": {"type": "string", "format": "uuid"},
    "correlationId": {"type": "string", "format": "uuid"},
    "refType": {"type": "string", "enum": ["RN", "INT"]},
    "operation": {"type": "string", "enum": ["CREATE", "UPDATE", "CANCEL"]},
    "payload": {
      "$ref": "#/definitions/ReferencePayload"
    }
  }
}
```

### Regras de Validação por Versão

#### Validação Específica por Versão
| **Versão Schema** | **Regras Aplicáveis** | **Campos Obrigatórios** | **Validações Específicas** |
|-------------------|----------------------|-------------------------|----------------------------|
| v1.0.x | Validação básica | messageId, timestamp | Formato UUID, ISO 8601 |
| v1.1.x | + Correlação | + correlationId | Rastreabilidade de pedidos |
| v1.2.x | + Metadados EUDR | + eudrCompliance | Validação regulamentar |
| v2.0.x | Reestruturação | Novos campos obrigatórios | Quebra de compatibilidade |

#### Matriz de Compatibilidade
```mermaid
graph LR
    A[v1.0] --> B[v1.1]
    B --> C[v1.2]
    C --> D[v1.3]
    D -.->|Breaking Change| E[v2.0]
    
    subgraph "Retrocompatível"
        A
        B 
        C
        D
    end
    
    subgraph "Nova Geração"
        E
    end
```

### Gestão de Histórico de Alterações

#### Rastreamento de Alterações
```sql
CREATE TABLE schema_version_history (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    schema_name VARCHAR(255) NOT NULL,
    version VARCHAR(50) NOT NULL,
    compatibility_level ENUM('BACKWARD', 'FORWARD', 'FULL', 'NONE') NOT NULL,
    change_description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    created_by VARCHAR(100) NOT NULL,
    schema_definition JSON NOT NULL,
    validation_rules JSON,
    migration_script TEXT,
    status ENUM('DRAFT', 'ACTIVE', 'DEPRECATED', 'RETIRED') DEFAULT 'DRAFT',
    UNIQUE KEY uk_schema_version (schema_name, version)
);
```

### Validação Dinâmica por Esquema

#### Configuração de Validação
```yaml
validation:
  schemas:
    dds-message:
      v1.0:
        strict: true
        required_fields: ["messageId", "timestamp"]
        custom_validators: ["ddsPrimaryValidator"]
      v1.1:
        strict: true
        required_fields: ["messageId", "timestamp", "correlationId"]
        custom_validators: ["ddsPrimaryValidator", "correlationValidator"]
      v1.2:
        strict: true
        required_fields: ["messageId", "timestamp", "correlationId", "eudrCompliance"]
        custom_validators: ["ddsPrimaryValidator", "correlationValidator", "eudrComplianceValidator"]
  
  compatibility:
    default_policy: "BACKWARD"
    validation_timeout: "30s"
    cache_ttl: "5m"
```

### Integração com Ferramentas de Desenvolvimento

#### Plugin para Flyway
```sql
-- V1_2_0__add_schema_registry_tables.sql
CREATE TABLE schema_registry (
    id BIGINT PRIMARY KEY AUTO_INCREMENT,
    schema_name VARCHAR(255) NOT NULL,
    current_version VARCHAR(50) NOT NULL,
    description TEXT,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP,
    UNIQUE KEY uk_schema_name (schema_name)
);

INSERT INTO schema_registry (schema_name, current_version, description) VALUES
('dds-message', '1.2.0', 'Esquema para mensagens de Due Diligence Statement'),
('reference-message', '1.1.0', 'Esquema para mensagens de Referência'),
('integration-request', '1.0.0', 'Esquema para pedidos de integração');
```

#### Validação no Pipeline CI/CD
```yaml
# .gitlab-ci.yml
schema_validation:
  stage: validate
  script:
    - schema-registry validate --schema-dir schemas/
    - schema-registry compatibility-check --version ${CI_COMMIT_TAG}
    - schema-registry generate-docs --output docs/schemas/
  only:
    - merge_requests
    - main
```

### Estratégia de Migração de Esquemas

#### Plano de Migração Automatizada
```json
{
  "migration": {
    "from_version": "1.1.0",
    "to_version": "1.2.0",
    "migration_type": "ADDITIVE",
    "backwards_compatible": true,
    "migration_steps": [
      {
        "step": 1,
        "action": "ADD_FIELD",
        "field": "eudrCompliance",
        "default_value": null,
        "required": true
      },
      {
        "step": 2,
        "action": "UPDATE_VALIDATION",
        "validator": "eudrComplianceValidator",
        "config": {"strict_mode": true}
      }
    ],
    "rollback_script": "migration_rollback_v1_2_0.sql"
  }
}
```

### Monitorização e Alertas

#### Métricas do Registo de Esquema
- **Taxa de utilização por versão de esquema**
- **Tempo de validação médio por esquema**
- **Falhas de compatibilidade por período**
- **Adoção de novas versões de esquema**
- **Alertas para esquemas obsoletos**

#### Dashboard de Monitorização
```mermaid
graph TD
    A[Schema Registry Metrics] --> B[Usage by Version]
    A --> C[Validation Performance]
    A --> D[Compatibility Failures]
    A --> E[Schema Evolution]
    
    B --> B1[Active Schemas: 15]
    B --> B2[Legacy Versions: 3]
    
    C --> C1[Avg Validation Time: 45ms]
    C --> C2[99th Percentile: 120ms]
    
    D --> D1[Failed Validations: 2.1%]
    D --> D2[Compatibility Issues: 0.3%]
    
    E --> E1[Schema Updates/Month: 4]
    E --> E2[Breaking Changes: 0]
```

### Governança de Esquemas

#### Processo de Aprovação
1. **Proposta de Esquema**: Criação de pull request com nova versão
2. **Validação Automática**: Verificação de compatibilidade e sintaxe
3. **Revisão Técnica**: Aprovação pela equipa de arquitetura
4. **Testes de Integração**: Validação em ambiente de teste
5. **Deployment Gradual**: Rollout em fases (dev→qa→prod)

#### Responsabilidades
| **Papel** | **Responsabilidades** |
|-----------|----------------------|
| Schema Owner | Definição e evolução de esquemas específicos |
| Data Team | Governança geral e políticas de compatibilidade |
| DevOps Team | Deployment e monitorização do registry |
| QA Team | Validação de compatibilidade e testes |

### Ferramentas e Tecnologias

#### Stack Tecnológica
- **Confluent Schema Registry**: Para esquemas Kafka/Avro
- **JSON Schema**: Para validação de payload REST
- **GitLab CI/CD**: Automação de deployment de esquemas
- **Flyway**: Versionamento de esquemas de base de dados
- **Grafana**: Monitorização e alertas

#### Configuração de Ambiente
```properties
# application.yml
schema:
  registry:
    url: ${SCHEMA_REGISTRY_URL:http://localhost:8081}
    auth:
      username: ${SCHEMA_REGISTRY_USER}
      password: ${SCHEMA_REGISTRY_PASSWORD}
    cache:
      size: 1000
      ttl: 300s
    validation:
      strict_mode: true
      timeout: 30s
```

Esta implementação assegura um controlo rigoroso da evolução de esquemas, mantendo a compatibilidade e facilitando a manutenção das regras de validação ao longo do tempo.