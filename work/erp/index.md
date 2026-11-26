# Keep company records separate in a shared platform.

> I am building ERP Vault as an independent platform with company-scoped HR workflows and a separately installable Accounting foundation.

## What I built

I implemented company-scoped access and PostgreSQL row-level isolation, role checks, company-bound records, and repeatable migration and workflow tests. HR and Accounting remain separate application boundaries within a modular monolith.

## How I verified it

Recorded disposable-database runs passed fresh, repeat and upgrade migrations, SQL isolation checks, the API access contract and an integrated workflow. The repository contains two-company fixtures that check cross-company access and reused-connection cleanup.

## Recorded result

The recorded local test runs passed company isolation and the integrated HR workflow using fictional records. The independent Accounting foundation includes a local chart of accounts, journals and trial balance.

## Scope and limits

This is an active local build. Production identity, privacy approval, backup/restore drills and real-data operation remain release gates. School management is planned. These records do not establish production readiness.

Tools: React / TypeScript / FastAPI / PostgreSQL / Docker

![Actual SQL test source checking that a reused connection has no previous company scope.](https://portfolee.me/evidence/company-isolation.png)

Actual company-isolation test source, lines 325–331. Shows connection cleanup checks; not a fresh database run.


[Portfolio](https://portfolee.me/) · [Contact](https://portfolee.me/contact/) · [Terms](https://portfolee.me/terms/) · [Privacy](https://portfolee.me/privacy/)
