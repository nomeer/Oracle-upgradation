# Lessons and open items

## Standard Edition limits that shaped the design

- No block change tracking: every incremental backup reads all datafiles. Schedule it in a quiet window; do not run it every 30 minutes.
- No parallel RMAN channels and no Flashback Database. A VM snapshot is the practical rollback.
- Archive log backups, not frequent incrementals, give a short data-loss window.

## Things that went wrong or took time

- The VM was delivered a day late, with a third of the source RAM, and the language and keyboard were not set to English.
- The first installer file was corrupted and had to be requested again.
- The patch files were missing from the install package; the originals were found on the source server.
- The 19c software and the fallback AutoUpgrade version were not provided. The 19c software was downloaded elsewhere.
- Agreed application testing had not happened before the upgrade.
- No access to the vendor support site, so a listener error had to be researched elsewhere.

Ask for these early: an exact replica specification, installers with checksums, patch files, AutoUpgrade versions,
support-site access, and a named person for each test.

## Technical points worth keeping

- After an upgrade, backups of the old version cannot be applied to the new database. Take a new level 0 immediately.
- Compare row counts with exact `count(*)`, not `num_rows`. Use `Compare-Object` for the result files.
- A database job can write to a "frozen" source database. Stopping the application is not enough; check
  `dba_scheduler_jobs`, `dba_jobs` and the session list.
- Give permissions on the backup folder to the Oracle service account, not the scheduler account.

## Open at the end of the project

| Item | Note |
|---|---|
| Small row-count gap on one table | The source changed after the final backup point. Close it with Data Pump while the source is unchanged, or accept it in writing |
| Listener root cause | See `troubleshooting.md` |
| Fallback AutoUpgrade version | Never provided |
| Database links on the clone | Seven, pointing at other systems |
| Stale materialized views | Two, last refreshed years ago; skipped |
| APEX | Not upgraded automatically; only matters if used |
| `sec_case_sensitive_logon` | Obsolete; check client versions before removing |
| `compatible` | Still at the old value; raise only after sign-off |
| Backup scripts | Untested; pilot week needed |
| Test passwords | Any password used for testing must be changed back before go-live |
