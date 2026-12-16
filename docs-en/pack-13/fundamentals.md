# Why Things Are Built This Way — Foundations for Pack 13

Backup systems often fail silently: backups may be created successfully yet contain corrupted data, or fail to restore because the database schema changed. The only way to guarantee recovery is to hold regular disaster recovery drills in which RTO (how long the system is down) and RPO (how much data we lost since the last backup) are measured.
