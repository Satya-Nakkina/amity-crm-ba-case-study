# Amity Unison Co-operative: Salesforce CRM Rollout (BA case study)

> Self-directed case study. Amity Unison Co-operative is a fictional Ontario
> credit union. Every name, figure and dataset is synthetic. No real client
> or member data.

## The problem
After a 2025 merger of two credit unions, Amity ran on seven disconnected
systems. Its proposed 2027 funding plan rested on a headline broker-mortgage
pipeline of **CAD 1.2B** and a **CAD 400M** deposit raise.

The same borrower is often submitted through several brokers and a branch,
and the pipeline spreadsheet counts each submission as a new deal.

<img src="01-Discovery/Amity_asis_broker_mortgage_v0.1.png" width="600"
     alt="As-is broker mortgage process: the same family becomes three deals">

## The case design
The case is built so that removing duplicate submissions (28%) and stale
deals (15%) brings the pipeline to **CAD 684M**. A weighted forecast then
sizes the deposit raise at about **CAD 180M**. A second finding: members are
lost at **mortgage renewal** (52% renew with no other product, 84% with a
chequing account), and advisors cannot see renewal dates coming.

The synthetic dataset and the SQL analysis that reproduce these numbers are
the next stage of the project.

## My role (Business Analyst)
Stakeholder analysis and RACI, elicitation, as-is / to-be process maps, gap
analysis, a BRD, a hybrid Scrum and Kanban delivery approach, and a Jira
backlog with user stories and acceptance criteria.

## Key decisions
- **D-01:** Product Owner appointed by the sponsor, with the options recorded
- **D-02:** Sprint 1 builds the renewal slice first, ordered by cost of delay

## What's inside
| Folder | What it shows |
|---|---|
| `01-Discovery` | As-is process map, gap analysis |
| `02-Requirements` | BRD v1.1: stakeholders, requirements, business rules, traceability |
| `03-Delivery` | Delivery approach, product backlog, user stories, acceptance criteria |
| `04-Screenshots` | Jira backlog and Sprint 1 |

## Status
- Done: BRD v1.1, delivery approach, refined product backlog in Jira
- In progress: Sprint 1 planned in Jira (renewal slice and sprint goal);
  acceptance criteria for the remaining requirements
- Next: synthetic dataset and SQL deduplication, Power BI dashboards,
  then a Salesforce build in a developer org

## Tools
Excel, Word, draw.io, Jira
