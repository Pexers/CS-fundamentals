<h1 align='center'>Backup & Recovery</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

> [!NOTE]
> Work in progress.

Backups protect data from loss or corruption caused by hardware failures, human errors, cyberattacks (e.g., ransomware) or disasters. Two metrics guide the backup strategy:
- **RPO** (Recovery Point Objective): how much data, measured in time, you can afford to lose (e.g., the last 15 minutes).
- **RTO** (Recovery Time Objective): how long the database can be down while it's being restored.

## Backup Strategies

- **Full Backup:** Copies the entire database. Simple, but slow and uses a lot of storage.
- **Incremental Backup:** Only copies data changed since the last backup (full or incremental). Fast and small, but recovery needs the last full backup plus every incremental one.
- **Differential Backup:** Copies all changes since the last full backup. Recovery is faster than with incremental backups (full + latest differential), but each backup is larger.
- **Continuous Backup:** Copies changes in real time or near real time, usually by archiving the transaction log (e.g., WAL in PostgreSQL, binary log in MySQL). Used for critical systems that need a low RPO.

Backups can also be _logical_ (SQL statements that recreate the data, portable across versions) or _physical_ (copies of the database files, faster to restore for large databases).

## Recovery Techniques

- **Restore from Backup:** Rebuild the database from backup files after a failure.
- **Point-in-Time Recovery:** Restore a full backup taken before the target moment, then replay the transaction log up to that moment (e.g., just before an accidental `DROP TABLE`).
- **Replication:** Fail over to a standby replica for minimal downtime (see [Replication & Partitioning](./Database%20Models.md#replication--partitioning)). Replication is not a backup: deletions and corruption are copied to the replicas too.

## Best Practices

- Schedule regular backups and test restoring them. An untested backup may not work when needed.
- Follow the 3-2-1 rule: keep 3 copies of the data, on 2 different types of storage, with 1 copy off-site (e.g., in the cloud).
- Encrypt backup files to protect sensitive data.
- Monitor backup jobs and verify backup integrity.
- Document backup and recovery policies.

## Common Tools

- **mysqldump, pg_dump:** Command-line tools for logical backups of MySQL and PostgreSQL.
- **pg_basebackup, Percona XtraBackup:** Physical backups of PostgreSQL and MySQL.
- **Oracle RMAN:** Oracle’s Recovery Manager for backup and recovery.
- **Cloud Services:** AWS RDS snapshots, Azure SQL Database backups, Google Cloud SQL backups.
