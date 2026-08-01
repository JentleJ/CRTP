# Lab Topology

Environment used throughout the Learning Objectives.

## Forest / Domain structure

- **moneycorp.local** - forest root domain
  - **dollarcorp.moneycorp.local** - child domain (primary attack surface, LO1-LO19)
- **eurocorp.local** - separate forest, reached via external trust (LO20-LO23)

## Key hosts (dollarcorp)

| Host | Role |
|---|---|
| dcorp-studentx | Foothold box (normal domain user) |
| dcorp-ci | Jenkins CI server, 172.16.3.11:8080 |
| dcorp-adminsrv | Derivative admin / AppLocker target |
| dcorp-dc | Domain Controller |
| dcorp-mssql | SQL Server, source of linked-server pivot into eurocorp |

## Key hosts (eurocorp)

| Host | Role |
|---|---|
| eu-sqlx | SQL Server, target of MSSQL database link abuse and MDE/MDI opsec exercise |

## Related

- [[LO Index]]
- [[Domain Trusts and Transitivity]]
- [[Cross-Trust PrivEsc Overview (Enterprise Admins)]]
