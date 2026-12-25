# Логическая модель данных

Схема в draw.io: [`diagrams/logical-data-model.drawio`](./diagrams/logical-data-model.drawio). Ниже та же модель в Mermaid — она отображается прямо на GitHub/GitLab.

Модель логическая: она показывает сущности объединённого банка, ключевые атрибуты и связи. Физическая реализация в АБС FU и RB отличается. Модель служит **канонической** (общей) моделью, к которой приводятся данные обоих банков в MDM, интеграционном слое и DWH.

```mermaid
erDiagram
    CUSTOMER ||--|{ CUSTOMER_XREF : "имеет локальные ID"
    CUSTOMER ||--o{ AGREEMENT : "заключает"
    CUSTOMER ||--o{ CONSENT : "даёт"
    CUSTOMER ||--o{ CASE : "создаёт"
    CUSTOMER ||--o{ DOCUMENT : "предоставляет"
    CUSTOMER ||--o{ PAYMENT : "инициирует"
    CUSTOMER }o--o{ LOAN : "заёмщик / поручитель"
    PRODUCT ||--o{ AGREEMENT : "оформляется договором"
    AGREEMENT ||--|{ ACCOUNT : "открывает"
    AGREEMENT ||--o{ CARD : "выпуск"
    AGREEMENT ||--o| LOAN : "кредитная сделка"
    AGREEMENT ||--o{ DOCUMENT : "подписан"
    ACCOUNT ||--o{ CARD : "привязана"
    ACCOUNT ||--o{ TRANSACTION : "проводки"
    ACCOUNT ||--o| LOAN : "ссудный счёт"
    CARD ||--o{ TRANSACTION : "карточные операции"
    PAYMENT ||--|{ TRANSACTION : "исполняется проводками"
    CASE }o--o| AGREEMENT : "по договору"
    CASE }o--o| TRANSACTION : "по операции (претензия)"
    REFERENCE_DATA ||--o{ PRODUCT : "классифицирует"
    REFERENCE_DATA ||--o{ CUSTOMER : "сегмент, отделение"
    REFERENCE_DATA ||--o{ TRANSACTION : "тип, MCC, валюта"

    CUSTOMER {
        string ucid PK "единый ID клиента"
        string party_type "ФЛ / ИП / ЮЛ"
        string full_name
        date birth_date
        string inn
        string snils
        string passport "серия + номер"
        string phone
        string email
        string address_fias
        string segment_code FK
        string kyc_status
        string risk_level
    }
    CUSTOMER_XREF {
        string ucid FK
        string source_system "FU_CRM / RB_CRM / FU_CORE ..."
        string local_id
        string match_rule
        decimal match_score
        string status
    }
    AGREEMENT {
        string agreement_id PK
        string number
        string ucid FK
        string product_code FK
        string legal_entity "FU / RB"
        date start_date
        date end_date
        string status
    }
    PRODUCT {
        string product_code PK
        string name
        string business_line
        string product_type
        string currency
        string tariff_plan
        string fu_code
        string rb_code
    }
    ACCOUNT {
        string account_number PK "20 знаков"
        string agreement_id FK
        string ucid FK
        string currency
        string account_type
        date open_date
        date close_date
        decimal balance
        string status
    }
    CARD {
        string card_token PK
        string masked_pan
        string account_number FK
        string holder_ucid FK
        string payment_system
        date expiry
        string status
    }
    LOAN {
        string loan_id PK
        string agreement_id FK
        string loan_account FK
        decimal principal
        decimal rate
        int term_months
        decimal outstanding
        int overdue_days
        string quality_category
    }
    TRANSACTION {
        string txn_id PK
        string account_number FK
        string card_token FK
        string payment_id FK
        decimal amount
        string currency
        datetime txn_time
        string txn_type
        string mcc
        string status
    }
    PAYMENT {
        string payment_id PK
        string ucid FK
        string payer_account FK
        string payee_details
        decimal amount
        string payment_type
        string status
        datetime created_at
    }
    CASE {
        string case_id PK
        string ucid FK
        string channel
        string category
        string agreement_id FK
        string txn_id FK
        string status
        datetime created_at
        datetime closed_at
    }
    CONSENT {
        string consent_id PK
        string ucid FK
        string consent_type
        string purpose
        string legal_entity
        date given_at
        date revoked_at
    }
    DOCUMENT {
        string document_id PK
        string ucid FK
        string doc_type
        string related_object
        string storage_uri
        string sha256
        date retention_until
    }
    REFERENCE_DATA {
        string ref_type PK
        string code PK
        string name
        string fu_code
        string rb_code
        date valid_from
        date valid_to
    }
```

## Ключевые решения модели

- **Клиент связан со счетами через договор.** Так устроены обе АБС, и это правильно юридически: счёт открывается по договору. Прямая ссылка `ucid` в счёте сохранена как денормализация для отчётности.
- **`CUSTOMER_XREF` — отдельная сущность, а не поле в клиенте.** У одного клиента может быть по нескольку записей в каждом из 6–8 систем. Связка хранит историю решений о сопоставлении и позволяет разделить ошибочно склеенные записи.
- **Платёж и Транзакция разделены.** Платёж — это намерение со статусной моделью, транзакция — факт изменения остатка. Один платёж исполняется одной или несколькими проводками (например, сумма и комиссия).
- **Кредит ↔ Клиент — связь «многие ко многим»** через роли участия (заёмщик, созаёмщик, поручитель), что важно для расчёта риска на группу связанных лиц.
- **Карта хранит токен и маскированный PAN, а не полный номер:** полные PAN остаются только в карточном процессинге (PCI DSS).
- **У каждого справочника есть локальные коды FU и RB.** Это и есть таблица маппинга НСИ на переходный период.
- **У договора есть атрибут `legal_entity`:** до юридического присоединения RetailBank обязательства остаются на разных юрлицах, и отчётность должна это различать.
