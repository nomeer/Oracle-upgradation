# Troubleshooting notes

## ORA-12560: TNS:protocol adapter error (local `sqlplus / as sysdba`)

Almost always `ORACLE_SID` is not set in that window.

- In `cmd`: `set ORACLE_SID=<SID>`. In PowerShell `set X=Y` does nothing; use `$env:ORACLE_SID = "<SID>"`.
- Variables set this way last for one window. Permanent, for every new process:
  `setx ORACLE_SID <SID> /M` in an Administrator window, then open a new window.
- Do **not** make `ORACLE_HOME` or `PATH` permanent on a server with two Oracle homes, and never `setx` the PATH
  (it truncates at 1024 characters).
- Also check that the Windows service is running and that `sqlplus` comes from the same home as the database.

## `/ as sysdba` and the ORA_DBA group

The installer creates the local group `ORA_DBA`. Members can log in with `/ as sysdba` without a password, which gives full
control of the database. It is not compulsory for other users: a normal database user connects with a username and password
through the listener. Keep `SYSTEM` in the group; scheduled tasks run as SYSTEM. A user outside the group gets
`ORA-01031` once the SID is fixed.

## robocopy: ERROR 33, "another process has locked a portion of the file"

Seen on `.exe` and `.dll` files, not on large `.bkp` files. Likely antivirus scanning new files. `/COPY:D` skips the
attribute step that failed. A single zip copied without trouble. Verify file counts and sizes (or hashes) afterwards.

## RMAN messages that are harmless

| Message | Meaning |
|---|---|
| RMAN-06054 at the end of `RECOVER DATABASE` | Everything available was applied; the next log does not exist yet |
| RMAN-06908 / RMAN-06909 | Parallelism needs Enterprise Edition; use one channel |
| RMAN-06025 for old archive logs | Logs from before the backup that were never backed up |
| RMAN-07517 "header is corrupted" on a text file | RMAN tried to read a parameter file as a backup piece |
| ORA-01507 on SHUTDOWN from NOMOUNT | Nothing was mounted to dismount |
| ORA-32004 obsolete parameter | `sec_case_sensitive_logon`; AutoUpgrade flags it |

## Listener: ORA-12518, TNS-00534, Windows error 10022

Symptom: `lsnrctl status` is fine and the service is READY, `tnsping` works, but a TCP login fails with ORA-12518
(`TNS-00534: Failed to grant connection ownership to child`). A login through IPC worked.

Checked: no resource limits reached, Winsock catalog clean (Microsoft providers only), no excluded port ranges, one
adapter with a static address. The listener and the database ran under two different virtual service accounts.

Tried, with no confirmed effect in the project log: `USE_SHARED_SOCKET=TRUE` in the Oracle home registry key,
splitting the TCP and IPC addresses of the listener into separate `DESCRIPTION` blocks, binding to the IPv4 address,
and restarting both services.

**Record the root cause and the fix here when known.** Leads not followed up: running `tnslsnr.exe` interactively as an
administrator to test the service-account theory, and a Release Update (the base 19.3 release is old).

Related errors seen while testing: ORA-12514 right after a listener restart (wait, or `ALTER SYSTEM REGISTER;`), and
`lsnrctl status` without an alias failing with TNS-12541 when the listener is bound only to a specific address.

## Dangerous mistakes to avoid

- Setting `job_queue_processes` back to its normal value on a clone before go-live: scheduled jobs may write through
  database links to live systems. Keep it at 0.
- Running `DELETE OBSOLETE` while the retention policy is still `REDUNDANCY 1`: it keeps only the newest backup.
- A full RMAN backup to the drive that holds the datafiles and the recovery area, when free space is tight.
- Opening the restored database before the final catch-up: it ends the ability to apply more changes.
