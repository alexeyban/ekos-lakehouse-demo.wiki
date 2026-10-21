<!-- ekos-docs:managed -->
# Target

The target is a medallion lakehouse of Apache Iceberg tables.

| Layer | Objects | Page |
|---|---|---|
| Bronze | 16 tables | [Bronze](Bronze) |
| Silver | 16 models, 0 snapshots | [Silver](Silver) |
| Gold | 4 marts | [Gold](Gold) |

```mermaid
flowchart LR
  bronze_bronze_public["bronze: bronze_public<br/>16 object(s)"]
  gold_gold["gold: gold<br/>4 object(s)"]
  silver_public["silver: public<br/>16 object(s)"]
  source_public["source: public<br/>16 object(s)"]
  bronze_bronze_public --> silver_public
  silver_public --> gold_gold
  source_public --> bronze_bronze_public
```
