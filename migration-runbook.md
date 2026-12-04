# Migration runbook (placeholders in angle brackets)

Environment: Oracle 12.2 Standard Edition on Windows, ARCHIVELOG mode. Source and target are separate servers.
Always run `hostname` first, so you know which server a command is about to change.

Set the environment in each window instead of permanently, because the target has two Oracle homes.

| Shell | Command |
|---|---|
| cmd | `set ORACLE_SID=<SID>` |
| PowerShell | `$env:ORACLE_SID = "<SID>"` |

## 0. Before you start

- Disk: free space on the backup drive must exceed the backup size. On the source, the recovery area shares the
  datafile drive and can fill up and stall archiving.
- Patch level: list the source patches (`opatch lspatches`, `dba_registry_sqlpatch`) and match them on the target.
- Target RAM and CPU should match the source, or the memory settings from the source cannot be used.
- Freeze: agree who stops all writers on the source, and that the freeze lasts until the switch or a No Go.
- Rollback: a VM snapshot and the original backup files. Standard Edition has no Flashback Database.

## 1. Backup on the source (online)

Use a level 0, not a plain full backup, so later incrementals can be applied. One channel is enough:
Standard Edition cannot run channels in parallel.

```
RUN {
  BACKUP INCREMENTAL LEVEL 0 DATABASE FORMAT '<backup_dir>\L0_%d_%T_%U.bkp';
  SQL 'ALTER SYSTEM ARCHIVE LOG CURRENT';
  BACKUP ARCHIVELOG ALL NOT BACKED UP 1 TIMES FORMAT '<backup_dir>\arch_%U.bkp';
  BACKUP CURRENT CONTROLFILE FORMAT '<backup_dir>\ctl_%U.bkp';
}
```

Validate (reads the backup, restores nothing), then check for corrupt blocks:

```
RESTORE DATABASE VALIDATE;
```
```sql
select count(*) from v$database_block_corruption;
```

## 2. Copy the backup files

Copy to the target, then compare byte sizes. If robocopy hits file locks (error 33), copy a single zip instead, or ask for
an antivirus exclusion on the folder. Use `/E` only; never `/MIR` or `/PURGE`.

## 3. Prepare the target

1. Install the 12.2 software only (Standard Edition 2), then apply the same patches as the source.
2. Create the instance and password file, create the data and recovery folders, and give the service account access.
3. Restore the SPFILE to a text file and clean it before use:
   - delete every line starting with `<sid>.__` (values the running source instance tuned for itself),
   - remove `local_listener` until `tnsnames.ora` exists,
   - set SGA and PGA to what the target RAM can hold,
   - set `job_queue_processes=0` so scheduled jobs cannot fire on the clone.
4. Start the instance with the cleaned file: `STARTUP NOMOUNT PFILE='<cleaned pfile>';` (needed before the control file restore in step 4).
   This runbook assumes the target uses the same datafile paths as the source; otherwise add `SET NEWNAME` / `db_file_name_convert`.

## 4. Restore and recover

⚠️ **Caution: these commands overwrite control files and datafiles. Run them on the target only, and do not open the database.**

```
rman target /
SET DBID <dbid>;
RESTORE CONTROLFILE FROM '<control file autobackup>';
ALTER DATABASE MOUNT;
CATALOG START WITH '<backup_dir>\' NOPROMPT;
RESTORE DATABASE VALIDATE;
RESTORE DATABASE;
RECOVER DATABASE;
```

`RECOVER DATABASE` ends with RMAN-06054 asking for the next archive log. That is the expected ending.
Stop at MOUNTED. Check `v$datafile_header` for errors.

## 5. Final catch-up (inside the freeze)

1. Confirm every writer on the source is stopped. Database jobs (scheduler) are writers too.
2. On the source take a final cumulative level 1 plus archive logs, and copy the new files.
3. On the target: `CATALOG START WITH ...;` then `RECOVER DATABASE;`. Expect RMAN-06054 again.
4. Compare the last applied sequence with the last archive log backed up on the source.

## 6. Open and compare

⚠️ **Caution: `ALTER DATABASE OPEN RESETLOGS` is irreversible for this copy. Nothing more can be applied from the source afterwards.**

```sql
ALTER DATABASE OPEN RESETLOGS;
```

Compare source and target with the same queries, and compare the result files with `Compare-Object` (not `fc`, which is
line-order sensitive):

- datafile list and sizes (`v$datafile`)
- exact row counts for every table (do not use `num_rows`, it is an estimate)
- segment sizes (`dba_segments`) and object counts including invalid objects (`dba_objects`)

Objects that are already invalid on the source stay invalid on the target; they are not an upgrade defect.

## 7. Install the 19c software

Unzip the 19c home zip into its own folder (it is the Oracle home), run `setup.exe` as Administrator, choose
**Set Up Software Only**, single instance, Standard Edition 2. Do not create a database. Do not make `ORACLE_HOME` or
`PATH` permanent on a server that still has the 12.2 home.

## 8. Upgrade with AutoUpgrade

`config.cfg`:

```
global.autoupg_log_dir=<autoupgrade_dir>\logs
upg1.log_dir=<autoupgrade_dir>\upg1
upg1.sid=<SID>
upg1.source_home=<12.2 home>
upg1.target_home=<19c home>
upg1.start_time=NOW
upg1.restoration=no
```

`restoration=no` because Standard Edition has no flashback. Take a VM snapshot first.

Run analyze (changes nothing) and read the report:

```
"<19c home>\jdk\bin\java" -jar <autoupgrade_dir>\autoupgrade.jar -config <autoupgrade_dir>\config.cfg -mode analyze
```

Before deploy: disable automatic maintenance tasks (`exec dbms_auto_task_admin.disable;`), check free space, and check that
the parameters you need are in the SPFILE and not memory only.

⚠️ **Caution: deploy upgrades the database in place and takes hours. It cannot be undone except from the snapshot or backups. Do not restart the server or the instance while it runs.**

```
"<19c home>\jdk\bin\java" -jar <autoupgrade_dir>\autoupgrade.jar -config <autoupgrade_dir>\config.cfg -mode deploy
```

Keep a second AutoUpgrade version available as a fallback: one version failed at the drain stage on an earlier test.

## 9. After the upgrade

- Verify: `v$instance` version, `dba_registry` all VALID, `READ WRITE`, ARCHIVELOG.
- `@?/rdbms/admin/utlrp.sql` (runs serially while `job_queue_processes=0`), then compare invalid objects with the baseline.
- Gather dictionary and fixed object statistics.
- Copy and edit `listener.ora`, `tnsnames.ora`, `sqlnet.ora` for the 19c home and the target host; set `local_listener`.
- Take a new level 0 backup of the 19c database. Backups of the 12.2 database cannot be applied to it.
- Leave `compatible` at the old value until the application team signs off (raising it is one-way).

## 10. Tests and switch

1. Connection test from the application servers and the data warehouse, and functional tests.
2. Check client versions: the 19c defaults can reject old password hashes (ORA-28040).
3. Go-live decision, then the DNS switch.
4. Only after the switch, and only when the old database can no longer write to the same systems:

⚠️ **Caution: this lets all scheduled jobs run on the new server, including jobs that write through database links.**

```sql
ALTER SYSTEM SET job_queue_processes=<original value> SCOPE=BOTH;
exec dbms_auto_task_admin.enable;
```

5. Lift the source freeze. Keep the source database and the 12.2 home as rollback for an agreed period, then delete the
   snapshot.

## Rollback

Before the switch: do not switch. The source is untouched; lift its freeze and restore its job settings.
On the target, revert the snapshot or restore from the backup files.
