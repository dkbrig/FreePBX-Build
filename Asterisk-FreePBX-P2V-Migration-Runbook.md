# Asterisk / FreePBX P2V Migration and Operational Runbook

**Completion:** December 3, 2026 (CST)  
**Status:** Production migration complete; PBS snapshot verified.  
**Scope:** Standalone supplement to the original installation runbook.

## 1. Architecture

| Host | Address | Role |
|---|---|---|
| proxmox | 192.168.48.243 | Destination PVE 9.2 hypervisor |
| sip | 192.168.48.253 | Production VM 107, PVE name asterisk |
| asterisk | 192.168.48.78 | Original isolated Intel NUC |
| pbs | 192.168.48.123 | PBS 4.2.14, backup_pool |
| TrueNAS | 192.168.48.246 | NFS data and backups |
| pve | 192.168.48.230 | Separate UPS-protected hypervisor |
| OPNsense | 192.168.48.254 | Gateway, DHCP and DNS |

Production: Ubuntu 26.04.1, kernel 7.0.0-44-generic, Asterisk 22.12.0, FreePBX 17.0.33.4, MariaDB 11.8.6, PHP 8.3 FPM, Apache 2.4.66, Node 24, ODBC and PM2. SSH TCP 32666. The destination hypervisor is not UPS-protected.

## 2. Migration design and VM configuration

Source Intel DN2820FYK, Celeron N2830, 120 GB SSD, UEFI, ext4 /boot and LVM/XFS root (~109 GiB, ~13 GiB used). XFS cannot shrink in place, so file-level rsync to a smaller freshly formatted disk was selected.

Final VM configuration:

```text
agent: 1
balloon: 2048
boot: order=scsi0
cores: 2
cpu: host
ide2: none,media=cdrom
machine: q35
memory: 3072
name: asterisk
net0: virtio=BC:24:11:1F:88:3D,bridge=vmbr0,firewall=1
numa: 0
onboot: 1
ostype: l26
scsi0: virtual_pool:vm-107-disk-0,discard=on,iothread=1,size=32G,ssd=1
scsihw: virtio-scsi-single
sockets: 1
startup: order=200
```

SeaBIOS default; GPT with 1 MiB BIOS boot partition, 2 GiB ext4 /boot, remaining LVM/XFS root. ZFS mirrored virtual_pool. Guest swapfile 2 GiB. Old VM 104 remains powered off.

## 3. Migration procedure

This is a reconstruction of the successful workflow, not an unattended script. Verify devices, mountpoints and source identity before any destructive command.

### Preparation and initial copy

Boot SystemRescue 13.03 in legacy BIOS mode. Establish temporary networking. Inspect disks with `lsblk -f`, `pvs`, `vgs`, `lvs`, `findmnt`. Create destination partition layout and filesystems. Root formatting used the following command **on the destination only**:

```bash
mkfs.xfs -f -i exchange=0 -n parent=0 /dev/ubuntu-vg/ubuntu-lv
```

Mount root at /mnt/target and boot at /mnt/target/boot. Source SSH user dbrig had noninteractive sudo rsync access. Root exclusion file /root/p2v-rsync-excludes.txt:

```text
/dev/*
/proc/*
/sys/*
/run/*
/tmp/*
/boot/*
/media/data/*
/media/backup/*
/swap.img
```

Representative initial transfer:

```bash
rsync -aHAXS --numeric-ids --one-file-system \
  --exclude-from=/root/p2v-rsync-excludes.txt \
  --rsync-path="sudo -n rsync" -e "ssh -p 32666" \
  dbrig@192.168.48.253:/ /mnt/target/
rsync -aHAXS --numeric-ids --one-file-system --exclude='/efi/' \
  --rsync-path="sudo -n rsync" -e "ssh -p 32666" \
  dbrig@192.168.48.253:/boot/ /mnt/target/boot/
```

Initial root copy covered 248,860 objects, approximately 8.03 GB logical data. Preserve ownership, ACLs, xattrs, hard links and sparse files.

### Final outage and checksum sync

On source: stop backup timer and scheduled jobs, preserve Asterisk crontab, ensure no backup is running. Stop Apache, PHP-FPM and FreePBX using systemd. Confirm Asterisk and PM2 stopped. Run logical database backup while MariaDB is running; verify gzip, SQLite integrity and checksums. Then stop MariaDB cleanly. The original database backup directory required correction to root:root 0700 before the final dump.

```bash
systemctl stop nas-backup.timer
systemctl stop apache2.service php8.3-fpm.service freepbx.service
/usr/local/sbin/asterisk_db_backup.sh
# Only after successful backup validation:
systemctl stop mariadb.service
```

On rescue VM, verify destination mounts before final synchronization:

```bash
rsync -aHAXS --numeric-ids --one-file-system --checksum --delete \
  --itemize-changes --info=progress2 --stats \
  --exclude-from=/root/p2v-rsync-excludes.txt \
  --rsync-path="sudo -n rsync" -e "ssh -p 32666" \
  dbrig@192.168.48.253:/ /mnt/target/ 2>&1 | tee /root/p2v-final-root.log
echo "Rsync exit code: ${PIPESTATUS[0]}"
rsync -aHAXS --numeric-ids --one-file-system --checksum --delete \
  --itemize-changes --stats --exclude='/efi/' \
  --rsync-path="sudo -n rsync" -e "ssh -p 32666" \
  dbrig@192.168.48.253:/boot/ /mnt/target/boot/ 2>&1 | tee /root/p2v-final-boot.log
echo "Rsync exit code: ${PIPESTATUS[0]}"
```

Both returned 0. Root 249,341 objects, 37 regular files transferred, nine deletions, ~8.29 GB logical data; boot 327 objects, no changes. Never run both production instances simultaneously.

### Boot conversion

Bind mount /dev, /proc, /sys and /run as appropriate, arrange temporary DNS and suppress package-triggered service starts in chroot. Original configs saved under /root/p2v-original-config/ (0700). Final fstab:

```fstab
UUID=8ed4f7b8-c4c7-4520-8754-1784ec6214f0 / xfs defaults 0 0
UUID=7c16059a-5502-4c22-8cd6-cb96847b1f88 /boot ext4 defaults 0 2
192.168.48.246:/mnt/data_pool/chili/ /media/data nfs defaults 0 0
192.168.48.246:/mnt/data_pool/linux_backups /media/backup nfs rw,vers=4.2,hard,proto=tcp,noexec,nosuid,nodev,_netdev,nofail 0 0
/swap.img none swap sw 0 0
```

UUIDs are specific to VM 107. Install grub-pc in chroot; convert UEFI to BIOS:

```bash
grub-install --target=i386-pc --recheck /dev/sda
update-grub
grub-script-check /boot/grub/grub.cfg
```

GRUB install device set to /dev/disk/by-id/scsi-0QEMU_QEMU_HARDDISK_drive-scsi0. Create 2 GiB non-sparse swapfile suitable for XFS. Rebuild initramfs for kernels 7.0.0-44 and -43; verify XFS/LVM/VirtIO. Disable crashkernel reservation with /etc/default/grub.d/zz-disable-crashkernel.cfg (ordered after kdump; remove earlier crashkernel arguments and append crashkernel=0). Install qemu-guest-agent. Disable guest NUT (MODE=none, monitor and driver units masked). Verify `sshd -t`, `apt-get check`, `dpkg --audit`. Restore resolv.conf symlink to ../run/systemd/resolve/stub-resolv.conf; remove temporary policy-rc.d; unmount cleanly, remove ISO and boot.

## 4. Networking and cutover

Initial boot: Dracut obtained .253 using MAC identification, normal networkd obtained .79 using DUID. Source and VM shared machine ID. Corrected /etc/netplan/00-installer-config.yaml (0600):

```yaml
network:
  version: 2
  ethernets:
    ens18:
      dhcp4: true
      dhcp6: true
      dhcp-identifier: mac
      match:
        macaddress: bc:24:11:1f:88:3d
      set-name: ens18
```

Kea reservations: VM MAC -> .253; NUC MAC c0:3f:d5:6e:d7:35 -> .78. Production DNS A remains .253. Apply from console using `netplan generate` and `netplan apply`. Controlled reboot confirmed both DHCP stages acquired .253. SIP2SIP contacts recovered after reboot; exact cause of prior temporary unavailability not proven.

## 5. Production services

Native /etc/systemd/system/freepbx.service:

```ini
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
```

/etc/tmpfiles.d/asterisk.conf: `d /run/asterisk 0755 asterisk asterisk -`.
Use systemctl for lifecycle; active (exited) is normal for this oneshot unit.

```bash
systemctl is-active freepbx.service mariadb.service apache2.service php8.3-fpm.service
systemctl --failed
asterisk -rx 'core show version'
asterisk -rx 'pjsip show registrations'
asterisk -rx 'pjsip show contacts'
asterisk -rx 'iax2 show peers'
asterisk -rx 'odbc show'
asterisk -rx 'cdr show status'
asterisk -rx 'cel show status'
ss -lntup
curl -I http://localhost/admin/
```

Validated three SIP registrations, nine available contacts (including TLS extensions 8002–8006), IAX2 WireGuard peer ~4 ms, active ODBC, HTTP 302, no failed units. Three inbound calls generated correct CDRs (two answered, one unanswered) and 33 CEL events, three LINKEDID_END. Full outbound calling, voicemail, audio and GUI login not independently demonstrated.

TLS: self-signed RSA 4096 certificate sip.chilimac.org, Nov 24 2026–Nov 21 2036, /etc/asterisk/keys/. OBi2182 does not validate server certificate; outbound TLS verification remains enabled. Confirm obsolete dedicated ACME deployment is disabled (not confirmed in migration).

### Timezone correction

FreePBX rejected US/Central in PHP timezone validation and fell back to UTC, despite correct OS/MariaDB/PHP settings.

```bash
fwconsole setting PHPTIMEZONE America/Chicago
sudo -u asterisk php8.3 -r 'require "/etc/freepbx.conf"; echo date_default_timezone_get(), " ", date("Y-m-d H:i:s T"), PHP_EOL;'
```

Effective America/Chicago validated. No database timestamp conversion or source changes needed.

## 6. Physical NUC isolation

Renamed asterisk, moved to .78, rebooted with production services disabled. /root/p2v-rollback/ (0700) contains original freepbx.service, saved asterisk.crontab (0600), nut.conf. Original native FreePBX unit moved out before masking freepbx.service and asterisk.service. MariaDB, Apache, PHP-FPM and NAS timer disabled; Asterisk crontab removed. SSH retained on TCP 32666.

NUT MODE=none; obsolete nut-driver@sip-ups.service, monitor, driver target and enumerator services/paths disabled or masked as applicable. Final checks showed no NUT processes, loaded units, connections or failed units. Separate pve UPS unaffected. Regenerate NUC machine ID and SSH host keys when repurposing or reinstall OS. Do not change production VM identity merely to resolve duplicates.

## 7. Database and NAS backup architecture

### Database relocation

FreePBX startup appeared to reset permissions under /var/spool/asterisk/backup/database (exact cause unproven). Moved independent dumps outside FreePBX-managed tree:

```bash
install -d -o root -g root -m 0700 /var/backups/asterisk
install -d -o root -g root -m 0700 /var/backups/asterisk/database
```

Rollback scripts in /root/backup-relocation-rollback/. /usr/local/sbin/asterisk_db_backup.sh uses BACKUP_DIR=/var/backups/asterisk/database, SQLITE_DB=/var/lib/asterisk/astdb.sqlite3, DB_USER=asterisk_backup (unix_socket), LOGFILE=/var/log/asterisk-db-backup.log, LOCKFILE=/run/lock/rsync-nas-backup.lock. Root required; validates physical destination and 0700, umask 077, flock, staging .backup-staging.*, manifest published last. Files root:root 0600.

MariaDB dump options: `--no-defaults --protocol=socket --user=asterisk_backup --single-transaction --quick --skip-lock-tables --no-tablespaces --triggers --hex-blob --databases`. Separate asterisk and asteriskcdrdb dumps gzip-tested. SQLite readonly `.backup`, `.timeout 10000`, outer timeout 60s, integrity_check. SHA256 manifest validated. Files: asterisk.sql.gz, asteriskcdrdb.sql.gz, astdb.sqlite3, SHA256SUMS. Separate system-user dump /root/mariadb-system-users.sql (0600) is not part of daily database dumps; refresh securely when grants change.

### NAS backup

TrueNAS NFSv4.2 export 192.168.48.246:/mnt/data_pool/linux_backups, no_root_squash, restricted LAN. Dataset lz4, POSIX ACL type, xattrs enabled, atime off. Mount /media/backup nosuid,nodev,noexec. Destination /media/backup/sip.

/usr/local/sbin/rsync_backup.sh validates exact mount/source, requires root, flock, logs /var/log/rsync-nas-backup.log. Sources:

```text
/etc
/usr/local/bin
/usr/local/sbin
/usr/local/lib
/usr/local/src
/usr/lib/asterisk
/usr/src
/var/spool/asterisk
/var/lib/asterisk
/var/www/html
/var/log/asterisk
/root
/home
/var/backups/asterisk
```

Options `-aHXx --numeric-ids --relative --human-readable --itemize-changes --stats`. Exclude live astdb.sqlite3 and journal/WAL/SHM, database staging directories. No -A in production NFS backup. No --delete intentionally; obsolete files may remain. Not a full bootable image.

### Scheduling

/etc/systemd/system/nas-backup.service:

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

/etc/systemd/system/nas-backup.timer (effective scheduling directives):

```ini
[Timer]
OnCalendar=*-*-* 02:00:00
Persistent=true
AccuracySec=1min
Unit=nas-backup.service
[Install]
WantedBy=timers.target
```

```bash
systemctl daemon-reload
systemctl enable --now nas-backup.timer
systemctl list-timers --all nas-backup.timer
(cd /var/backups/asterisk/database && sha256sum -c SHA256SUMS)
(cd /media/backup/sip/var/backups/asterisk/database && sha256sum -c SHA256SUMS)
cmp /var/backups/asterisk/database/SHA256SUMS /media/backup/sip/var/backups/asterisk/database/SHA256SUMS
```

Dec 3 manual run 684s; persistent catch-up 442s, 14 successful, zero failed/skipped, completed 16:25:40 CST. Local/NAS checksums and root-only permissions verified. Old local/NAS database directories removed; native FreePBX backups retained.

## 8. Hypervisor PBS backup

On proxmox:

```bash
qm set 107 --onboot 1
qm config 107
qm agent 107 ping
pvesm status --storage chili_backup
vzdump 107 --storage chili_backup --mode snapshot \
  --prune-backups keep-all=1 \
  --notes-template "Asterisk - First production backup following P2V migration - 2026-12-03"
```

Initial production snapshot: `chili_backup:backup/vm/107/2026-12-03T22:51:07Z`.

| Metric | Result |
|---|---|
| Duration | 75 seconds |
| Logical disk | 32 GiB |
| Zero data | 23.59 GiB |
| Reused | 27.32 GiB (85%) |
| Reported throughput | 455.1 MiB/s |
| PBS verification | Passed, operator confirmed |
| Post-backup health | Four services active, 3 registrations, 9 contacts, zero failed units |

Seven older snapshots predate production migration. Guest agent ping passed; freeze/thaw lines not supplied. Snapshot verification is not a restore test. Protection of initial snapshot recommended but not confirmed.

Existing /etc/pve/jobs.cfg:

```text
vzdump: backup-a5a260aa-4402
    schedule sun 02:00
    all 1
    enabled 1
    exclude 103,105
    fleecing 0
    mode snapshot
    notes-template {{guestname}}
    notification-mode notification-system
    repeat-missed 0
    storage chili_backup
```

VM 107 included. Retention governed by applicable storage settings. Daily logical/NAS backups complement weekly VM backups; native FreePBX backup retained.

## 9. Standalone PBS client decommissioning

On sip, client 4.2.8-1 purged, /etc/pbs-client removed, PBS APT source removed, obsolete token exclusion removed from rsync script and syntax validated. Unused keyring removal was recommended but not explicitly confirmed. No autoremove or reboot needed.

On PBS 4.2.14, dedicated user sip-backup@pbs and token sip-backup@pbs!backup had DatastoreBackup only on /datastore/backup_pool/physical. No historical standalone backups existed. Correct ACL syntax:

```bash
proxmox-backup-manager acl update /datastore/backup_pool/physical DatastoreBackup \
  --auth-id 'sip-backup@pbs!backup' --delete true
proxmox-backup-manager acl update /datastore/backup_pool/physical DatastoreBackup \
  --auth-id sip-backup@pbs --delete true
```

Token already absent when explicitly checked. If present, use `proxmox-backup-manager user delete-token sip-backup@pbs backup`. Confirmed user removal command:

```bash
proxmox-backup-manager user remove sip-backup@pbs
proxmox-backup-manager user list
proxmox-backup-manager acl list
```

Final: only root@pam, no explicit ACL entries, physical namespace retained. On proxmox, storage active, all eight snapshots accessible.

On sip, obsolete NAS copy removed with exact mount guard:

```bash
if findmnt -rn --mountpoint /media/backup \
  --source 192.168.48.246:/mnt/data_pool/linux_backups \
  --types nfs,nfs4 >/dev/null; then
    rm -rf -- /media/backup/sip/etc/pbs-client
fi
```

Operator confirmed removal. Revoked credentials in older snapshots, if any, are unusable.

## 10. Routine operations

Daily: review timer, service result, logs, checksums. Weekly: review PBS job and verification. Periodically inspect capacity, logrotate, NFS and database growth.

```bash
# Guest
systemctl --failed
systemctl list-timers --all nas-backup.timer
journalctl -u nas-backup.service -n 100 --no-pager
findmnt /media/backup
df -hT
asterisk -rx 'pjsip show registrations'
asterisk -rx 'pjsip show contacts'
# Hypervisor (run separately)
qm status 107
qm agent 107 ping
pvesm list chili_backup --vmid 107
```

If NAS backup fails, verify exact export and permissions before `systemctl start nas-backup.service`. Never bypass mount guard. Investigate vanished files rather than ignoring all nonzero exits. If database permissions fail, do not relax root-only permissions. For SIP issues check DHCP, DNS, routes, TLS and registrations. For startup failures use `journalctl -u freepbx.service`.

## 11. Recovery procedures (planned, not restore-tested)

### Full VM

Select verified production snapshot or newer verified production backup in PVE storage view. Restore to unused VMID with autostart disabled and networking disconnected/isolated before first boot. Prevent duplicate IP, SIP registrations and NAS writers. Verify boot, database, application configuration and services locally. For production replacement isolate old instance first, reconcile DHCP/MAC, restore network, check NFS, run service and call tests, confirm backups. Do not overwrite VM 107 without preserving current data and agreeing on recovery point.

### Selective files

Compare NAS copy with current file, save rollback copy, stop affected services as needed, restore only selected file with correct metadata. NAS may retain obsolete files; do not blindly rsync entire tree over production.

### Database

Choose consistent backup set, verify SHA256SUMS, gzip and SQLite integrity. Save current databases. Stop FreePBX and web services; keep MariaDB running for import. Test isolated first. Example only after approving recovery point:

```bash
set -o pipefail
gzip -dc /path/to/verified/asterisk.sql.gz | mariadb --no-defaults --protocol=socket -u root -p
gzip -dc /path/to/verified/asteriskcdrdb.sql.gz | mariadb --no-defaults --protocol=socket -u root -p
```

Dumps include database selection and may replace tables. System users/grants separate; review before restoring. With Asterisk stopped, preserve existing SQLite database and sidecars, install verified backup with original ownership/mode, prevent stale WAL/SHM/journal from applying to replacement. Run integrity_check before restart. Validate ODBC, CDR/CEL and calls. Separate dumps are not one cross-database atomic snapshot.

### Physical rollback

NUC is stale relative to VM. Reconcile new database/configuration changes before rollback. Isolate VM first, restore NUC production hostname, DHCP reservation, unit file, crontab and required service enablement from rollback files. Unmask as appropriate. Do not re-enable revoked PBS credentials or obsolete NUT configuration. Verify production identity and telephony before service return.

## 12. Closure and deferred work

Completed: P2V, controlled reboot, network correction, service checks, CDR/CEL, timezone, physical isolation, backup relocation, NAS checksum validation, nightly timer, autostart, verified PBS snapshot, weekly schedule, obsolete credentials and NAS configuration cleanup.

Deferred or not independently confirmed:

- Actual isolated VM and database restore tests.
- UPS protection for destination hypervisor.
- NUC identity regeneration and final repurposing.
- Optional legacy EFI package cleanup.
- Dedicated ACME automation status; full outbound/voicemail/audio tests and GUI login.
- Initial PBS snapshot protection and unused APT keyring removal.
- Guest-agent freeze/thaw and uninterrupted active-call behavior during backup.

No known operational blockers. Ideally perform an isolated restore before releasing the NUC; otherwise explicitly accept residual recovery risk.

## 13. Documentation provenance

Based on migration session and supplied outputs, not a fresh inspection of hosts. Representative preparation and recovery commands are not claimed to be tested end-to-end. Complete deployed script sources are not reproduced; preserve actual scripts in secured NAS backup or version control. Original installation runbook remains unchanged.
