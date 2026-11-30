# Network Cabinet UPS — Installation and Operations Runbook

**Date:** November 30, 2026  
**Status:** Production deployment complete; end-to-end outage validation deferred by design.

## 1. Purpose and architecture

Protect the communications cabinet against utility outages, shut down the physical Asterisk server early, preserve Internet and firewall service as long as practical, and gracefully shut down Proxmox before battery exhaustion.

| Equipment | Role |
|---|---|
| GOLDENMATE 600 VA / 360 W UPS | 76.8 Wh LiFePO4 battery, USB monitoring |
| pve (192.168.48.230) | Physical Proxmox VE 9.2.30 / Debian 13 host; NUT primary, USB attached |
| OPNsense (VM 100, 192.168.48.254) | Firewall/router; only guest on pve |
| sip (192.168.48.253) | Physical Intel NUC, Ubuntu 26.04, Asterisk 22 / FreePBX 17; NUT secondary |
| 8-port Gigabit PoE switch | LAN and AP power |
| AT&T BGW-710 gateway | Internet infrastructure |
| Nokia G.fast modem | Internet infrastructure |
| TP-Link EAP610 | Wireless access point, powered by PoE switch |

```mermaid
flowchart TD
    U[GOLDENMATE UPS] -->|AC| P[pve]
    U -->|AC| S[sip]
    U -->|AC| SW[PoE switch]
    U -->|AC| G[AT&T gateway]
    U -->|AC| M[Nokia modem]
    SW -->|PoE| AP[EAP610]
    U -. USB telemetry .-> P
    P -. NUT TCP 3493 .-> S
    P --> V[OPNsense VM 100]
```

The USB connection was initially tested on sip and subsequently moved to pve. This avoids USB passthrough and lets Proxmox manage its guest shutdown natively. Both hosts communicate over the local LAN; the switch remains powered during an outage.

## 2. Shutdown and recovery policy

| Condition | sip | pve / OPNsense |
|---|---|---|
| Utility fails | Start 180-second timer | Start 1800-second timer |
| Utility returns before timer expires | Cancel timer | Cancel timer |
| Timer expires and UPS remains OB | Local graceful poweroff | Initiate NUT FSD |
| Native critical UPS condition | Native NUT shutdown if running | Native NUT coordinated shutdown |
| Utility returns after sip powers off | Manual startup or administrator-initiated WoL | Remains online if not shut down |
| Complete UPS output interruption and restoration | Manual startup unless firmware configured otherwise | BIOS automatic AC recovery; OPNsense onboot |

The 30-minute threshold is a chosen operating policy, not a guaranteed battery runtime. Automatic Wake-on-LAN integration was deliberately deferred. The UPS output cycling and actual timed shutdown paths have not been tested end to end.

## 3. Install NUT and discover the UPS

On pve, as root:

```bash
apt-get update
apt-get install nut-server nut-client
lsusb
nut-scanner -U
```

Installed NUT version: `2.8.1-5+deb13u1` (driver 2.8.1). On sip the installed version is `2.8.4+really-2` (upsmon 2.8.4).

USB identification: vendor `075d`, product `0300`, manufacturer `-BMS-`, product `Smart-Battery`, serial `J45521EE410BE004041:23`. Driver: `usbhid-ups`, iDowell HID 0.2.

On sip, install `nut-client` if rebuilding. The original installation also included server/driver components for initial USB testing. The packaged udev rule matched this USB device; initial permission issues were resolved by reapplying rules. If needed on a USB-attached host, inspect the matching rule and replug the device after `udevadm control --reload-rules`.

## 4. Configure pve as NUT primary

`/etc/nut/nut.conf`:

```ini
MODE=netserver
```

`/etc/nut/ups.conf`:

```ini
maxretry = 3
[goldenmate]
    driver = usbhid-ups
    port = auto
    vendorid = 075d
    productid = 0300
    serial = J45521EE410BE004041:23
    desc = "Communications Infrastructure UPS"
```

`/etc/nut/upsd.conf`:

```ini
LISTEN 127.0.0.1 3493
LISTEN ::1 3493
LISTEN 192.168.48.230 3493
```

Restrict TCP 3493 to trusted LAN clients; do not expose NUT to the Internet. This is a security recommendation, not a verified firewall rule.

Generate two independent secrets with `openssl rand -hex 24`. Substitute actual secrets in the following examples; placeholders are not usable credentials.

`/etc/nut/upsd.users`:

```ini
[monprimary]
    password = PRIMARY_SECRET
    upsmon primary
[monsecondary]
    password = SECONDARY_SECRET
    upsmon secondary
```

`/etc/nut/upsmon.conf` (active directives):

```ini
MONITOR goldenmate@localhost 1 monprimary PRIMARY_SECRET primary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POLLFREQ 5
POLLFREQALERT 5
HOSTSYNC 60
DEADTIME 15
POWERDOWNFLAG "/etc/killpower"
OFFDURATION 30
RBWARNTIME 43200
NOCOMMWARNTIME 300
FINALDELAY 5
NOTIFYCMD /usr/sbin/upssched
NOTIFYFLAG ONBATT SYSLOG+WALL+EXEC
NOTIFYFLAG ONLINE SYSLOG+WALL+EXEC
```

```bash
chown root:nut /etc/nut/upsd.users /etc/nut/upsmon.conf
chmod 0640 /etc/nut/upsd.users /etc/nut/upsmon.conf
systemctl enable --now nut.target nut-driver-enumerator.path nut-server.service
systemctl start nut-driver-enumerator.service
upsc goldenmate@localhost
```

The packaged driver enumerator manages the driver instance. Verify actual service names and states on a rebuilt system. Install the scheduler handler below before enabling the monitor.

## 5. Configure sip as NUT secondary

`/etc/nut/nut.conf`:

```ini
MODE=netclient
```

`/etc/nut/upsmon.conf`:

```ini
MONITOR goldenmate@192.168.48.230 1 monsecondary SECONDARY_SECRET secondary
MINSUPPLIES 1
SHUTDOWNCMD "/sbin/shutdown -h +0"
POLLFREQ 5
POLLFREQALERT 5
HOSTSYNC 15
DEADTIME 15
POWERDOWNFLAG "/etc/killpower"
OFFDURATION 30
RBWARNTIME 43200
NOCOMMWARNTIME 300
FINALDELAY 5
OVERDURATION -1
ALARMCRITICAL 1
NOTIFYCMD /usr/sbin/upssched
NOTIFYFLAG ONBATT SYSLOG+WALL+EXEC
NOTIFYFLAG ONLINE SYSLOG+WALL+EXEC
```

The last two monitoring options before NOTIFYCMD are specific to the newer sip configuration; do not blindly copy them to older NUT versions.

```bash
chown root:nut /etc/nut/upsmon.conf
chmod 0640 /etc/nut/upsmon.conf
systemctl disable --now nut-driver-enumerator.path nut-driver-enumerator.service nut-server.service nut-driver.target
systemctl mask --now nut-server.service
systemctl stop nut-driver.target
systemctl reset-failed nut-server.service
upsc goldenmate@192.168.48.230 ups.status
```

Masking the server was necessary because the packaged monitor unit Wants the local server, which in turn Wants the driver target. No vendor unit modifications were made. The old local `sip-ups` driver was inactive; removal of its old configuration was not confirmed. Preserve a backup before removing an obsolete definition.

## 6. Scheduler configuration (both hosts)

Packaged tmpfiles configuration creates `/run/nut` and `/run/nut/upssched`, owned `nut:nut`, mode 0770. No custom directory creation service is needed.

`/etc/nut/upssched.conf` on pve:

```ini
CMDSCRIPT /usr/local/sbin/nut-upssched-cmd
PIPEFN /run/nut/upssched/upssched.pipe
LOCKFN /run/nut/upssched/upssched.lock
AT ONBATT * START-TIMER shutdown-timer 1800
AT ONBATT * EXECUTE on-battery
AT ONLINE * CANCEL-TIMER shutdown-timer
AT ONLINE * EXECUTE on-line
```

On sip use the identical file except `START-TIMER shutdown-timer 180`.

### 6.1 Shutdown authorization on sip

Use `visudo -f /etc/sudoers.d/nut-shutdown` to create:

```sudoers
nut ALL=(root) NOPASSWD: /usr/bin/systemctl poweroff
```

```bash
chown root:root /etc/sudoers.d/nut-shutdown
chmod 0440 /etc/sudoers.d/nut-shutdown
visudo -cf /etc/sudoers.d/nut-shutdown
runuser -u nut -- sudo -n -l /usr/bin/systemctl poweroff
```

Authorization was verified without executing shutdown. On pve, no sudo installation is needed: the nut user owns the unprivileged upsmon child and can signal it. The actual FSD command was not executed in testing.

### 6.2 Production event handler on pve

`/usr/local/sbin/nut-upssched-cmd`:

```bash
#!/bin/bash
# NUT scheduler event handler — pve
set -eu
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
readonly TAG="nut-upssched"
readonly UPS="goldenmate@localhost"
readonly SHUTDOWN_DELAY=1800
log() { logger -t "$TAG" -- "$*"; }
case "${1:-}" in
    on-battery)
        log "UPS on battery - ${SHUTDOWN_DELAY}-second shutdown timer started"
        ;;
    on-line)
        log "Utility power restored - cancellation requested"
        ;;
    shutdown-timer)
        log "Shutdown timer expired - checking UPS status"
        if ! status=$(upsc "$UPS" ups.status 2>/dev/null); then
            log "ERROR: Unable to determine UPS status - scheduled FSD aborted"
            exit 1
        fi
        case " $status " in
            *" OL "*)
                log "UPS reports utility power available ($status) - shutdown cancelled"
                exit 0 ;;
            *" OB "*)
                log "UPS remains on battery ($status) - initiating NUT FSD"
                if ! /usr/sbin/upsmon -c fsd; then
                    log "ERROR: NUT FSD command failed"
                    exit 1
                fi ;;
            *)
                log "WARNING: Unexpected UPS status ($status) - scheduled FSD aborted"
                exit 1 ;;
        esac ;;
    *)
        log "WARNING: Unknown scheduler event: ${1:-empty}"
        exit 1 ;;
esac
exit 0
```

### 6.3 Production event handler on sip

`/usr/local/sbin/nut-upssched-cmd`:

```bash
#!/bin/bash
# NUT scheduler event handler — sip
set -eu
export PATH=/usr/sbin:/usr/bin:/sbin:/bin
readonly TAG="nut-upssched"
readonly UPS="goldenmate@192.168.48.230"
readonly SHUTDOWN_DELAY=180
log() { logger -t "$TAG" -- "$*"; }
case "${1:-}" in
    on-battery)
        log "UPS on battery - ${SHUTDOWN_DELAY}-second shutdown timer started"
        ;;
    on-line)
        log "Utility power restored - cancellation requested"
        ;;
    shutdown-timer)
        log "Shutdown timer expired - checking UPS status"
        if ! status=$(upsc "$UPS" ups.status 2>/dev/null); then
            log "ERROR: Unable to determine UPS status - scheduled shutdown aborted"
            exit 1
        fi
        case " $status " in
            *" OL "*)
                log "UPS reports utility power available ($status) - shutdown cancelled"
                exit 0 ;;
            *" OB "*)
                log "UPS remains on battery ($status) - initiating graceful local shutdown"
                if ! /usr/bin/sudo -n /usr/bin/systemctl poweroff; then
                    log "ERROR: Local shutdown command failed"
                    exit 1
                fi ;;
            *)
                log "WARNING: Unexpected UPS status ($status) - scheduled shutdown aborted"
                exit 1 ;;
        esac ;;
    *)
        log "WARNING: Unknown scheduler event: ${1:-empty}"
        exit 1 ;;
esac
exit 0
```

These scripts reproduce the production logic with compact formatting. Neither script retries a failed status query or shutdown command. A fresh OL check reduces, but does not eliminate, a restoration race. Native NUT critical-condition handling remains independent of these timers.

### 6.4 Validate and activate

On both hosts:

```bash
chown root:nut /usr/local/sbin/nut-upssched-cmd
chmod 0750 /usr/local/sbin/nut-upssched-cmd
bash -n /usr/local/sbin/nut-upssched-cmd
grep -Ev '^[[:space:]]*(#|$)' /etc/nut/upssched.conf
pgrep -a -x upssched || echo 'No active scheduler processes'
```

On pve run `runuser -u nut -- upsc goldenmate@localhost ups.status`; on sip use `goldenmate@192.168.48.230`. Confirm OL before restarting monitoring. On pve first, then sip:

```bash
systemctl enable --now nut-monitor.service
systemctl restart nut-monitor.service
systemctl is-enabled nut-monitor.service
systemctl is-active nut-monitor.service
systemctl status nut-monitor.service --no-pager
test ! -e /etc/killpower && echo 'No powerdown flag present'
```

On pve:

```bash
upsc -c goldenmate@localhost
journalctl -u nut-server.service --since '5 minutes ago' --no-pager
cat /run/nut/upsmon.pid
ps -fp "$(cat /run/nut/upsmon.pid)"
```

Expected clients: 127.0.0.1 and 192.168.48.253. Both authenticated successfully. The PID file identifies the nut-owned child. The production policy is live when the handler and scheduler files are installed and notifications are enabled; restarting the monitor establishes a clean baseline, not a prerequisite for scheduler file changes.

**Warning:** Never manually invoke `shutdown-timer`, `upsmon -c fsd`, `upsdrvctl shutdown`, or UPS load-off commands as routine verification. They may shut down the servers or interrupt the entire cabinet.

## 7. Proxmox guest and UPS shutdown handling

```bash
systemctl is-enabled pve-guests.service
systemctl cat pve-guests.service
qm config 100
qm status 100
```

VM 100 has `onboot: 1`. The packaged pve-guests service uses `startall` and `stopall`; graceful OPNsense shutdown was tested. A guest shutdown timeout of 120 seconds was proposed (`qm set 100 --startup order=1,up=0,down=120`) but its application was not confirmed. Inspect current settings before changing them.

The packaged `/usr/lib/systemd/system-shutdown/nutshutdown` checks `upsmon -K` for a valid powerdown flag and calls `upsdrvctl shutdown` late in system shutdown. It was inspected and left unmodified. `POWEROFF_WAIT` was left unset; its optional forced-reboot behavior was not tested. `driver.flag.allow_killpower` remained 0; do not enable it merely to test power cycling.

UPS advertised `shutdown.return`, `shutdown.stayoff`, `shutdown.stop`, `load.off`, `load.on` and delayed load commands. Reported shutdown delay 20 seconds and start delay 30 seconds. These advertised capabilities do not establish actual output behavior. BIOS automatic AC power-on on pve was confirmed by the administrator; it requires an actual loss and restoration of AC at the server.

## 8. Manual Wake-on-LAN recovery for sip

Hardware: Intel NUC DN2820FYKH, Realtek RTL8111/8168 (10ec:8168), r8169 driver, interface enp3s0, MAC `c0:3f:d5:6e:d7:35`. The controller reported `Supports Wake-on: pumbg` and initially `Wake-on: d`.

Back up `/etc/netplan/00-installer-config.yaml` and add `wakeonlan: true` to the existing configuration:

```yaml
network:
  version: 2
  ethernets:
    enp3s0:
      match:
        macaddress: "c0:3f:d5:6e:d7:35"
      dhcp4: true
      dhcp6: true
      set-name: "enp3s0"
      wakeonlan: true
```

```bash
netplan generate
ethtool -s enp3s0 wol g
ethtool enp3s0 | grep -i wake-on
cat /run/systemd/network/10-netplan-enp3s0.link
```

Generated `[Link]` contains `WakeOnLan=magic`; runtime `Wake-on: g`. No network restart was needed. Persistence was verified after boot.

On pve:

```bash
apt-get install --no-install-recommends wakeonlan
runuser -u nut -- /usr/bin/wakeonlan -i 192.168.48.255 -p 9 c0:3f:d5:6e:d7:35
```

Installed version 0.41-14. Unprivileged transmission verified. Following the controlled shutdown/recovery sequence, sip booted normally, retained WoL configuration, started Asterisk and NUT, and had zero failed units. The actual magic-packet wake trigger was assumed from the sequence rather than separately logged.

Automatic ONLINE-triggered WoL was proposed but explicitly not implemented. Leave the production scheduler unchanged. To start sip remotely, send the above packet manually while utility power is available.

## 9. Validation record

| Test | Result |
|---|---|
| USB discovery, driver and telemetry | Passed |
| Primary/secondary login and remote telemetry | Passed |
| Physical utility interruption and restoration | Passed |
| Short scheduler test (60 s sip / 120 s pve timers, ~20 s outage) | Start and cancellation observed on both; no remaining scheduler process |
| Longer logging-only timer expiry tests | Deferred; not independently verified |
| Graceful OPNsense guest shutdown | Passed |
| Systemd monitor recovery on sip | Passed: SIGKILL of monitor child resulted in automatic restart |
| Production scripts, permissions and authorization prerequisites | Passed |
| Production service restart and authentication | Passed |
| WoL persistence and post-boot service checks | Passed |
| BIOS AC recovery setting on pve | Administrator confirmed |
| Actual 180/1800-second shutdowns, FSD and UPS output cycling | Deferred |
| Monitor restart during outage | Deferred |

### Battery observation

During the November 30 physical outage test (approximately 14:48–14:53:43), recorded charge declined from 100% to 95%. The first logged OB sample at 14:49:31 reported 4440 seconds runtime; the last OB sample at 14:53:33 reported 4860 seconds. The first OL CHRG sample at 14:53:43 reported 3960 seconds. At 14:57:14 charge was 98%. Runtime estimates fluctuated significantly; the deployment therefore uses elapsed time rather than reported runtime for its scheduled thresholds. No full discharge or low-battery signaling test was performed.

### Known startup messages

- Initial missing `/run/nut/upsmon.pid` on pve: transient at startup; subsequent PID file verified.
- `Init SSL without certificate database`: observed on successful queries; does not demonstrate encrypted/authenticated TLS transport.
- sip systemd warning about supervising a non-child process: retained vendor unit; automatic restart was verified in a controlled SIGKILL test while OL.
- Duplicate upsd/nut-server journal login lines: observed without evidence of duplicate client sessions.

## 10. Operational reference

On pve:

```bash
upsc goldenmate@localhost
upsc goldenmate@localhost ups.status
upsc -c goldenmate@localhost
upscmd -l goldenmate@localhost
upsrw goldenmate@localhost
journalctl -t nut-upssched --no-pager
journalctl -f -n 0 -t nut-monitor -t upssched -t nut-upssched
systemctl status nut-monitor.service nut-server.service --no-pager
qm status 100
```

On sip:

```bash
upsc goldenmate@192.168.48.230 ups.status
systemctl status nut-monitor.service --no-pager
systemctl is-active asterisk.service nut-monitor.service
systemctl --failed
ethtool enp3s0 | grep -i wake-on
```

After an actual outage, inspect current and previous boot journals (`journalctl --list-boots`, `journalctl -b -1 -t nut-upssched`, `journalctl -b -1 -u nut-monitor.service`) if retained. Check whether shutdown timers fired, whether the UPS output cycled, whether pve and VM 100 restarted, and whether sip needs manual startup. Previous boot logs may not be available if journald is volatile or the final shutdown messages were not persisted.

If pve remains off after utility restoration, verify UPS output and manually start it if safe. If FSD or a powerdown flag appears stale, investigate before clearing it or restarting services. Do not issue live UPS shutdown commands to troubleshoot a normal online state.

## 11. Configuration backup and maintenance

Retain protected copies of `/etc/nut/`, `/usr/local/sbin/nut-upssched-cmd`, sip's `/etc/sudoers.d/nut-shutdown` and `/etc/netplan/00-installer-config.yaml`, and pve VM 100 configuration. Protect monitoring passwords in backups. Logging-only handler and scheduler backup names used/proposed during deployment include `.logging-only` and `.pre-upssched`; verify their existence before relying on them. Recheck permissions, service states, telemetry and guest startup settings after OS/NUT upgrades.

## 12. Acceptance and limitations

Deployment accepted as complete on November 30, 2026. The administrator elected not to exhaust the UPS battery or deliberately disrupt the cabinet to prove full outage recovery. Remaining validation will occur opportunistically during a real outage. In particular, timer continuity after monitor restart, low-battery reporting, FSD execution, UPS output cycling, and restoration during shutdown remain unverified. A failed telemetry query at timer expiry aborts the scheduled action; no retry is implemented. A prolonged outage could exhaust the UPS sooner than the selected threshold. Automatic WoL is intentionally out of scope.

This runbook reconstructs the production configuration from the deployment conversation, not from a fresh filesystem export. Credentials are placeholders, and proposed but unconfirmed settings are explicitly identified. Compare with the live files before using it for disaster recovery.
