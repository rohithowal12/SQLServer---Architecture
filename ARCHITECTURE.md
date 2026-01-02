# SQL Server Architecture — Draft

## Purpose
Describe the high-level architecture of the SQL Server deployment for this project: what problems it solves, scope, and intended audience (developers, DBAs, operators, architects).

## Audience
- DBAs
- Application developers
- DevOps / SRE
- Security / Compliance engineers

## Scope
- Logical and physical architecture for the SQL Server instances used by the project
- Availability, backup and restore, scaling, security, monitoring
- Not included: detailed application schema design (unless specified in Database Schema section)

## Summary / Overview
A short paragraph that summarizes the architecture in plain language:
- Number of SQL Server instances
- Roles (primary, secondary, read-only replicas, reporting)
- Deployment (on-prem, VMs, containers, Azure/AWS/GCP managed services)

## Key Components
- SQL Server Instance(s)
- Storage (data files, log files, tempdb)
- Network (subnets, firewalls, connection strings)
- High Availability (Always On Availability Groups, Failover Clustering, Log Shipping)
- Disaster Recovery (geo-replication, backups to remote storage)
- Backups (full, differential, log backups schedule)
- Monitoring & Alerts (Query Store, Extended Events, third-party monitoring)
- Security (authentication, authorization, encryption, auditing)

## Logical Architecture
Explain logical separations (example):
- OLTP databases
- Reporting / OLAP databases
- Centralized logging / audit DB
- ETL/BI pipelines

(Include a logical diagram here — see "Diagrams" below.)

## Physical Architecture / Topology
- Number of servers/nodes, CPU, RAM, storage layout (separate LUNs for data/logs/tempdb)
- Network layout and SIEM connectivity
- Virtualization or cloud instance types and sizing
- Example topology:
  - Prod: 2-node AG on Windows Server with shared storage or synchronous replicas
  - Dev: single instance on VM or container

## Deployment & Installation
- SQL Server version and edition
- OS versions
- Instance configuration (collation, max memory, max degree of parallelism, trace flags)
- Storage configuration (RAID level, IOPS requirements)
- tempdb sizing and files

## Availability & Recovery
- High availability strategy (detailed): e.g., Always On AG with automatic failover for primary, readable secondary for reporting
- RTO / RPO targets
- Backup strategy (frequency, retention, backup targets)
- DR plan and failover steps (manual/automatic)

## Security & Compliance
- Authentication method (Windows Auth, SQL Auth, Managed Identity)
- Encryption at rest (TDE) and in transit (TLS)
- Audit logging (what is logged, where, retention)
- Least privilege practices, separation of duties
- Secrets management (where connection strings and passwords are stored)

## Performance & Scaling
- Indexing and statistics management overview
- Query tuning process and use of Query Store
- Horizontal vs vertical scaling plan
- Caching strategy (application or Redis) if relevant

## Maintenance & Operations
- Maintenance tasks (index maintenance, update statistics, integrity checks)
- Patch/update process and maintenance windows
- Backup verification / restore drills
- Runbooks for common incidents (slow queries, failover, restore from backup)

## Monitoring & Alerting
- Metrics to collect (cpu, memory, wait stats, log growth, deadlocks)
- Tools and dashboards (Prometheus/Grafana, Azure Monitor, SCOM, Redgate, SQL Sentry)
- Alert thresholds and escalation contacts

## Data Flow Examples
- Example request flow for a write and for a read-replica/reporting query
- ETL job flow

## Non-Functional Requirements
- Availability SLA
- Backup retention requirements
- Compliance requirements (e.g., GDPR, HIPAA)
- Performance targets (latency, throughput)

## Risks & Trade-offs
- Single points of failure
- Cost vs RTO/RPO trade-offs
- Operational complexity (AGs vs log shipping)

## Appendix
- Glossary
- Useful scripts (maintenance, backup/restore)
- Reference links (MS docs, vendor guides)
- Contact & stakeholders

## Diagrams
Suggested diagrams to include (files in `docs/diagrams` or `architecture/diagrams`):
- Logical component diagram (services, DB roles)
- Physical deployment diagram (hosts, storage, network)
- Sequence diagram for failover and for read/write path
- Backup and restore workflow

Example Mermaid component diagram (paste into files that render Mermaid or use mermaid.live):
```mermaid
graph TD
  APP[Application Servers] -->|Writes| SQLPrimary[(SQL Server Primary)]
  APP -->|Reads| SQLReplica[(SQL Server Read Replica)]
  SQLPrimary -->|Async Replication| SQLReplica
  SQLPrimary --> BackupStorage[(Backup Storage)]
  SQLPrimary --> Monitoring[Monitoring & Alerts]
```

## How to use this document (next steps)
1. Fill factual details: SQL Server version, instance names, numbers, sizes, and exact topology.
2. Add/export diagrams to `architecture/diagrams/` (PNG/SVG) and reference them here.
3. Write short runbooks for the top 5 incidents, add to `docs/runbooks/`.
4. Create issues for any open architecture decisions (ADRs) or unknowns.
5. Review with DBAs and Ops and iterate.

## Quick Checklist
- [ ] Add actual instance names and addresses
- [ ] Insert diagrams (logical + physical)
- [ ] Define RTO/RPO
- [ ] Document backup schedule & retention
- [ ] Create runbooks for failover and restore
- [ ] Security checklist completed (TDE, TLS, auditing)
- [ ] Monitoring dashboard & alerts configured

## References
- Microsoft Docs: SQL Server Architecture and Internals — https://learn.microsoft.com/sql/
- SQL Server Always On Availability Groups — https://learn.microsoft.com/sql/database-engine/availability-groups/
- Best practices for tempdb — https://learn.microsoft.com/sql/relational-databases/tempdb/
