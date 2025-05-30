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