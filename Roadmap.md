
```mermaid
flowchart TB
classDef open fill:#2da44e,color:#fff,stroke:#fff
classDef closed fill:#57606a,color:#fff,stroke:#fff

subgraph M1 ["v1.0 (2026-12-31)"]
  style M1 fill:#e1f5fe,stroke:#333,stroke-width:2px
direction TB
  I5("Кэширование"):::open
  I4("Документация"):::open
  I3("Маппинг типов"):::open
  I2("Рефакторинг"):::open
  I1("Тестирование"):::open
end

I6("Разобрать по пунктам"):::open

I1 --> I4
I2 --> I1
I3 --> I1
I5 --> I1

linkStyle 0 stroke:#000000,stroke-width:1px
linkStyle 1 stroke:#000000,stroke-width:1px
linkStyle 2 stroke:#000000,stroke-width:1px
linkStyle 3 stroke:#000000,stroke-width:1px


%% Clickable links
click M1 href "https://github.com/inat-get/yard-is-sequel/milestone/1"
click I5 href "https://github.com/inat-get/yard-is-sequel/issues/5"
click I4 href "https://github.com/inat-get/yard-is-sequel/issues/4"
click I3 href "https://github.com/inat-get/yard-is-sequel/issues/3"
click I2 href "https://github.com/inat-get/yard-is-sequel/issues/2"
click I1 href "https://github.com/inat-get/yard-is-sequel/issues/1"
click I6 href "https://github.com/inat-get/yard-is-sequel/issues/6"
```
