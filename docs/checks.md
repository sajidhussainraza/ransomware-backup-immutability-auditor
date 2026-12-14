# Checks

## Backups are not immutable

Key `immutable_storage`, severity critical, weight 22. Writable backups can be encrypted or deleted by the same ransomware that hits production. Fix: Enable object-lock / WORM immutability for at least one full backup generation.

## No air-gapped or offline copy

Key `air_gapped_copy`, severity critical, weight 18. An always-online backup is reachable from a compromised network. Fix: Keep one offline or logically air-gapped copy on a rotating schedule.

## Backup credentials are not separate

Key `separate_credentials`, severity high, weight 16. Domain-admin compromise then deletes production and backups in one move. Fix: Use separate backup-only credentials with MFA, never domain admin.

## Retention lock is missing or too short

Key `retention_lock_days`, severity high, weight 12. Short locks let slow, dwell-time ransomware outlive every clean copy. Fix: Lock retention beyond your detection dwell time, at least 30 days.

## Restore not tested in 90 days

Key `restore_tested_90d`, severity high, weight 14. Untested backups fail during the incident, not before it. Fix: Run and record a full restore test at least quarterly.

## Backups not encrypted at rest

Key `encryption_at_rest`, severity medium, weight 8. Stolen backup media becomes a double-extortion leak. Fix: Encrypt backups with keys stored separately from the backup platform.

## No deletion or mass-change alerting

Key `deletion_alerting`, severity medium, weight 6. Silent backup deletion is discovered only at restore time. Fix: Alert on deletion, retention shortening and mass-change events.

## Recovery time not documented

Key `recovery_time_documented`, severity low, weight 4. Nobody knows whether restore fits the business tolerance. Fix: Document and rehearse RTO/RPO per backup set.
