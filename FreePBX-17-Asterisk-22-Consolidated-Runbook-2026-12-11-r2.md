# FreePBX 17 / Asterisk 22 installation runbook

**Ubuntu Server 26.04.1 LTS — consolidated revision, 11 December 2026**

Manual source installation for the `freepbx` lab server. This supersedes the earlier consolidated installation runbook; the revised database addendum is its detailed companion. It is a rebuild procedure, not a verbatim chronological transcript or a vendor-certified Ubuntu installation. Commands are intended for a root Bash shell on a fresh host unless indicated. Review each stage before proceeding; do not run the entire document as a script. Historical versions are reference points, not package holds. Reconstructed steps are explicitly identified. Never run `make samples` on an existing configured PBX.

Revision history: 24 November 2026 — consolidated installation baseline. 2 December 2026 — native FreePBX lifecycle management, legacy migration, runtime directory, restart/reboot evidence and operational procedures. The fresh-install bootstrap sequence is reconstructed; the native unit and existing-host migration were validated on the original host.

4 December 2026 — added build/configuration archive maintenance guidance (section 19.5); implemented and validated on sip, including NAS synchronization and obsolete-file cleanup. P2V details remain in the separate migration runbook.

11 December 2026 — reconciled MariaDB installation, account grants, credentials, ODBC, CDR/CEL and backup evidence. Detailed companion: [FreePBX_Asterisk_Database_addendum-2026-12-11.md](FreePBX_Asterisk_Database_addendum-2026-12-11.md).

## 1. Architecture and baseline

| Component | Observed baseline |
|---|---|
| OS | Ubuntu 26.04.1 LTS amd64, kernel 7.0.0-43-generic |
| Asterisk | 22.12.0, GCC 15.2.0, bundled PJPROJECT 2.17 |
| FreePBX framework | 17.0.33.4 |
| Core / PM2 / UCP | 17.0.18.54 / 17.0.3.4 / 17.0.10 |
| PHP | 8.3.36 from Sury; 8.3.37 candidate at capture |
| Apache | 2.4.66, MPM Event, proxy_fcgi |
| MariaDB | 11.8.6, local TCP and Unix socket |
| ODBC | unixODBC 2.3.14, MariaDB Connector/ODBC 3.2.10 |
| Node / npm / Corepack | 24.22.3 / 11.19.1 / 0.36.0 |
| Service model | Native freepbx.service (asterisk.service alias); native Apache, FPM, MariaDB units |

Apache workers and PHP-FPM workers run as asterisk. PHP-FPM executes FreePBX via a Unix socket; FreePBX communicates with Asterisk via AMI and configuration files, and with MariaDB via SQL. Asterisk uses ODBC for CDR/CEL. Node processes are managed by FreePBX PM2.

## 2. Prepare Ubuntu and build dependencies

Reconstructed ordering: the historical APT log installed Node and PHP before some Asterisk dependencies; this runbook builds Asterisk first. Verify network, hostname, DNS, time and available storage before proceeding.

```bash
cat /etc/os-release
uname -r
hostnamectl
ip -br address
ip route
timedatectl
df -h
apt update
apt upgrade
```

Install the recorded build dependencies (combined from the historical APT transactions):

```bash
apt install -y build-essential git curl wget subversion pkg-config \
 autoconf automake libtool libtool-bin bison flex uuid-dev libssl-dev \
 libncurses-dev libedit-dev libxml2-dev libjansson-dev libsqlite3-dev \
 libcurl4-openssl-dev libspeexdsp-dev libogg-dev libvorbis-dev libopus-dev \
 libsrtp2-dev libspandsp-dev libical-dev libneon27-dev unixodbc-dev \
 libasound2-dev libnewt-dev sqlite3 autoconf-archive binutils-dev \
 libcap-dev libcodec2-dev libfftw3-dev libgmime-3.0-dev libgsm1-dev \
 libldap2-dev libpopt-dev libresample1-dev libsndfile1-dev libsnmp-dev \
 libspeex-dev libunbound-dev liburiparser-dev libxslt1-dev xmlstarlet
apt install -y ca-certificates gnupg sudo lsb-base
```

Optional historical administration packages: `fastfetch lm-sensors vim htop sngrep net-tools aptitude nfs-common mutt patchelf`. They are not all build prerequisites. Do not purge unrelated packages simply because the historical log did so.

## 3. Asterisk service account

Equivalent reconstruction of the recorded account (do not hardcode UID 999 or GID 1001):

```bash
groupadd asterisk
useradd -r -d /var/lib/asterisk -g asterisk -s /usr/sbin/nologin asterisk
usermod -aG dialout,audio asterisk
id asterisk
getent passwd asterisk
```

## 4. Compile and install Asterisk

Download commands reconstructed; configure invocation and installation targets confirmed. Obtain and verify the release archive from the official Asterisk distribution before extracting.

```bash
cd /usr/local/src
wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-22.12.0.tar.gz
tar -xzf asterisk-22.12.0.tar.gz
cd asterisk-22.12.0
./configure
make menuselect
```

Use the exact saved `menuselect.makeopts` in Appendix A as the baseline. Save that appendix as a file and copy it into the configured source tree, then review with `make menuselect` and resolve any unavailable dependencies before building. MENUSELECT module category variables generally record exclusions, not enabled modules. Do not infer selected modules merely from library detection. Configure detected OpenSSL, Jansson, SpanDSP/T.38, Opus, SRTP and unixODBC; bundled PJPROJECT 2.17 was downloaded and patched. Optional missing dependencies were not fatal. The external Opus transcoder is not established by this log.

```bash
make -j"$(nproc)"
make install
make samples
# Do not run make config: FreePBX will own the persistent service.
```

Parallel build command is reconstructed. Preserve the source tree, configure logs and Menuselect file. Check `/usr/sbin/asterisk -V` and `ldd /usr/sbin/asterisk`.

For release-specific build archiving and future upgrades, see section 19.5.

## 5. Asterisk runtime and startup

Set the following in the existing `/etc/asterisk/asterisk.conf` sections (do not append duplicate sections):

```ini
[directories](!)
astcachedir => /var/cache/asterisk
astetcdir => /etc/asterisk
astmoddir => /usr/lib/asterisk/modules
astvarlibdir => /var/lib/asterisk
astdbdir => /var/lib/asterisk
astkeydir => /var/lib/asterisk
astdatadir => /var/lib/asterisk
astagidir => /var/lib/asterisk/agi-bin
astspooldir => /var/spool/asterisk
astrundir => /var/run/asterisk
astlogdir => /var/log/asterisk
astsbindir => /usr/sbin
[options]
runuser = asterisk
rungroup = asterisk
documentation_language = en_US
```

Reconstructed ownership commands for the observed layout:

```bash
mkdir -p /var/cache/asterisk /var/run/asterisk
chown -R asterisk:asterisk /etc/asterisk /var/lib/asterisk /var/spool/asterisk /var/log/asterisk /var/cache/asterisk /var/run/asterisk /usr/lib/asterisk/modules
chmod 0775 /etc/asterisk /var/spool/asterisk /var/log/asterisk /var/run/asterisk
chmod 0755 /var/lib/asterisk /usr/lib/asterisk/modules
```

Module ownership matches the observed FreePBX host, but writable executable modules increase the impact of an application compromise. Do not recursively change file modes. Keep secrets restricted.

Create the volatile runtime directory using tmpfiles (no legacy init script is needed):

```bash
cat > /etc/tmpfiles.d/asterisk.conf <<'EOF'
# Asterisk runtime directory
# Type Path          Mode User     Group    Age
d      /run/asterisk 0755 asterisk asterisk -
EOF
systemd-tmpfiles --create /etc/tmpfiles.d/asterisk.conf
stat -c '%A %a %U:%G %n' /run/asterisk
```

For a fresh installation, do not enable a persistent Asterisk service yet. The FreePBX installer needs a running Asterisk instance; use the temporary bootstrap in section 10. The native FreePBX service is installed after the framework is available. On an existing host, use the migration procedure in section 10.2 instead.

## 6. PHP 8.3 repository and APT policy

Do not install generic `php` or `php-cli` metapackages: Ubuntu defaults to PHP 8.5. The original repository bootstrap commands are unavailable. The following keyring bootstrap is reconstructed; verify the vendor's current distribution instructions and signing key provenance before installing.

```bash
cd /tmp
curl -fLO https://packages.sury.org/debsuryorg-archive-keyring.deb
# Verify provenance of the downloaded keyring package before proceeding.
dpkg -i debsuryorg-archive-keyring.deb
cat > /etc/apt/sources.list.d/php.list <<'EOF'
deb [signed-by=/usr/share/keyrings/debsuryorg-archive-keyring.gpg] https://packages.sury.org/php/ resolute main
EOF
cat > /etc/apt/preferences.d/sury-php <<'EOF'
# Default: deprioritize all packages from Sury
Package: *
Pin: origin "packages.sury.org"
Pin-Priority: 100

# Allow PHP 8.3 packages from Sury
Package: php8.3* libapache2-mod-php8.3* php-common
Pin: origin "packages.sury.org"
Pin-Priority: 600
EOF
apt update
apt-cache policy php php8.3 php8.3-cli php8.3-fpm php8.5 php-common php-pear apache2 openssl
```

Observed keyring package 2025.11.18; key file root:root 0644. PHP 8.3 and php-common have priority 600, Ubuntu packages normally 500, other Sury packages 100. Priority 100 is not a prohibition: inspect dependency resolution and upgrades. The pin does not block PHP 8.5 from Ubuntu. No version holds were used.

## 7. Install PHP and Node.js

```bash
php_packages=(php8.3-cli php8.3-fpm php8.3-common php8.3-opcache php8.3-curl php8.3-mysql php8.3-gd php8.3-mbstring php8.3-xml php8.3-zip php8.3-intl php8.3-bcmath php8.3-soap php8.3 php-pear apache2)
apt -s install "${php_packages[@]}"
# Review simulation: no PHP 8.5 or mod_php; no unexpected Sury libraries.
apt install "${php_packages[@]}"
php -v
update-alternatives --display php
php -m
```

PHP alternatives were in auto mode, only `/usr/bin/php8.3` registered (priority 83). Optional imagick, memcached and redis extensions were historically installed; omit unless needed. Redis was disabled later.

NodeSource bootstrap reconstructed; verify the vendor key before trusting it:

```bash
curl -fsSL https://deb.nodesource.com/gpgkey/nodesource-repo.gpg.key -o /tmp/nodesource.key
gpg --show-keys --with-fingerprint /tmp/nodesource.key
# Verify fingerprint against vendor documentation.
gpg --dearmor -o /usr/share/keyrings/nodesource.gpg /tmp/nodesource.key
chmod 0644 /usr/share/keyrings/nodesource.gpg
cat > /etc/apt/sources.list.d/nodesource.sources <<'EOF'
Types: deb
URIs: https://deb.nodesource.com/node_24.x
Suites: nodistro
Components: main
Architectures: amd64
Signed-By: /usr/share/keyrings/nodesource.gpg
EOF
for pkg in nodejs nsolid; do
  printf 'Package: %s\nPin: origin deb.nodesource.com\nPin-Priority: 600\n' "$pkg" > "/etc/apt/preferences.d/$pkg"
done
apt update
apt-cache policy nodejs
apt install nodejs
node --version
npm --version
npm list -g --depth=0
```

NodeSource priority 600 for nodejs and nsolid; do not install nsolid. FreePBX manages PM2 internally; no global PM2 installation is required.

## 8. Apache and PHP-FPM

Set `/etc/apache2/envvars`:

```bash
export APACHE_RUN_USER=asterisk
export APACHE_RUN_GROUP=asterisk
```

Retain the default port 80 virtual host and `/var/www/html` DocumentRoot. In `/etc/apache2/apache2.conf` set only the relevant directory block (recommended narrower change than historical global AllowOverride changes):

```apache
<Directory /var/www/>
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>
```

```bash
# If prefork is enabled, disable it before enabling event.
a2enmod mpm_event proxy_fcgi setenvif rewrite
a2enconf php8.3-fpm
chown -R asterisk:asterisk /var/www/html
chmod 0775 /var/www/html
```

If mod_php is present from a previous attempt, disable it, purge its package and disable prefork before enabling event. The packaged FPM handler uses `proxy:unix:/run/php/php8.3-fpm.sock|fcgi://localhost`. No Apache systemd override was used. AH00558 is a nonfatal ServerName warning; optionally set a global ServerName matching the host. The observed web interface uses HTTP; restrict access to trusted networks or configure HTTPS separately.

### 8.3 PHP-FPM configuration

File:

`/etc/php/8.3/fpm/php.ini`

The following values were configured:

```ini
max_execution_time = 30
memory_limit = 256M
upload_max_filesize = 120M
post_max_size = 128M
```

These are PHP-FPM settings. The CLI PHP configuration is separate:

```text
/etc/php/8.3/cli/php.ini
```

### 8.4 PHP-FPM pool configuration

File:

`/etc/php/8.3/fpm/pool.d/www.conf`

The configured pool:

```ini
[www]
user = asterisk
group = asterisk

listen = /run/php/php8.3-fpm.sock
listen.owner = asterisk
listen.group = asterisk
listen.mode = 0660

pm = dynamic
pm.max_children = 5
pm.start_servers = 2
pm.min_spare_servers = 1
pm.max_spare_servers = 3
```

Important details:

- PHP-FPM executes PHP as `asterisk:asterisk`.
- The FPM socket is owned by `asterisk:asterisk`.
- Socket permissions are `0660`.
- The pool uses dynamic process management.
- `pm.max_children = 5` is the current conservative setting.

### 8.5 Redis PHP extension

Redis is not installed or used by this server.

The PHP Redis extension was initially enabled, causing FreePBX to report that Redis was enabled but unavailable and that it was falling back to filesystem storage.

The extension was disabled:

```bash
phpdismod -v 8.3 redis
systemctl restart php8.3-fpm
```

Verify:

```bash
php -m | grep -i redis
php-fpm8.3 -i | grep -i redis
```

No output from these checks is expected when Redis is disabled in the respective PHP environments.

### 8.6 Restart and verify Apache/PHP-FPM

After configuration changes:

```bash
apache2ctl configtest
```

Expected:

```text
Syntax OK
```

Restart the services:

```bash
systemctl restart php8.3-fpm
systemctl restart apache2
```

Verify:

```bash
systemctl status php8.3-fpm --no-pager
systemctl status apache2 --no-pager

ss -lxnp | grep php8.3-fpm
```

---

## 9. MariaDB and ODBC prerequisites

### 9.1 Install MariaDB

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

### 9.2 MariaDB socket configuration

The socket used by this installation is:

```text
/run/mysqld/mysqld.sock
```

The ODBC DSN must use this path. The initial DSN configuration pointed to `/var/lib/mysql/mysql.sock`, which was incorrect for this installation.

The active socket is verified; exact historical server configuration edits are not established.

Verify the active socket:

```bash
mariadb -u root -p -NBe "SHOW VARIABLES LIKE 'socket';"
```

Expected value:

```text
/run/mysqld/mysqld.sock
```

### 9.3 Create the FreePBX databases and database accounts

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

### 9.4 Install MariaDB Connector/ODBC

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

### 9.5 Install and configure unixODBC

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

### 9.6 Test the ODBC connection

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

Reconstructed driver installation commands (after obtaining the verified vendor archive):

```bash
cd /root
tar -xzf mariadb-connector-odbc-3.2.10-ubu26.04.tar.gz
cd mariadb-connector-odbc-3.2.10-ubu26.04
apt install unixodbc unixodbc-dev odbcinst libmariadb3
install -d /usr/local/lib/mariadb/plugin
install -m 0755 lib/mariadb/libmaodbc.so /usr/local/lib/mariadb/
install -m 0755 lib/mariadb/plugin/*.so /usr/local/lib/mariadb/plugin/
ldd /usr/local/lib/mariadb/libmaodbc.so
```

Perform these commands before registering/testing the DSN above. Use the system libmariadb.so.3. Verify both socket and TCP access before installation. Both explicit host accounts are part of the verified baseline. Keep MariaDB bound to loopback. Password arguments in isql and the installer can be visible in process listings.


## 10. Install FreePBX 17

Regular archive confirmed by Bash history (HTTPS substituted for historical HTTP). The latest archive is mutable; retain the original archive and checksum if exact version reproduction is required.

```bash
cd /usr/local/src
wget https://mirror.freepbx.org/modules/packages/freepbx/freepbx-17.0-latest.tgz
tar -xzf freepbx-17.0-latest.tgz
cd freepbx
# Fresh installation only: start temporary Asterisk for the installer.
# Verify no other Asterisk instance is running first.
/usr/sbin/asterisk -U asterisk -G asterisk
asterisk -rx 'core show version'
DBPASS=$(cat /root/asterisk-build-configs/credentials/freepbx-db-password)
./install \
    --dbengine=mysql \
    --dbname=asterisk \
    --cdrdbname=asteriskcdrdb \
    --dbhost=127.0.0.1 \
    --dbport=3306 \
    --dbuser=freepbxuser \
    --dbpass="$DBPASS" \
    --user=asterisk \
    --group=asterisk \
    --webroot=/var/www/html
unset DBPASS
fwconsole chown
fwconsole reload
fwconsole ma list
```

Installer invocation is confirmed; surrounding verification commands are recommended. Review installer output before continuing. Use GUI Module Admin to install required modules, including core, framework, manager, certman, pm2, ucp, cdr, cel and voicemail, as appropriate. Do not blindly install all optional modules. Complete GUI administrator setup on the trusted network.

### 10.1 Native FreePBX systemd service (production standard)

Validated on `sip` on 2 December 2026. On a fresh installation, after the installer and required modules are ready, stop the temporary application environment with `fwconsole stop`. Verify that Asterisk and all PM2 applications have stopped; a residual PM2 daemon may require a targeted SIGTERM as described below. Do not start the native unit while an unmanaged instance is running.

```bash
cat > /etc/systemd/system/freepbx.service <<'EOF'
[Unit]
Description=FreePBX VoIP Server
Documentation=https://www.freepbx.org/

Wants=network-online.target
Requires=mariadb.service
After=network-online.target mariadb.service systemd-tmpfiles-setup.service

[Service]
Type=oneshot
RemainAfterExit=yes

User=root
Group=root
WorkingDirectory=/var/lib/asterisk

Environment="PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin"

ExecStart=/usr/sbin/fwconsole start
ExecStop=/usr/sbin/fwconsole stop
ExecReload=/usr/sbin/fwconsole reload

TimeoutStartSec=300
TimeoutStopSec=300

KillMode=control-group
LimitNOFILE=8192

[Install]
WantedBy=multi-user.target
Alias=asterisk.service
EOF
systemd-analyze verify /etc/systemd/system/freepbx.service
systemctl daemon-reload
systemctl enable freepbx.service
systemctl start freepbx.service
systemctl show freepbx.service asterisk.service -p Id -p Names -p FragmentPath -p UnitFileState
systemctl status freepbx.service --no-pager -l
systemd-cgls /system.slice/freepbx.service
```

Both service names must resolve to the same native unit. `active (exited)` is expected for this oneshot service; it is not proof of individual application health. `KillMode=control-group` cleans up remaining processes after the FreePBX stop hooks. MariaDB is ordered before FreePBX at startup and after it at shutdown; explicitly stopping MariaDB can also stop FreePBX, so verify and restore FreePBX after database maintenance. Apache and PHP-FPM remain independently managed.

### 10.2 Existing-host migration from legacy SysV startup

Historical root cause: after the November 30 reboot, the SysV Asterisk unit started the telephony daemon without FreePBX hooks. On December 1, missed-call FastAGI requests to 127.0.0.1:4573 failed with connection refused. A manual `fwconsole restart` restored the applications on December 2 but did not fix boot integration.

Use a maintenance window and confirm no active calls. Back up the old files and inspect their contents before removal. The following applies to the known legacy source installation, not arbitrary packaged Asterisk installations.

```bash
BACKUP="/root/freepbx-systemd-migration-$(date +%F-%H%M%S)"
mkdir -m 700 "$BACKUP"
cp -a /etc/init.d/asterisk /etc/default/asterisk /etc/systemd/system/asterisk.service.d "$BACKUP/"
systemctl cat asterisk.service > "$BACKUP/asterisk-unit.txt"
ls -l /etc/rc?.d/*asterisk > "$BACKUP/runlevels.txt"
asterisk -rx 'core show channels count'
fwconsole stop
```

Inspect remaining processes before proceeding:

```bash
ps -eo pid,ppid,user,args | grep -E '[s]afe_asterisk|[/]usr/sbin/asterisk|[P]M2|[f]astagi-server.js|[u]cp/node/index.js|[c]all-transfer-events.php'
```

If only the old FreePBX PM2 daemon remains, verify its applications are stopped using `fwconsole pm2 --list` (only while the daemon is known to exist). Send `kill -TERM PID` to that verified daemon PID, then confirm it exited and inspect `/var/lib/asterisk/.pm2/pm2.log`. Do not kill unrelated PM2 instances. On the tested host the daemon logged `Exited peacefully`.

```bash
systemctl stop asterisk.service
update-rc.d -f asterisk remove
rm /etc/init.d/asterisk /etc/default/asterisk
rm /etc/systemd/system/asterisk.service.d/limits.conf
rmdir /etc/systemd/system/asterisk.service.d
systemctl daemon-reload
```

Create the tmpfiles configuration in section 5 and install/enable/start the native unit in section 10.1. Do not leave two competing startup services. Retain the backup until acceptance. If rollback is required, stop and disable the native unit, remove its alias and unit file, restore the backed-up legacy files and runlevel links, reload systemd and start the legacy service; this restores the old behavior, including its incomplete FreePBX boot integration.

## 11. PHP-FPM filesystem integration

Apply only after all paths exist and the installer has created the FreePBX bootstrap files. `ProtectSystem=full` made `/etc` read-only in the FPM namespace despite correct Unix permissions. Preserve all other service protections.

```bash
ls -ld /etc/asterisk
ls -l /etc/freepbx.conf /etc/amportal.conf
mkdir -p /etc/systemd/system/php8.3-fpm.service.d
cat > /etc/systemd/system/php8.3-fpm.service.d/freepbx.conf <<'EOF'
[Service]
ReadWritePaths=/etc/asterisk
ReadWritePaths=/etc/freepbx.conf
ReadWritePaths=/etc/amportal.conf
EOF
systemctl daemon-reload
systemctl restart php8.3-fpm
systemctl show php8.3-fpm -p ProtectSystem -p ReadWritePaths
```

### 11.1 Required configuration files

The following configuration files are present:

```text
/etc/asterisk/
/etc/freepbx.conf
/etc/amportal.conf
```

The `/etc/asterisk` directory was established so FreePBX could read and write its Asterisk configuration.

The installation encountered earlier errors involving:

```text
ASTLOGDIR
Class "FreePBX" not found
```

These were resolved during the configuration-directory and FreePBX bootstrap work.

The PHP-FPM process runs as `asterisk`, allowing FreePBX to access the Asterisk configuration files under the configured ownership and permissions.

### 11.2 Verify the configuration files

```bash
ls -ld /etc/asterisk
ls -l /etc/freepbx.conf /etc/amportal.conf
```

Check the FreePBX configuration can be loaded as the Asterisk user:

```bash
runuser -u asterisk -- php -r '
require "/etc/freepbx.conf";
echo "FreePBX configuration loaded successfully\n";
'
```

Expected:

```text
FreePBX configuration loaded successfully
```

### 11.3 Use the FreePBX ConfigFile API

FreePBX-generated configuration should be changed through FreePBX itself whenever possible.

The following example loads the FreePBX environment and accesses the `modules.conf` configuration object:

```bash
runuser -u asterisk -- php -r '
require "/etc/freepbx.conf";

$config = \FreePBX::create()->ConfigFile("modules.conf");
'
```

This API was used for the module configuration changes described below.

---

## 12. Asterisk module configuration

### 12.1 Final modules.conf

File:

`/etc/asterisk/modules.conf`

The final configuration established during this installation is:

```ini
[modules]
autoload=yes
preload = pbx_config.so
preload = func_db.so
preload = res_odbc.so
preload = res_config_odbc.so
preload = cdr_adaptive_odbc.so
noload = chan_woomera.so
noload = pbx_gtkconsole.so
noload = pbx_kdeconsole.so
noload = app_intercom.so
noload = chan_modem.so
noload = chan_modem_bestdata.so
noload = chan_modem_i4l.so
noload = app_trunkisavail.so
noload = chan_alsa.so
noload = chan_oss.so
noload = app_directory_odbcstorage.so
noload = app_voicemail_odbcstorage.so
noload = chan_modem_aopen.so
noload = cdr_radius.so
noload = cel_radius.so
noload = cdr_mysql.so
noload = res_phoneprov.so
noload = res_config_ldap.so
noload = res_config_sqlite3.so
noload = res_clialiases.so
noload = chan_mgcp.so
noload = cdr_custom.so
noload = app_minivm.so
noload = cel_custom.so
noload = chan_sip.so
noload = res_mwi_external.so
noload = res_ari_mailboxes.so
noload = res_stasis_mailbox.so
noload = res_pjsip_phoneprov_provider.so
noload = res_hep_pjsip.so
noload = cdr_sqlite3_custom.so
noload = cel_sqlite3_custom.so
load = format_wav.so
load = format_pcm.so
load = res_musiconhold.so
```

### 12.2 Explanation of important module decisions

| Module / group | Configuration | Reason |
|---|---|---|
| `chan_sip.so` | Disabled | PJSIP is used instead of legacy chan_sip |
| `chan_local.so` | Preload removed | Local channels are built into Asterisk core since Asterisk 12; there is no separate loadable `chan_local.so` module in Asterisk 22 |
| `res_mwi_external.so` | Disabled | Conflicted with the voicemail provider registered by `app_voicemail` |
| `cdr_sqlite3_custom.so` | Disabled | SQLite CDR backend is not used |
| `cel_sqlite3_custom.so` | Disabled | SQLite CEL backend is not used |
| `res_ari_mailboxes.so` | Disabled | Not required for this installation |
| `res_stasis_mailbox.so` | Disabled | Not required for this installation |
| `res_pjsip_phoneprov_provider.so` | Disabled | PJSIP phone provisioning provider is not required |
| `res_hep_pjsip.so` | Disabled | HEP/PJSIP integration is not used |
| `cdr_adaptive_odbc.so` | Preloaded | ODBC-based CDR integration |
| `res_odbc.so` | Preloaded | ODBC support |
| `res_config_odbc.so` | Preloaded | ODBC realtime configuration support |
| `format_wav.so` | Explicitly loaded | WAV format support |
| `format_pcm.so` | Explicitly loaded | PCM format support |
| `res_musiconhold.so` | Explicitly loaded | Music-on-hold support |

### 12.3 Remove the obsolete chan_local preload

The FreePBX-generated configuration originally contained a preload entry for `chan_local.so`.

Remove it through the FreePBX API:

```bash
runuser -u asterisk -- php -r '
require "/etc/freepbx.conf";

\FreePBX::create()->ConfigFile("modules.conf")->removeEntry(
    "modules",
    "preload",
    "chan_local.so"
);
'
```

### 12.4 Disable the conflicting external MWI provider

The following error occurred:

```text
Voicemail provider already registered by res_mwi_external.
app_voicemail declined to load.
```

Disable the external MWI provider through the FreePBX API:

```bash
runuser -u asterisk -- php -r '
require "/etc/freepbx.conf";

\FreePBX::create()->ConfigFile("modules.conf")->addEntry(
    "modules",
    "noload=res_mwi_external.so"
);
'
```

### 12.5 Disable SQLite CDR/CEL modules

SQLite is not being used for CDR or CEL storage.

Add the following entries through the FreePBX API:

```bash
runuser -u asterisk -- php -r '
require "/etc/freepbx.conf";

$config = \FreePBX::create()->ConfigFile("modules.conf");

$config->addEntry("modules", "noload=cdr_sqlite3_custom.so");
$config->addEntry("modules", "noload=cel_sqlite3_custom.so");
'
```

### 12.6 Apply module changes

Restart Asterisk after module-loading changes:

```bash
systemctl restart freepbx
```

Verify service status:

```bash
systemctl status freepbx --no-pager
```

Inspect module loading:

```bash
asterisk -rx "module show"
```

Check individual modules as needed:

```bash
asterisk -rx "module show like res_odbc"
asterisk -rx "module show like cdr_adaptive_odbc"
asterisk -rx "module show like app_voicemail"
asterisk -rx "module show like res_mwi_external"
```

---

## 13. Voicemail configuration

A voicemail configuration warning was encountered:

```text
maxsilence should be less than minsecs
```

The values were corrected through the FreePBX GUI.

The resulting values are:

```ini
maxsilence=1
minsecs=2
```

These values satisfy the requirement that `maxsilence` be less than `minsecs`.

Verify the values in the generated voicemail configuration if needed:

```bash
grep -nE '^(maxsilence|minsecs)=' /etc/asterisk/voicemail.conf
```

Use the FreePBX GUI to make future changes rather than editing generated configuration directly.

---

## 14. FreePBX and Asterisk operational verification

### 14.1 Verify installed versions

```bash
asterisk -rx "core show version"
fwconsole --version
php -v
apache2 -v
mariadb --version
```

Expected principal versions:

```text
Asterisk 22.12.0
FreePBX 17.0.33.4
PHP 8.3
Apache 2.4.66
MariaDB 11.8.6
```

### 14.2 Verify services

```bash
systemctl is-active freepbx
systemctl is-active apache2
systemctl is-active php8.3-fpm
systemctl is-active mariadb
```

All four should return:

```text
active
```

Check whether services are enabled at boot:

```bash
systemctl is-enabled freepbx
systemctl is-enabled apache2
systemctl is-enabled php8.3-fpm
systemctl is-enabled mariadb
```

### 14.3 Verify FreePBX framework

```bash
fwconsole --version
fwconsole ma list
```

The second command displays installed FreePBX modules and their statuses.

### 14.4 Verify Asterisk configuration and channels

```bash
asterisk -rx "core show settings"
asterisk -rx "core show channels"
asterisk -rx "pjsip show endpoints"
```

### 14.5 Verify CDR/CEL and ODBC

```bash
asterisk -rx "odbc show"
asterisk -rx "cel show status"
```

### 14.6 Review recent service logs

Asterisk:

```bash
journalctl -u freepbx -n 100 --no-pager
```

Apache:

```bash
journalctl -u apache2 -n 100 --no-pager
```

PHP-FPM:

```bash
journalctl -u php8.3-fpm -n 100 --no-pager
```

MariaDB:

```bash
journalctl -u mariadb -n 100 --no-pager
```

---

## 15. Asterisk ODBC and CEL integration

### 15.1 Configure Asterisk ODBC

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

### 15.2 Configure CEL ODBC logging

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

### 15.3 Restart Asterisk and verify ODBC

After correcting the DSN and completing the ODBC configuration, restart Asterisk:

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

### 15.4 Database and ODBC configuration file summary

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

### 15.5 Production validation and backup integration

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

#### Backup workflow Dedicated backup account and scheduled workflow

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

#### Recovery limitations Recovery and security limitations

- Each MariaDB dump has a separate transaction snapshot; avoid concurrent schema changes. The script does not request routines or events; assess whether needed before relying on full logical recovery.
- Individual files are atomically renamed, not the entire backup set; manifest is published last. Verify the complete set before restore. Local files are overwritten; historical retention depends on external backup/snapshot policy, not verified here.
- The application dumps do not include database users/grants. A separate administrative export was performed November 28 using `mariadb-dump --no-defaults --protocol=socket --user=root --password --system=users` to a protected file. Repeat securely when account definitions change; review before restoring system users. Protect NAS/PBS copies containing credentials.
- Restore only to an isolated test instance first; validate checksum, decompress SQL and import into appropriately prepared databases, restore SQLite with Asterisk stopped and correct ownership, verify account grants, GUI, registrations and controlled CDR/CEL call. Full restore was not tested in this review.
- Generated password-file permissions and ODBC charset remain open hardening considerations. No production changes were made.


## 16. Node processes, AMI and boot verification

```bash
fwconsole pm2 --list
asterisk -rx 'manager show connected'
ss -lntp | grep -E ':(5038|8001|8003)\b'
```

Observed PM2 processes: core-calltransfer-monitor, core-fastagi and ucp, all online with zero restarts. AMI should be bound to 127.0.0.1:5038 for this local-only architecture. The UCP module created a dedicated ucp_events account; verify local access without exposing credentials.

### 16.1 Restart and reboot acceptance

Check no calls are active before restarting. The alias is deliberately tested to preserve compatibility with existing certificate deployment automation.

```bash
asterisk -rx 'core show channels count'
systemctl restart asterisk.service
systemctl status freepbx.service --no-pager -l
systemd-cgls /system.slice/freepbx.service
ss -lntp | grep ':4573'
fwconsole pm2 --list
tail -60 /var/lib/asterisk/.pm2/pm2.log
journalctl -u freepbx.service --since '5 minutes ago' --no-pager
```

Reboot during a maintenance window (`systemctl reboot`), reconnect, then verify:

```bash
systemctl --failed
systemctl is-enabled freepbx.service
systemctl status freepbx.service --no-pager -l
systemd-cgls /system.slice/freepbx.service
stat -c '%A %a %U:%G %n' /run/asterisk
ss -lntp | grep ':4573'
fwconsole pm2 --list
asterisk -rx 'core show uptime'
asterisk -rx 'pjsip show contacts'
asterisk -rx 'pjsip show registrations'
asterisk -rx 'iax2 show peers'
systemctl is-active mariadb apache2 php8.3-fpm
systemd-analyze critical-chain freepbx.service
journalctl -b -1 -u freepbx.service --no-pager | tail -40
journalctl -b -u freepbx.service --no-pager
```

Check the cgroup and listener before querying PM2; a PM2 CLI invocation may start an absent daemon and obscure a boot failure. On UPS-equipped hosts also check `systemctl is-active nut-monitor.service`.

### 16.2 Recorded validation — 2 December 2026

- Initial startup and alias restart succeeded; restart took 42 seconds (12 shutdown, 30 startup). All six PIDs changed; PM2 logged `Exited peacefully` without manual intervention.
- Reboot succeeded with no failed units. All six processes were in `/system.slice/freepbx.service`, all three PM2 apps online with zero restarts, FastAGI listening on 127.0.0.1:4573.
- Nine PJSIP contacts available, three external registrations registered, IAX2 peer online at 5 ms. MariaDB, Apache, PHP-FPM and NUT monitor active. User subsequently reported all was good; individual call-test traces were not supplied.
- MariaDB startup completed approximately 21.946 seconds into boot; FreePBX activation took 39.049 seconds. Previous boot journal recorded successful service deactivation. `stty: standard input: Inappropriate ioctl for device` appeared during interactive shutdown prompts under systemd; no failure or timeout was observed. No change made to suppress it.
- Runtime directory was recreated with correct ownership; observed mode after FreePBX startup was 0775 rather than tmpfiles' 0755. Exact source of the change was not established; no corrective change required.
- Actual UPS-triggered shutdown was not tested; normal reboot validates the application shutdown path, not the entire UPS sequence.

### 16.3 Resource limits

`systemctl show freepbx -p LimitNOFILE -p LimitNOFILESoft` reports 8192 for both. On the tested host `/usr/sbin/safe_asterisk` calculates MAXFILES from half of fs.file-max when unset, caps it at 1048576 and calls `ulimit -n`. Running as root it raised both limits for itself and Asterisk to 1048576; PM2 and its three applications retained 8192. No changes to safe_asterisk or PAM limits were needed.

```bash
pid=$(pgrep -xo asterisk)
grep 'Max open files' /proc/"$pid"/limits
asterisk -rx 'core show settings' | grep -i 'Maximum open file'
```

## 17. Conditional AppArmor correction

Earlier troubleshooting established recurring `who` profile denials for /etc/nsswitch.conf and /etc/passwd. If reproduced, verify the profile includes the local override and the nameservice-strict abstraction exists, then apply the observed correction:

```bash
mkdir -p /etc/apparmor.d/local
# Merge with existing local rules rather than overwriting them.
printf '%s\n' 'include <abstractions/nameservice-strict>' >> /etc/apparmor.d/local/who
chmod 0644 /etc/apparmor.d/local/who
apparmor_parser -r /etc/apparmor.d/who
journalctl -k --since '10 minutes ago' | grep -E 'apparmor.*(DENIED|profile_replace)'
```

Add the include only once. AppArmor remains enforced. No reboot required for this fix.

## 18. Recommended functional acceptance tests

The following tests provide a useful final check after the configuration work.

### 18.1 Web interface

- Open the FreePBX administration interface.
- Log in successfully.
- Navigate between the major administration pages.
- Confirm there are no PHP fatal errors or blank pages.
- Confirm Apache and PHP-FPM remain active.

### 18.2 FreePBX configuration writes

- Make a harmless test configuration change through the GUI.
- Apply the configuration.
- Confirm FreePBX completes the reload successfully.
- Verify the relevant generated Asterisk configuration is updated.

### 18.3 Asterisk

- Confirm Asterisk starts without module-loading failures.
- Confirm PJSIP endpoints load.
- Confirm voicemail loads.
- Confirm music on hold and WAV/PCM format modules load.

### 18.4 Database and ODBC

- Confirm `isql` can connect to `MySQL-asteriskcdrdb`.
- Confirm Asterisk reports an active ODBC connection.
- Place a test call.
- Confirm the expected CDR and CEL records are written to MariaDB.

For example, after a test call, inspect the database:

```bash
mariadb -u root -p asteriskcdrdb
```

Then:

```sql
SELECT calldate, src, dst, disposition
FROM cdr
ORDER BY calldate DESC
LIMIT 10;

SELECT eventtype, eventtime, cid_num, exten
FROM cel
ORDER BY eventtime DESC
LIMIT 10;
```

Exit:

```sql
EXIT;
```

---

## 19. Important maintenance notes

### 19.1 Generated versus custom configuration

FreePBX owns and regenerates many files under `/etc/asterisk`.

Avoid manually editing generated files such as:

```text
/etc/asterisk/res_odbc_additional.conf
```

For FreePBX-managed configuration, use:

- The FreePBX GUI
- The FreePBX `ConfigFile` API
- Supported `*_custom.conf` files

### 19.2 Restarting services

After changing PHP-FPM settings:

```bash
systemctl restart php8.3-fpm
```

After changing Apache configuration:

```bash
apache2ctl configtest
systemctl restart apache2
```

After changing Asterisk module-loading configuration:

```bash
systemctl restart freepbx
```

After changing MariaDB configuration:

```bash
systemctl restart mariadb
```

Use `systemctl start|stop|restart|reload freepbx` for routine lifecycle operations; the `asterisk.service` alias remains valid. Do not use direct `fwconsole start`, `stop` or `restart` for routine management outside the unit. Other administrative fwconsole commands remain appropriate. Restarting MariaDB may stop FreePBX due to Requires=; check and start FreePBX afterward if needed. Schedule restarts around active calls.

### 19.3 Database password handling

The FreePBX database password is stored in:

```text
/root/asterisk-build-configs/credentials/freepbx-db-password
```

Keep the file restricted:

```bash
chmod 600 /root/asterisk-build-configs/credentials/freepbx-db-password
```

Do not copy the password into this runbook.

### 19.4 ODBC driver maintenance

The ODBC driver is installed outside the Ubuntu package-managed library directories:

```text
/usr/local/lib/mariadb/libmaodbc.so
```

When upgrading the driver, verify:

1. The new driver file exists.
2. Its dependencies resolve with `ldd`.
3. `/etc/odbcinst.ini` points to the intended driver.
4. The DSN in `/etc/odbc.ini` still works.
5. Asterisk can establish its ODBC connection.

### 19.5 Build artifacts and configuration archive (4 December 2026)

Implemented and validated on production `sip`, Proxmox VM 107. The archive originated on the physical server. Keep it separate from live configuration and source trees.

```text
/root/asterisk-build-configs/
├── README.md
├── builds/asterisk-22.12.0/
│   ├── .lastclean
│   ├── .version
│   ├── build-environment.txt
│   ├── config.log
│   ├── config.status
│   ├── configure-command.txt
│   ├── installed-packages.tsv
│   ├── linked-libraries.txt
│   ├── loaded-modules.txt
│   ├── makeopts
│   ├── menuselect.makeopts
│   └── SHA256SUMS
├── certificates/
│   ├── letsencrypt-20261124/
│   └── self-signed-20261124/
├── configuration/logrotate/
│   ├── logrotate-asterisk.custom
│   └── logrotate-asterisk.orig
├── credentials/
│   ├── freepbx-db-password
│   └── mariadb_root
└── dependencies/
    └── mariadb-connector-odbc-3.2.10-ubu26.04.tar.gz
```

All directories are root:root 0700; all regular files root:root 0600. Approximately 6 MB total. Certificate directories contain the corresponding certificate and private key. No source tarball or separate upgrade history is retained in this archive by operator choice. `/root/IncrediblePBX2026.sh` and `/root/asterisk_notes` remain in place. The original source tree and download under `/usr/local/src` were not removed.

#### Credentials and original build evidence

The authoritative FreePBX password is `credentials/freepbx-db-password`; the old `/root/freepbx-db-password` file and temporary compatibility symlink are absent. The obsolete differing archived password was removed after authentication testing. Both current credentials were validated on December 4: FreePBX via TCP 127.0.0.1 and MariaDB root via Unix socket (root@localhost, mysql_native_password). No database password changes were required. A limited search of operational scripts, systemd and cron found no references to the old path; this is not an exhaustive search of every file.

The original November 17 config.log and menuselect.makeopts matched the source tree byte for byte. config.status, makeopts, .version and .lastclean were recovered from that tree. `./config.status --config` returned no arguments, consistent with the recorded `./configure` invocation; this does not establish historical environment variables. The environment, package, loaded-module and linked-library inventories were captured December 4 after P2V, not at original compilation time.

#### Future release maintenance

Use a new version-specific directory for each release. Review release notes, dependency and third-party codec compatibility, verify PBS and database backups, and schedule downtime. Configure the new source tree, use the prior menuselect.makeopts only as a starting point, review module choices with `make menuselect`, and preserve the new selection independently. Never reuse generated config.status or makeopts across releases, overwrite historical records, or run `make samples` on production. Capture actual configure invocation, build metadata and runtime inventory; label retrospective captures with their actual date. Validate service health, registrations, IAX2, ODBC, CDR/CEL and test calls after installation. Record significant maintenance in the consolidated runbook rather than a separate upgrade-history file.

To generate a manifest in a new completed release directory, run from that directory:

```bash
umask 077
find . -maxdepth 1 -type f ! -name SHA256SUMS -print0 |
    sort -z | xargs -0 sha256sum > SHA256SUMS
sha256sum -c SHA256SUMS
```

Checksums establish local integrity, not upstream authenticity. Verify upstream source provenance when downloading future releases.

#### Backup and final acceptance

Nightly NAS backup includes `/root`; weekly PBS VM backups also cover the archive. On December 4 at 12:48:06 CST the production NAS service completed with 14 successful directories, zero failures or skips, 232 seconds rsync elapsed. All 11 build artifacts passed SHA-256 checks locally and on NAS. The obsolete NAS version directory and standalone menuselect, original logrotate, ODBC archive and password copies were removed. The updated README was synchronized separately. Final `diff -qr` returned no differences and both standalone password paths were confirmed absent. Ownership and mode checks passed before the final README synchronization. No production service restart or reboot was required.

```bash
A=/root/asterisk-build-configs
N=/media/backup/sip/root/asterisk-build-configs
findmnt -rn --mountpoint /media/backup --source 192.168.48.246:/mnt/data_pool/linux_backups --types nfs,nfs4
(cd "$A/builds/asterisk-22.12.0" && sha256sum -c SHA256SUMS)
(cd "$N/builds/asterisk-22.12.0" && sha256sum -c SHA256SUMS)
diff -qr "$A" "$N"
```

Confirm the expected mount before NAS operations. The rsync backup intentionally omits --delete; remove obsolete copies only after verifying replacements. Historical snapshots may retain old credentials. Restrict NAS and PBS access; do not publish the archive to Git or expose credentials or private keys. The archive supplements rather than replaces logical database, native FreePBX and VM backups. See the separate P2V migration runbook for recovery procedures and limitations.

---

## 20. Final configuration checklist

Use this checklist after a rebuild or major maintenance operation.

- [ ] Ubuntu Server 26.04.1 LTS installed and updated.
- [ ] Asterisk 22.12.0 installed.
- [ ] FreePBX 17.0.33 installed.
- [ ] PHP 8.3 installed.
- [ ] Apache uses MPM Event.
- [ ] Apache uses `proxy_fcgi` and PHP-FPM.
- [ ] No mod_php module is loaded.
- [ ] PHP-FPM runs as `asterisk:asterisk`.
- [ ] PHP-FPM socket is `/run/php/php8.3-fpm.sock`.
- [ ] PHP-FPM upload and memory settings are correct.
- [ ] Redis PHP extension is disabled.
- [ ] MariaDB 11.8.6 is active and listening locally.
- [ ] `asterisk` and `asteriskcdrdb` databases exist.
- [ ] MariaDB Connector/ODBC 3.2.10 is installed.
- [ ] ODBC driver is registered as `MySQL`.
- [ ] `MySQL-asteriskcdrdb` DSN connects successfully.
- [ ] Asterisk ODBC connection is active.
- [ ] CEL ODBC backend is enabled.
- [ ] FreePBX can read and write `/etc/asterisk`.
- [ ] `chan_sip.so` is disabled.
- [ ] `chan_local.so` preload is removed.
- [ ] `res_mwi_external.so` is disabled.
- [ ] SQLite CDR/CEL modules are disabled.
- [ ] Required ODBC and media modules load.
- [ ] Voicemail settings are `maxsilence=1` and `minsecs=2`.
- [ ] FreePBX GUI login and configuration reload work.
- [ ] Native FreePBX unit enabled; alias resolves to the same unit; no legacy startup service.
- [ ] Runtime directory recreated after reboot; all six processes in FreePBX cgroup.
- [ ] All PM2 apps online; FastAGI listening on loopback port 4573.
- [ ] Alias restart and reboot pass; verify inbound, outbound and intentionally unanswered calls.
- [ ] Test call produces expected CDR/CEL database records.

---

## 21. Rebuild acceptance and evidence limitations

- Confirm PHP 8.3 only, APT priorities and simulated upgrades; third-party repository priority 100 is not an absolute block.
- Verify Asterisk process health and actual limits after reboot, not just systemd status.
- Verify all three PM2 processes and FastAGI after reboot; automatic startup was validated on sip on 2 December 2026 (section 16). Repeat on each rebuild.
- Verify GUI login, configuration write and reload, PJSIP registration and two-way test call.
- Verify actual CDR and CEL rows after a test call. December 11 production CDR/CEL records and ODBC connectivity were verified; a separately correlated controlled test call remains a rebuild acceptance test.
- Review service and Asterisk logs; optional proprietary G.729/G.723 codecs and their executable-stack compatibility are outside the baseline.
- Back up configuration, databases, source archives and Menuselect file. Protect secrets and private keys; test restore separately.

Evidence: original installation runbook, database addendum, config.log, configure.log, menuselect.makeopts, APT history.log, repository policy capture and subsequent server command outputs. The initial SQL history was partially recovered and reconciled with verified production grants; exact verbatim initial SQL and some intermediate commands remain unavailable. Missing repository bootstrap and exact parallel build invocation are reconstructed, not claimed as historical facts. This consolidated procedure has not been executed on a second clean host. The original source archive and package versions may no longer be available; verify downloads and dependency resolution before use.

## Appendix A — exact saved Asterisk Menuselect configuration

Save the following as `menuselect.makeopts` (without Markdown fences). It is specific to Asterisk 22.12.0 and the recorded build environment.

```makefile
MENUSELECT_ADDONS=chan_mobile chan_ooh323 format_mp3 res_config_mysql 
MENUSELECT_APPS=app_flash app_skel app_speech_utils app_voicemail_imap app_voicemail_odbc app_ivrdemo app_jack app_saycounted app_statsd app_adsiprog app_getcpeid app_meetme 
MENUSELECT_BRIDGES=binaural_rendering_in_bridge_softmix 
MENUSELECT_CDR=cdr_beanstalkd cdr_pgsql cdr_radius cdr_tds 
MENUSELECT_CEL=cel_custom cel_beanstalkd cel_pgsql cel_radius cel_tds 
MENUSELECT_CHANNELS=chan_dahdi chan_motif chan_console chan_unistim 
MENUSELECT_CODECS=codec_dahdi codec_silk codec_siren7 codec_siren14 codec_g729a 
MENUSELECT_FORMATS=
MENUSELECT_FUNCS=
MENUSELECT_PBX=pbx_ael pbx_lua 
MENUSELECT_RES=res_aeap res_mwi_external_ami res_pjsip_pidf_digium_body_supplement res_pjsip_pidf_eyebeam_body_supplement res_pjsip_stir_shaken res_speech_aeap res_stasis_test res_stir_shaken res_timing_dahdi res_xmpp res_ael_share res_calendar res_calendar_caldav res_calendar_ews res_calendar_exchange res_calendar_icalendar res_chan_stats res_cliexec res_config_ldap res_config_pgsql res_corosync res_endpoint_stats res_hep_rtcp res_pjsip_aoc res_prometheus res_remb_modifier res_smdi res_snmp res_statsd res_timing_kqueue res_adsi res_digium_phone res_pjsip_config_sangoma ENABLE_SRTP_AES_192 ENABLE_SRTP_AES_256 ENABLE_SRTP_AES_GCM 
MENUSELECT_TESTS=test_abstract_jb test_acl test_aeap test_aeap_speech test_aeap_transaction test_aeap_transport test_amihooks test_aoc test_app test_ari test_ari_model test_ast_format_str_reduce test_astobj2 test_astobj2_thrash test_astobj2_weaken test_bridging test_bucket test_callerid test_capture test_cdr test_cel test_channel test_channel_feature_hooks test_config test_conversions test_core_codec test_core_format test_crypto test_data_buffer test_db test_devicestate test_dlinklists test_dns test_dns_naptr test_dns_query_set test_dns_recurring test_dns_srv test_endpoints test_event test_expr test_file test_format_cache test_format_cap test_func_file test_gosub test_hashtab_thrash test_heap test_http_media_cache test_jitterbuf test_json test_linkedlists test_locale test_logger test_media_cache test_message test_mwi test_named_lock test_netsock2 test_optional_api test_pbx test_performance test_poll test_res_pjsip_scheduler test_res_pjsip_session_caps test_res_rtp test_res_stasis test_sched test_scope_trace test_scoped_lock test_security_events test_skel test_sorcery test_sorcery_astdb test_sorcery_memory_cache_thrash test_sorcery_realtime test_stasis test_stasis_channels test_stasis_endpoints test_stasis_state test_stream test_stringfields test_strings test_substitution test_taskpool test_taskprocessor test_threadpool test_time test_uri test_utils test_uuid test_vector test_voicemail_api test_websocket_client test_xml_escape test_codec_translations test_res_prometheus 
MENUSELECT_CHANNELSTORAGE=channelstorage_cpp_map_name_id 
MENUSELECT_CFLAGS=BUILD_NATIVE OPTIONAL_API 
MENUSELECT_UTILS=astcanary astdb2sqlite3 astdb2bdb 
MENUSELECT_AGIS=
MENUSELECT_CORE_SOUNDS=CORE-SOUNDS-EN-GSM 
MENUSELECT_MOH=MOH-OPSOUND-WAV 
MENUSELECT_EXTRA_SOUNDS=
MENUSELECT_BUILD_DEPS=bridge_holding app_cdr func_periodic_hook app_confbridge res_agi res_stasis res_ari res_audiosocket res_stasis_broadcast res_odbc res_cdrel_custom res_crypto res_pjsip res_pjsip_pubsub res_pjsip_session res_rtp_multicast res_http_websocket res_websocket_client res_format_attr_opus res_curl app_chanspy func_cut func_groupcount func_uri res_speech res_ari_model res_stasis_recording res_stasis_playback res_stasis_answer res_stasis_snoop res_stasis_device_state res_stasis_mailbox func_curl res_odbc_transaction res_sorcery_config res_pjproject res_sorcery_memory res_sorcery_astdb res_geolocation res_pjsip_outbound_publish chan_pjsip res_mwi_external res_fax res_hep res_phoneprov DONT_OPTIMIZE G711_NEW_ALGORITHM 
MENUSELECT_DEPSFAILED=MENUSELECT_APPS=app_flash
MENUSELECT_DEPSFAILED=MENUSELECT_APPS=app_jack
MENUSELECT_DEPSFAILED=MENUSELECT_CDR=cdr_beanstalkd
MENUSELECT_DEPSFAILED=MENUSELECT_CDR=cdr_pgsql
MENUSELECT_DEPSFAILED=MENUSELECT_CDR=cdr_radius
MENUSELECT_DEPSFAILED=MENUSELECT_CDR=cdr_tds
MENUSELECT_DEPSFAILED=MENUSELECT_CEL=cel_beanstalkd
MENUSELECT_DEPSFAILED=MENUSELECT_CEL=cel_pgsql
MENUSELECT_DEPSFAILED=MENUSELECT_CEL=cel_radius
MENUSELECT_DEPSFAILED=MENUSELECT_CEL=cel_tds
MENUSELECT_DEPSFAILED=MENUSELECT_CHANNELS=chan_dahdi
MENUSELECT_DEPSFAILED=MENUSELECT_CHANNELS=chan_motif
MENUSELECT_DEPSFAILED=MENUSELECT_CHANNELS=chan_console
MENUSELECT_DEPSFAILED=MENUSELECT_CODECS=codec_dahdi
MENUSELECT_DEPSFAILED=MENUSELECT_PBX=pbx_lua
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_pjsip_stir_shaken
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_stasis_test
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_stir_shaken
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_timing_dahdi
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_xmpp
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_calendar_exchange
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_config_pgsql
MENUSELECT_DEPSFAILED=MENUSELECT_RES=res_timing_kqueue
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_abstract_jb
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_acl
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_aeap
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_aeap_speech
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_aeap_transaction
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_aeap_transport
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_amihooks
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_aoc
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_app
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_ari
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_ari_model
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_ast_format_str_reduce
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_astobj2
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_astobj2_thrash
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_astobj2_weaken
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_bridging
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_bucket
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_callerid
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_capture
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_cdr
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_cel
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_channel
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_channel_feature_hooks
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_config
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_conversions
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_core_codec
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_core_format
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_crypto
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_data_buffer
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_db
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_devicestate
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_dlinklists
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_dns
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_dns_naptr
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_dns_query_set
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_dns_recurring
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_dns_srv
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_endpoints
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_event
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_expr
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_file
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_format_cache
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_format_cap
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_func_file
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_gosub
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_hashtab_thrash
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_heap
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_http_media_cache
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_jitterbuf
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_json
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_linkedlists
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_locale
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_logger
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_media_cache
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_message
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_mwi
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_named_lock
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_netsock2
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_optional_api
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_pbx
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_performance
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_poll
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_res_pjsip_scheduler
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_res_pjsip_session_caps
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_res_rtp
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_res_stasis
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_sched
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_scope_trace
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_scoped_lock
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_security_events
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_skel
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_sorcery
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_sorcery_astdb
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_sorcery_memory_cache_thrash
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_sorcery_realtime
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_stasis
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_stasis_channels
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_stasis_endpoints
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_stasis_state
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_stream
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_stringfields
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_strings
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_substitution
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_taskpool
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_taskprocessor
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_threadpool
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_time
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_uri
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_utils
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_uuid
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_vector
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_voicemail_api
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_websocket_client
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_xml_escape
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_codec_translations
MENUSELECT_DEPSFAILED=MENUSELECT_TESTS=test_res_prometheus
```
