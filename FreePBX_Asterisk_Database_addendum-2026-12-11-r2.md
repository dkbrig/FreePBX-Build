# FreePBX 17 / Asterisk 22 — Database and ODBC addendum

**Revision: 11 December 2026 | Production host: sip | Ubuntu 26.04.1 LTS**

Companion to the consolidated installation runbook dated 11 December 2026. This is a manual, non-vendor-certified Ubuntu deployment. The November installation history is partially recovered; the December 11 production checks and backup script are directly verified. Rebuild commands are reproducible procedures, not a claim of a complete verbatim historical transcript. Run mutating commands only on a fresh rebuild, never blindly on production. No passwords are included.

```mermaid
flowchart TD
    F[FreePBX PHP/PDO] -->|Loopback TCP 3306| U[freepbxuser]
    A[Asterisk CDR/CEL] --> O[unixODBC / MariaDB Connector]
    O -->|Unix socket| U
    B[Backup script as OS root] -->|Unix socket identity mapping| R[asterisk_backup]
    U --> M[MariaDB 11.8.6]
    R --> M
    M --> D[(asterisk)]
    M --> C[(asteriskcdrdb)]
    E[External TCP clients] -. No external listener .-> X[Unavailable]
```

## 1. Install MariaDB

Install the MariaDB server and client packages:

```bash
apt install mariadb-server mariadb-client
```

Enable and start MariaDB:

```bash
systemctl enable --now mariadb
```

Check the installed version and service status:

```bash
mariadb --version
systemctl status mariadb --no-pager
mariadb -u root -p -NBe "SELECT VERSION();"
ss -lntp | grep 3306 || true
```

The installed version for this system is MariaDB 11.8.6. MariaDB listens on `127.0.0.1:3306`.

Check the root database account:

```bash
mariadb -u root -p -e "SELECT VERSION(), USER(), CURRENT_USER();"
```

The root account was configured to use `mysql_native_password`.


### Administrative authentication and production baseline

During installation, root initially accepted an empty password. A strong password was set using `ALTER USER 'root'@'localhost' IDENTIFIED BY ...`; passwordless access was subsequently denied. This is recovered history, not a verbatim transcript. On a fresh host inspect authentication first; secure socket-only root authentication is also acceptable. Do not reset a working root account. `mariadb-secure-installation` was not run; equivalent account checks were performed manually.

```bash
mariadb --no-defaults --protocol=socket -u root -p
```

For a fresh host requiring the historical password-authentication model, use the following reconstructed procedure from the **Linux root Bash shell**, not the MariaDB prompt (exit the inspection session first). Do not run this against the existing production account. Ensure shell tracing is disabled and review database query/audit logging before submitting credentials.

#### Generate and store the root password

```bash
(
    set -e
    set +x
    umask 077
    set -o noclobber
    CRED_DIR=/root/asterisk-build-configs/credentials
    install -d -m 0700 -o root -g root "$CRED_DIR"
    openssl rand -hex 32 > "$CRED_DIR/mariadb_root"
    chmod 0600 "$CRED_DIR/mariadb_root"
)
```

This generates 256 bits of randomness encoded as 64 hexadecimal characters. The file contains only the password and a trailing newline. `noclobber` prevents overwriting an existing credential; if generation fails, stop and investigate before continuing.

#### Apply the saved password

```bash
(
    set -e
    set +x
    ROOTPASS=$(cat /root/asterisk-build-configs/credentials/mariadb_root)
    [[ "$ROOTPASS" =~ ^[0-9a-f]{64}$ ]] || {
        echo 'Invalid generated password format' >&2
        exit 1
    }
    mariadb --no-defaults --protocol=socket --user=root --password <<SQL
ALTER USER 'root'@'localhost' IDENTIFIED BY '${ROOTPASS}';
FLUSH PRIVILEGES;
SQL
    unset ROOTPASS
)
```

At the prompt, enter the **current** MariaDB root password (press Enter only if the initial password is empty). For an initially socket-authenticated root account, use `--skip-password` instead of `--password` if deliberately switching to password authentication. The unquoted heredoc expands the variable and passes SQL through standard input, not command-line arguments or interactive SQL history. Hexadecimal validation avoids SQL quoting problems. Server-side logging must still be considered. `FLUSH PRIVILEGES` is retained for historical consistency but is not required after `ALTER USER`.

If SQL execution fails, retain the generated file and investigate; do not regenerate it blindly. Verify the new login before considering setup complete. For the password-login check below, enter the new password from the protected file privately. Do not print it into shared logs or transcripts.

```bash
stat -c '%A %a %U:%G %n' \
    /root/asterisk-build-configs/credentials \
    /root/asterisk-build-configs/credentials/mariadb_root
```

Expected: directory `0700`, file `0600`, both owned by `root:root`.

Verify password login and, for this password-authenticated baseline, verify passwordless denial:

```bash
mariadb --no-defaults --protocol=socket -u root -p -e 'SELECT CURRENT_USER(), VERSION();'
mariadb --no-defaults --protocol=socket -u root --skip-password -e 'SELECT CURRENT_USER();'
echo "Exit status: $?"
```

December 11: password login succeeded; passwordless login returned ERROR 1045, exit 1. No anonymous or wildcard accounts were found. System accounts `mariadb.sys` and `mysql` are local; do not modify them blindly.

| Variable | Verified value |
|---|---|
| bind_address | 127.0.0.1 |
| port | 3306 |
| socket | /run/mysqld/mysqld.sock |
| character_set_server | utf8mb4 |
| collation_server | utf8mb4_uca1400_ai_ci |
| default_storage_engine | InnoDB |
| innodb_buffer_pool_size | 134217728 |
| max_allowed_packet | 16777216 |
| max_connections | 151 |
| skip_name_resolve | OFF |
| sql_mode | STRICT_TRANS_TABLES,ERROR_FOR_DIVISION_BY_ZERO,NO_AUTO_CREATE_USER,NO_ENGINE_SUBSTITUTION |

```bash
systemctl is-active mariadb
systemctl is-enabled mariadb
ss -lntp | grep ':3306'
ss -lx | grep mysqld.sock
mariadb -u root -p -e "SHOW VARIABLES WHERE Variable_name IN ('bind_address','port','socket','character_set_server','collation_server','default_storage_engine','innodb_buffer_pool_size','max_allowed_packet','max_connections','skip_name_resolve','sql_mode');"
```

Keep the listener on loopback. These are observed defaults/settings, not a mandate to override every variable.

## 2. MariaDB socket configuration

The socket used by this installation is:

```text
/run/mysqld/mysqld.sock
```

The ODBC DSN must use this path. The initial DSN configuration pointed to `/var/lib/mysql/mysql.sock`, which was incorrect for this installation.

The active socket was verified. The exact historical edits to `/etc/mysql/my.cnf` and `/etc/mysql/mariadb.cnf` are not established; do not change a working server socket just to match the DSN.

Verify the active socket:

```bash
mariadb -u root -p -NBe "SHOW VARIABLES LIKE 'socket';"
```

Expected value:

```text
/run/mysqld/mysqld.sock
```

## 3. Create the FreePBX databases and database accounts

The regular FreePBX installer source was reviewed during installation. Its root-based mode creates databases and an application password using `md5(uniqid())`; we chose manually prepared databases and a cryptographically random password instead. The installer was invoked with the dedicated account, not `--rootdb` or `--force`. The latter can drop databases. Both databases explicitly use `utf8mb4_unicode_ci`, distinct from the server default.

### Fresh rebuild procedure (reconstructed from recovered history and verified grants)

```bash
install -d -m 0700 -o root -g root /root/asterisk-build-configs/credentials
# Fresh install only; refuse to overwrite an existing password file.
(umask 077; set -o noclobber; openssl rand -hex 32 > /root/asterisk-build-configs/credentials/freepbx-db-password)
```

Stop if the password file already exists; use the existing validated credential on an existing system. Store the root password separately in `credentials/mariadb_root` with mode 0600. Both files were verified root:root 0600 and the directory 0700 on December 11. The historical `/root/freepbx-db-password` is obsolete and absent.

```bash
# Fresh databases only; no destructive DROP or password reset.
DBPASS=$(cat /root/asterisk-build-configs/credentials/freepbx-db-password)
# Validate that the generated secret is exactly 64 hexadecimal characters.
if [[ "$DBPASS" =~ ^[0-9a-f]{64}$ ]]; then
    mariadb --no-defaults --protocol=socket -u root -p <<SQL
CREATE DATABASE asterisk CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE DATABASE asteriskcdrdb CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
CREATE USER 'freepbxuser'@'127.0.0.1' IDENTIFIED BY '$DBPASS';
CREATE USER 'freepbxuser'@'localhost' IDENTIFIED BY '$DBPASS';
GRANT ALL PRIVILEGES ON asterisk.* TO 'freepbxuser'@'127.0.0.1';
GRANT ALL PRIVILEGES ON asteriskcdrdb.* TO 'freepbxuser'@'127.0.0.1';
GRANT ALL PRIVILEGES ON asterisk.* TO 'freepbxuser'@'localhost';
GRANT ALL PRIVILEGES ON asteriskcdrdb.* TO 'freepbxuser'@'localhost';
SQL
else
    echo 'Invalid generated password; stop and investigate.' >&2
fi
unset DBPASS
```

Check SQL success before continuing; a partially completed procedure must be reconciled, not blindly rerun. Do not enable shell tracing or SQL logging of secrets. The application accounts have no global privileges or grant option. Both use mysql_native_password in the observed baseline.

### Historical troubleshooting

Initially only the 127.0.0.1 account was created. A TCP test returned ERROR 1045 mentioning localhost. Name resolution was enabled; the error alone does not prove which grant matched or whether the password was correct. A new random password was generated during the original corrective session, both host accounts were established with the same password and database-specific grants, and a subsequent test succeeded as freepbxuser@localhost. The initial password file was mode 0644 and was corrected to 0600. Do not repeat password rotation on production merely to reproduce this history.

### Verify accounts and databases

```bash
mariadb --no-defaults --protocol=socket -u freepbxuser -p asterisk -e 'SELECT DATABASE(), CURRENT_USER(), VERSION();'
mariadb --no-defaults --protocol=tcp -h 127.0.0.1 -u freepbxuser -p asterisk -e 'SELECT DATABASE(), CURRENT_USER(), VERSION();'
mariadb -u root -p <<'SQL'
SELECT User, Host, plugin FROM mysql.user ORDER BY User,Host;
SELECT SCHEMA_NAME, DEFAULT_CHARACTER_SET_NAME, DEFAULT_COLLATION_NAME FROM information_schema.SCHEMATA WHERE SCHEMA_NAME IN ('asterisk','asteriskcdrdb');
SELECT GRANTEE, PRIVILEGE_TYPE, IS_GRANTABLE FROM information_schema.USER_PRIVILEGES WHERE GRANTEE LIKE '%freepbxuser%' OR GRANTEE LIKE '%asterisk_backup%';
SELECT GRANTEE, TABLE_SCHEMA, PRIVILEGE_TYPE, IS_GRANTABLE FROM information_schema.SCHEMA_PRIVILEGES WHERE TABLE_SCHEMA IN ('asterisk','asteriskcdrdb') ORDER BY GRANTEE,TABLE_SCHEMA,PRIVILEGE_TYPE;
SQL
```

December 11 confirmed both databases and both application host accounts, schema-level ALL privileges without grant option, and no table-specific grants. The backup account has only SELECT, SHOW VIEW and TRIGGER on both schemas (see backup section).

## 4. Install MariaDB Connector/ODBC

The Ubuntu `odbc-mariadb` package was not used. Instead, the official MariaDB Connector/ODBC 3.2.10 package for Ubuntu 26.04, x86_64, was installed.

Package archive:

```text
mariadb-connector-odbc-3.2.10-ubu26.04.tar.gz
```

The archive was extracted under:

```text
/root/mariadb-connector-odbc-3.2.10-ubu26.04
```

The installed driver is:

```text
/usr/local/lib/mariadb/libmaodbc.so
```

The authentication plugins are installed under:

```text
/usr/local/lib/mariadb/plugin/
```

The driver depends on the system MariaDB client library, `libmariadb.so.3`, supplied by the Ubuntu `libmariadb3` package.

Verify the driver and its dependencies:

```bash
ls -l /usr/local/lib/mariadb/libmaodbc.so
ldd /usr/local/lib/mariadb/libmaodbc.so
```

Check that the output does not contain any `not found` dependencies.

## 5. Install and configure unixODBC

The following unixODBC packages were installed:

```text
libodbc2
libodbccr2
libodbcinst2
unixodbc
unixodbc-common
unixodbc-dev
```

The `odbcinst` utility was also installed.

Verify the installation:

```bash
odbcinst -j
```

### Register the MariaDB ODBC driver

File:

```text
/etc/odbcinst.ini
```

Configuration:

```ini
[MySQL]
Description = MariaDB Connector/ODBC 3.2.10
Driver = /usr/local/lib/mariadb/libmaodbc.so
Threading = 0
```

The driver is registered under the name `MySQL` to match the DSN configuration.

Verify registration:

```bash
odbcinst -q -d
```

Expected driver entry:

```text
[MySQL]
```

### Configure the asteriskcdrdb DSN

File:

```text
/etc/odbc.ini
```

Configuration:

```ini
[MySQL-asteriskcdrdb]
Description=MySQL connection to 'asteriskcdrdb' database
driver=MySQL
server=localhost
database=asteriskcdrdb
Port=3306
Socket=/run/mysqld/mysqld.sock
option=3
Charset=utf8
```

Verify the DSN is registered:

```bash
odbcinst -q -s
```

Expected DSN:

```text
[MySQL-asteriskcdrdb]
```

## 6. Test the ODBC connection

Load the database password from the protected file and test the DSN:

```bash
DBPASS="$(cat /root/asterisk-build-configs/credentials/freepbx-db-password)"
isql -v MySQL-asteriskcdrdb freepbxuser "$DBPASS"
unset DBPASS
```

A successful connection displays an SQL prompt.

Run these queries at the `SQL>` prompt:

```sql
SELECT DATABASE();
SELECT VERSION();
```

The database query should identify `asteriskcdrdb`, and the version query should report MariaDB 11.8.6.

Exit:

```sql
quit
```

## 7. Configure Asterisk ODBC

FreePBX manages the generated ODBC configuration. Do not directly edit the generated file:

```text
/etc/asterisk/res_odbc_additional.conf
```

The main configuration file is:

```text
/etc/asterisk/res_odbc.conf
```

It includes the custom and generated configuration files:

```ini
#include res_odbc_custom.conf
#include res_odbc_additional.conf
```

The generated `res_odbc_additional.conf` contains the `asteriskcdrdb` connection. Its effective settings are:

```ini
[asteriskcdrdb]
enabled=>yes
dsn=>MySQL-asteriskcdrdb
pre-connect=>yes
max_connections=>5
username=>freepbxuser
password= <configured database password>
database=>asteriskcdrdb
```

The password is intentionally not reproduced here.

The custom file is:

```text
/etc/asterisk/res_odbc_custom.conf
```

It was left empty.

## 8. Configure CEL ODBC logging

File:

```text
/etc/asterisk/cel_odbc.conf
```

Configuration:

```ini
[cel]
connection=asteriskcdrdb
loguniqueid=yes
table=cel
usegmtime=no
#include cel_odbc_custom.conf
```

The `cdr_adaptive_odbc.so` module is preloaded in the Asterisk module configuration.

## 9. Restart Asterisk and verify ODBC

For a fresh rebuild or approved maintenance window only, after completing configuration, restart the current native FreePBX service:

```bash
systemctl restart freepbx
```

Check the ODBC connection from the Asterisk CLI:

```bash
asterisk -rx "odbc show"
```

The established connection reported:

```text
Name: asteriskcdrdb
DSN: MySQL-asteriskcdrdb
Number of active connections: 2 (out of 5)
Cache Usage: 2 cached out of 5
```

Check CEL status:

```bash
asterisk -rx "cel show status"
```

The expected status includes:

```text
CEL Logging: Enabled
CEL Event Subscriber: ODBC CEL backend
```

## 10. Database and ODBC configuration file summary

| File | Purpose |
|---|---|
| `/etc/mysql/my.cnf` | MariaDB configuration |
| `/etc/mysql/mariadb.cnf` | MariaDB configuration |
| `/root/asterisk-build-configs/credentials/freepbx-db-password` | Protected database password |
| `/etc/odbcinst.ini` | ODBC driver registration |
| `/etc/odbc.ini` | ODBC DSN definition |
| `/etc/asterisk/res_odbc.conf` | Main Asterisk ODBC configuration |
| `/etc/asterisk/res_odbc_custom.conf` | Custom ODBC configuration |
| `/etc/asterisk/res_odbc_additional.conf` | FreePBX-generated ODBC connection |
| `/etc/asterisk/cel_odbc.conf` | CEL ODBC backend configuration |

**Important:** FreePBX-generated configuration files should be managed through FreePBX rather than edited directly. Keep the database password out of documentation and protect the password file from unauthorized access.

## 11. Final verification checklist

- [ ] MariaDB service is enabled and running.
- [ ] MariaDB reports version 11.8.6.
- [ ] Databases `asterisk` and `asteriskcdrdb` exist.
- [ ] Database account `freepbxuser` exists.
- [ ] MariaDB socket is `/run/mysqld/mysqld.sock`.
- [ ] MariaDB Connector/ODBC driver is registered as `MySQL`.
- [ ] ODBC DSN `MySQL-asteriskcdrdb` is registered.
- [ ] `isql` successfully connects to `asteriskcdrdb`.
- [ ] Asterisk reports an active `asteriskcdrdb` ODBC connection.
- [ ] CEL logging is enabled and the ODBC CEL backend is subscribed.


## 12. Production validation — 11 December 2026

unixODBC packages and odbcinst: 2.3.14-1; libmariadb3: 1:11.8.6-5ubuntu0.1. Driver registration describes Connector/ODBC 3.2.10. Driver and six plugins are root:root 0755; ldd reports no missing libraries. Both ODBC ini files are root:root 0644 and contain no passwords. The DSN retains Charset=utf8; evaluate four-byte Unicode separately rather than silently changing it.

Reconstructed connector installation (verify vendor archive provenance and layout first):

```bash
apt install unixodbc unixodbc-dev odbcinst libmariadb3
cd /root
tar -xzf mariadb-connector-odbc-3.2.10-ubu26.04.tar.gz
cd mariadb-connector-odbc-3.2.10-ubu26.04
find . -name libmaodbc.so -o -name '*.so'
# Confirm paths below against actual archive before installing.
install -d /usr/local/lib/mariadb/plugin
install -m 0755 lib/mariadb/libmaodbc.so /usr/local/lib/mariadb/
install -m 0755 lib/mariadb/plugin/*.so /usr/local/lib/mariadb/plugin/
ldd /usr/local/lib/mariadb/libmaodbc.so
```

Perform this before DSN registration. Password arguments to isql and the FreePBX installer may be visible in process listings; use a trusted maintenance session and unset shell variables afterward.

`res_odbc.conf` resolves to `/var/www/html/admin/modules/core/etc/res_odbc.conf`. The custom file is empty. Generated ODBC/CEL files are asterisk:asterisk 0664; `/etc/asterisk` is 0775. The password-bearing `res_odbc_additional.conf` is readable by other local users under these mode bits. Review FreePBX regeneration and permission management before changing to 0640 or 0600. No hardening change was made.

```bash
asterisk -rx 'odbc show'
asterisk -rx 'module show like odbc'
asterisk -rx 'cdr show status'
asterisk -rx 'cel show status'
```

Two active/cached connections of five; seven ODBC modules running: cdr_adaptive_odbc, cdr_odbc, cel_odbc, func_odbc, res_config_odbc, res_odbc, res_odbc_transaction. CDR logging enabled with Adaptive ODBC and csv registered; cdr_manager suspended. CEL enabled with ODBC subscriber. Both tables InnoDB/utf8mb4_unicode_ci.

| Table | Rows | Oldest | Latest |
|---|---:|---|---|
| cdr | 312 | 2024-05-15 20:26:29 | 2026-12-11 13:26:55 |
| cel | 10694 | 2024-05-10 18:18:36 | 2026-12-11 13:27:43 |

```bash
mariadb --no-defaults --protocol=socket -u root -p <<'SQL'
SELECT TABLE_NAME, ENGINE, TABLE_COLLATION FROM information_schema.TABLES WHERE TABLE_SCHEMA='asteriskcdrdb';
SELECT COUNT(*), MIN(calldate), MAX(calldate) FROM asteriskcdrdb.cdr;
SELECT COUNT(*), MIN(eventtime), MAX(eventtime) FROM asteriskcdrdb.cel;
SELECT eventtype, COUNT(*) FROM asteriskcdrdb.cel GROUP BY eventtype ORDER BY COUNT(*) DESC;
SQL
```

Recent production records support functioning logging; a separately correlated controlled test call was not performed during this review. Repeat after rebuild.

## 13. Dedicated backup account and scheduled workflow

Exact verified account definition and equivalent grants (fresh rebuild only):

```sql
CREATE USER 'asterisk_backup'@'localhost' IDENTIFIED VIA unix_socket USING 'root';
GRANT SELECT, SHOW VIEW, TRIGGER ON asterisk.* TO 'asterisk_backup'@'localhost';
GRANT SELECT, SHOW VIEW, TRIGGER ON asteriskcdrdb.* TO 'asterisk_backup'@'localhost';
```

MariaDB 11.8 maps OS root to the restricted database account. No Linux asterisk_backup user or extra password is needed. Runtime test returned asterisk_backup@localhost for USER() and CURRENT_USER(), exit 0.

```bash
mariadb --no-defaults --protocol=socket --user=asterisk_backup --skip-password -e 'SELECT USER(), CURRENT_USER();'
```

```mermaid
flowchart TD
    T[nas-backup.timer daily 02:00] --> S[nas-backup.service root]
    S --> B[asterisk_db_backup.sh]
    B --> V[Private staging / gzip / SQLite / SHA256]
    V -->|Success| L[/var/backups/asterisk/database/]
    L --> R[/usr/local/sbin/rsync_backup.sh/]
    R --> N[/media/backup/sip/]
    B -->|Failure| X[Service fails; rsync not started]
```

The legacy `/usr/local/bin/rsync_backup.sh` is unused. Both production scripts in `/usr/local/sbin` are root:root 0750. Full rsync script was not supplied in this review; retain existing implementation, do not substitute a reconstructed script.

`/etc/systemd/system/nas-backup.timer`:

```ini
[Unit]
Description=Daily Asterisk and NAS Backup
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
AccuracySec=1min
Unit=nas-backup.service
[Install]
WantedBy=timers.target
```

`/etc/systemd/system/nas-backup.service`:

```ini
[Unit]
Description=Asterisk Database and NAS Filesystem Backup
Wants=network-online.target
After=network-online.target
RequiresMountsFor=/media/backup
[Service]
Type=oneshot
User=root
Group=root
UMask=0077
ExecStart=/usr/local/sbin/asterisk_db_backup.sh
ExecStart=/usr/local/sbin/rsync_backup.sh
TimeoutStartSec=1h
```

For rebuild, install scripts and units, prepare the private backup directory and verify the expected NAS mount before enabling the timer. Do not start a backup until paths and credentials are validated.

```bash
install -d -m 0700 -o root -g root /var/backups/asterisk/database
systemctl daemon-reload
systemctl enable --now nas-backup.timer
systemctl list-timers --all
```

December 11: database stage completed in one second; gzip, SQLite integrity and SHA256 checks passed. Files: asterisk.sql.gz 709542 bytes; asteriskcdrdb.sql.gz 183764; astdb.sqlite3 53248; SHA256SUMS 249; total 946803. NAS stage completed at 02:32:50, 14 directories successful, zero failures/skips, service exit 0. Destination /media/backup/sip. /usr/src consumed about 31 minutes. No root crontab.

```bash
systemctl show nas-backup.service -p Result -p ExecMainStatus
journalctl -u nas-backup.service --no-pager -n 100
(cd /var/backups/asterisk/database && sha256sum -c SHA256SUMS)
```

## 14. Recovery and security limitations

- Each MariaDB dump has a separate transaction snapshot; avoid concurrent schema changes. The script does not request routines or events; assess whether needed before relying on full logical recovery.
- Individual files are atomically renamed, not the entire backup set; manifest is published last. Verify the complete set before restore. Local files are overwritten; historical retention depends on external backup/snapshot policy, not verified here.
- The application dumps do not include database users/grants. A separate administrative export was performed November 28 using `mariadb-dump --no-defaults --protocol=socket --user=root --password --system=users` to a protected file. Repeat securely when account definitions change; review before restoring system users. Protect NAS/PBS copies containing credentials.
- Restore only to an isolated test instance first; validate checksum, decompress SQL and import into appropriately prepared databases, restore SQLite with Asterisk stopped and correct ownership, verify account grants, GUI, registrations and controlled CDR/CEL call. Full restore was not tested in this review.
- Generated password-file permissions and ODBC charset remain open hardening considerations. No production changes were made.

## Appendix A — Exact production database backup script

Captured December 11 from `/usr/local/sbin/asterisk_db_backup.sh`. Preserve mode 0750 root:root. This is the supplied script, not a newly generated replacement.

```bash
#!/usr/bin/env bash
#
# Back up FreePBX MariaDB databases and the Asterisk SQLite database.
# All databases are backed up online without stopping services.
#
# Run as root.
#

set -Eeuo pipefail
umask 077

export PATH=/usr/sbin:/usr/bin:/sbin:/bin
export LC_ALL=C

readonly BACKUP_DIR="/var/backups/asterisk/database"
readonly SQLITE_DB="/var/lib/asterisk/astdb.sqlite3"
readonly DB_USER="asterisk_backup"
readonly LOGFILE="/var/log/asterisk-db-backup.log"
readonly LOCKFILE="/run/lock/rsync-nas-backup.lock"

readonly -a DATABASES=(
    asterisk
    asteriskcdrdb
)

readonly -a BACKUP_FILES=(
    asterisk.sql.gz
    asteriskcdrdb.sql.gz
    astdb.sqlite3
    SHA256SUMS
)

STAGING=""
START_TIME=$SECONDS

# Require root privileges.
if [[ $EUID -ne 0 ]]; then
    echo "ERROR: This script must be run as root." >&2
    exit 1
fi

# Acquire the shared backup lock.
if ! exec 9>"$LOCKFILE"; then
    echo "ERROR: Unable to open lock file." >&2
    exit 1
fi

if ! flock -n 9; then
    echo "ERROR: Another backup process is running." >&2
    exit 1
fi

# Prepare the log file.
if ! touch "$LOGFILE" || ! chmod 0600 "$LOGFILE"; then
    echo "ERROR: Unable to prepare log file." >&2
    exit 1
fi

log() {
    printf '[%(%F %T)T] %s\n' -1 "$*" |
        tee -a "$LOGFILE"
}

die() {
    log "ERROR: $*" >&2
    exit 1
}

cleanup() {
    local rc=$?

    trap - EXIT

    if [[ -n "$STAGING" && -d "$STAGING" ]]; then
        rm -rf -- "$STAGING" || rc=1
    fi

    if (( rc != 0 )); then
        log "DATABASE BACKUP FAILED (exit code: $rc)"
    fi

    log "Elapsed time: $((SECONDS - START_TIME)) seconds"
    log "============================================================"

    exit "$rc"
}

trap cleanup EXIT
trap 'exit 130' INT
trap 'exit 143' TERM

log "============================================================"
log "Starting Asterisk database backup"
log "Hostname: $(hostname -s)"
log "Destination: $BACKUP_DIR"

# Verify required utilities.
for CMD in mariadb-dump sqlite3 gzip sha256sum \
           mktemp stat mv timeout; do

    command -v "$CMD" >/dev/null 2>&1 ||
        die "Required utility not found: $CMD"

done

# Verify the backup destination.
[[ -d "$BACKUP_DIR" && ! -L "$BACKUP_DIR" ]] ||
    die "Invalid backup directory: $BACKUP_DIR"

# Work relative to the opened directory to reduce
# exposure to replacement of its parent path.
cd -P -- "$BACKUP_DIR" ||
    die "Unable to enter backup directory"

[[ "$(pwd -P)" == "$BACKUP_DIR" ]] ||
    die "Unexpected physical backup directory"

[[ "$(stat -c '%u:%g:%a' .)" == "0:0:700" ]] ||
    die "Backup directory must be root:root with mode 0700"

# Verify the SQLite source.
[[ -f "$SQLITE_DB" && -r "$SQLITE_DB" && -s "$SQLITE_DB" ]] ||
    die "SQLite source database is missing or unreadable"

# Create a private staging directory on the same filesystem.
STAGING=$(mktemp -d .backup-staging.XXXXXXXX) ||
    die "Unable to create staging directory"

log "Created private staging directory"

# MariaDB dump options.
readonly -a DUMP_OPTS=(
    --no-defaults
    --protocol=socket
    --user="$DB_USER"
    --single-transaction
    --quick
    --skip-lock-tables
    --no-tablespaces
    --triggers
    --hex-blob
    --databases
)

# Back up each MariaDB database.
for DB in "${DATABASES[@]}"; do

    OUTPUT="${STAGING}/${DB}.sql.gz"

    log "Backing up MariaDB database: $DB"

    if ! (
        mariadb-dump "${DUMP_OPTS[@]}" "$DB" |
            gzip -c > "$OUTPUT"
    ) 2>>"$LOGFILE"; then
        die "MariaDB backup failed: $DB"
    fi

    [[ -s "$OUTPUT" ]] ||
        die "Empty MariaDB backup: $DB"

    gzip -t "$OUTPUT" 2>>"$LOGFILE" ||
        die "Compressed backup integrity check failed: $DB"

    log "SUCCESS: $DB ($(stat -c '%s' "$OUTPUT") bytes)"

done

# Back up the live Asterisk SQLite database.
log "Backing up Asterisk SQLite database"

if ! timeout 60s sqlite3 -readonly "$SQLITE_DB" \
    -cmd '.timeout 10000' \
    ".backup '${STAGING}/astdb.sqlite3'" \
    >>"$LOGFILE" 2>&1; then

    die "SQLite online backup failed"

fi

[[ -s "${STAGING}/astdb.sqlite3" ]] ||
    die "SQLite backup is empty"

# Validate the SQLite backup.
if ! INTEGRITY=$(
    sqlite3 -readonly "${STAGING}/astdb.sqlite3" \
        'PRAGMA integrity_check;' 2>>"$LOGFILE"
); then
    die "Unable to validate SQLite backup"
fi

[[ "$INTEGRITY" == "ok" ]] ||
    die "SQLite integrity check failed: $INTEGRITY"

log "SUCCESS: SQLite integrity check passed"
log "SQLite backup size: $(stat -c '%s' "${STAGING}/astdb.sqlite3") bytes"

# Generate and verify the checksum manifest.
log "Generating SHA256 checksum manifest"

if ! (
    cd -- "$STAGING" &&
        sha256sum \
            asterisk.sql.gz \
            asteriskcdrdb.sql.gz \
            astdb.sqlite3 > SHA256SUMS &&
        sha256sum -c SHA256SUMS
) >>"$LOGFILE" 2>&1; then
    die "Checksum generation or verification failed"
fi

log "SUCCESS: All SHA256 checksums verified"

# Ensure restrictive permissions before publication.
for FILE in "${BACKUP_FILES[@]}"; do
    chmod 0600 "${STAGING}/${FILE}" ||
        die "Unable to secure backup file: $FILE"
done

# Publish the validated backups.
# The checksum manifest is published last.
log "Publishing validated database backups"

for FILE in "${BACKUP_FILES[@]}"; do

    mv -fT -- "${STAGING}/${FILE}" "./${FILE}" ||
        die "Unable to publish backup file: $FILE"

done

# Verify the published backup files.
log "Verifying published backup files"

sha256sum -c SHA256SUMS >>"$LOGFILE" 2>&1 ||
    die "Published backup checksum verification failed"

# Display the backup summary.
log "-------------------- Backup Summary ------------------------"

TOTAL_BYTES=0

for FILE in "${BACKUP_FILES[@]}"; do

    SIZE=$(stat -c '%s' "$FILE")
    TOTAL_BYTES=$((TOTAL_BYTES + SIZE))

    log "$FILE: $SIZE bytes"

done

log "Total backup size: $TOTAL_BYTES bytes"
log "MariaDB databases backed up: ${#DATABASES[@]}"
log "SQLite databases backed up: 1"
log "DATABASE BACKUP COMPLETED SUCCESSFULLY"

exit 0
```
