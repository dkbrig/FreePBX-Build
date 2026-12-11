# SIP2SIP and SIP Thor — Deployment and Recovery Runbook

**Baseline:** December 11, 2026 (initial deployment documented December 4)  
**Revision:** Final-Rev4 (illustrated) — restricted inbound TLS remediation, DNS alias investigation and RFC 5626 rollback  
**Production:** Site A (`sip`), FreePBX 17.0.33.4 / Asterisk 22.12.0  
**Platform:** Ubuntu 26.04 LTS  
**Scope:** Standard SIP2SIP trunk and inbound custom SIP domain; Site B test configuration.

> **Illustrated edition:** Mermaid diagrams are embedded in this Markdown file. Use a Mermaid-capable viewer to render them; otherwise the diagram source remains readable and editable. Figures distinguish observed evidence from reconstructed or simplified paths.

## 1. Architecture and design

Site A operates behind OPNsense 26.1 (`condo`) and initiates outbound TLS registrations to SIP Thor. Since December 9, restricted inbound TCP 5061 destination NAT also permits new signaling connections from the SIP Thor proxy allowlist. Registration-associated connections alone proved insufficient for reliable in-dialog signaling. See Section 5.3 for the required firewall configuration. The deployment uses NAT-compatible media settings. TLS protects signaling, not necessarily RTP; media encryption is not enabled on the standard trunk.

| Identity | Role | Management | Transport |
|---|---|---|---|
| 2233529733@sip2sip.info | Inbound and outbound | FreePBX GUI | TLS |
| dbrig@chilimac.org | Inbound only | Asterisk custom files | TLS |
| 2233586405@sip2sip.info | Site B testing | Native Asterisk | UDP |

```mermaid
flowchart TD
 A[External SIP caller] --> P[SIP Thor proxy]
 B[Site B test caller] --> P
 P --> W[OPNsense restricted TCP 5061 DNAT]
 W --> S[Site A standard endpoint]
 W --> C[Site A custom endpoint]
 C --> D[from-chilimac-custom: dbrig]
 D --> E[from-pstn-e164-us: 2233529733]
 S --> E
 E --> F[FreePBX inbound route: sip2sip]
 F --> G[8003 Office]
 classDef edge fill:#fff0d6,stroke:#b87516,color:#623c09
 classDef good fill:#e0f2e9,stroke:#16834b,color:#123c29
 class W edge
 class S,C,D,E,F,G good
```

**Figure 1.** Production call routing for both SIP identities.

Site B and the intersite IAX/WireGuard connection are not required for production SIP Thor operation. The custom identity is a separate account, not a SIP alias of the numeric account. The shared destination is implemented locally in the dialplan.

## 2. Prerequisites

- Operational FreePBX 17 / Asterisk 22 with PJSIP and TLS support.
- Working DNS resolution, outbound provider connectivity, stateful firewall and NAT.
- Access to Hurricane Electric DNS and SIP Thor provisioning.
- Separate SIP credentials for each account; recover them from secure storage or reset them. No passwords are included here.
- Existing self-signed TLS certificate and matching private key for `sip.chilimac.org` (see Section 5).
- Back up FreePBX and `/etc/asterisk` before changes. Preserve file ownership and permissions, especially authentication files and private keys.

## 3. Provider provisioning

### 3.1 Standard SIP2SIP account

Provider: https://sip2sip.info/  
Account registration: https://mdns.sipthor.net/register_sip_account.phtml

Use the existing account or create a replacement if necessary. A replacement may receive a different numeric identity; update every reference to the old number accordingly.

| Field | Value |
|---|---|
| SIP address | sip:2233529733@sip2sip.info |
| Username | 2233529733 |
| Realm | sip2sip.info |
| Outbound proxy | proxy.sipthor.net |
| XCAP root | https://xcap.sipthor.net/xcap-root |
| Timezone | America/Chicago |
| No-answer timeout | 35 seconds |
| Reject anonymous | No |
| Email missed calls | Yes |
| Late forking | No |
| Provider voicemail | Disabled |
| IP access list | 0.0.0.0/0 |

### 3.2 SIP Thor custom domain

Administrative portal: https://mdns.sipthor.net/provisioning_mdns.phtml?service=customers

Use the existing SIP Thor owner account. Under the SIP provisioning section, select the SIP domains view and verify that `chilimac.org` is assigned to the owner. If recreating, add the SIP domain to the appropriate owner, then add the SIP account under the SIP accounts view. The exact new-owner onboarding procedure has not been independently verified.

**Important:** The top-level Domains page is for domain registration/transfer and showed zero domains. This is expected for this deployment. The SIP domains view separately showed `chilimac.org` provisioned. Do not transfer the domain or move DNS hosting to SIP Thor.

Observed SIP domain settings: certificate, private key and match IP addresses blank; Match SIP Domain `*`; Verify cert and Require cert unchecked. These are provider-side settings, distinct from Asterisk TLS settings. No private key needs to be uploaded to SIP Thor to reproduce the observed configuration.

| Field | Value |
|---|---|
| SIP address | sip:dbrig@chilimac.org |
| Username | dbrig |
| Realm | chilimac.org |
| Display name | Chili Mac |
| Outbound proxy | proxy.sipthor.net |
| XCAP root | https://xcap.sipthor.net/xcap-root |
| Capacity (observed) | 2 |
| Timezone | America/Chicago |
| No-answer timeout | 35 seconds |
| Reject anonymous / missed-call email / late forking | No / No / No |
| Provider voicemail | Disabled |
| IP access list | 0.0.0.0/0 |

The account settings are the observed baseline, not a recommendation to weaken access controls. The administrative password appeared in an earlier screenshot; rotate it and keep the replacement outside this runbook.

## 4. Hurricane Electric DNS

Manage the existing `chilimac.org` zone at https://dns.he.net/. Preserve unrelated DNS records. Add or verify these records (zone-file notation):

```dns
; SIP service discovery — NAPTR
chilimac.org. 3600 IN NAPTR 10 100 "s" "SIPS+D2T" "" _sips._tcp.chilimac.org.
chilimac.org. 3600 IN NAPTR 20 100 "s" "SIP+D2T" "" _sip._tcp.chilimac.org.
chilimac.org. 3600 IN NAPTR 30 100 "s" "SIP+D2U" "" _sip._udp.chilimac.org.
; SIP over TLS, TCP and UDP
_sips._tcp.chilimac.org. 3600 IN SRV 100 100 5061 proxy.sipthor.net.
_sip._tcp.chilimac.org. 3600 IN SRV 100 100 5060 proxy.sipthor.net.
_sip._udp.chilimac.org. 3600 IN SRV 100 100 5060 proxy.sipthor.net.

; Optional MSRP over TLS
_msrps._tcp.chilimac.org. 3600 IN SRV 0 0 2855 msrprelay.sipthor.net.

; Optional STUN
_stun._udp.chilimac.org. 3600 IN SRV 0 0 3478 stun1.sipthor.net.
_stun._udp.chilimac.org. 3600 IN SRV 0 0 3478 stun2.sipthor.net.

; Optional XCAP
xcap.chilimac.org. 3600 IN TXT "https://xcap.sipthor.net/xcap-root/"
```

NAPTR order expresses TLS preference for clients that honor DNS service discovery; it does not prohibit UDP or TCP. The SRV records point to the provider, not the home PBX. No public A record pointing at the PBX is required for this SIP service discovery design.

### 4.1 Optional service discovery

The owner supplied the additional MSRP, STUN and XCAP records on December 7. They are retained for completeness but are not dependencies of the current voice-only PBX. The [SIP2SIP settings documentation](https://sip2sip.info/settings/) describes these services for its own domain; the custom-domain records above are the owner's corresponding DNS inventory, not a separately verified provider requirement.

| Service | Purpose | Current use |
|---|---|---|
| MSRP relay | NAT traversal for session-based instant messaging | Not used |
| STUN | NAT mapping discovery, including ICE use | Not used; custom endpoint ice_support=false |
| XCAP | SIMPLE presence lists and authorization rules | Not used |

Publishing discovery records does not activate these services on the PBX or open local firewall ports. Keep the existing NAT settings; do not enable STUN or ICE merely because the records exist. The provider documentation recommends avoiding unnecessary client NAT traversal settings. The optional records have not been independently queried or tested.

### 4.2 DNS verification

```bash
dig +noall +answer chilimac.org NAPTR
for service in _sip._udp _sip._tcp _sips._tcp; do
    dig +noall +answer "$service.chilimac.org" SRV
done
dig +noall +answer _msrps._tcp.chilimac.org SRV
dig +noall +answer _stun._udp.chilimac.org SRV
dig +noall +answer xcap.chilimac.org TXT
dig +noall +answer proxy.sipthor.net A
dig +noall +answer proxy.sipthor.net AAAA
```

Observed proxy IPv4 addresses on December 4: 37.58.58.217, 212.95.45.179, 174.142.205.46; TTL 60 seconds; no AAAA answer in supplied output. These December 4 observations are historical. Do not use fixed IPs as SIP destinations. The December 11 firewall allowlist is a deliberately accepted hybrid of known proxy addresses and DNS, subject to manual review (Section 5.3). DNS-derived identify matches may need a reload to refresh; do not assume they track every TTL change automatically.

## 5. Site A TLS transport

Configure the FreePBX Asterisk SIP Settings PJSIP TLS transport. Preserve unrelated transports and existing local networks. Observed effective settings:

| Setting | Value |
|---|---|
| Transport ID | 0.0.0.0-tls |
| Bind | 0.0.0.0:5061 |
| Method | tlsv1_2 |
| CA bundle | /etc/ssl/certs/ca-certificates.crt |
| Certificate | /etc/asterisk/keys/sip.chilimac.org.crt |
| Private key | /etc/asterisk/keys/sip.chilimac.org.key |
| Verify server | Yes |
| Verify client / require client cert | No / No |
| External signaling and media address | Site A public NAT address (observed 104.183.253.92) |
| Local networks | 192.168.48.0/24, 172.16.0.0/12, 10.0.0.0/8 |
| COS / TOS | 3 / 96 |
| Allow reload | No |

The production certificate is a locally generated self-signed X.509 certificate for `sip.chilimac.org`, replacing the earlier Let's Encrypt deployment on November 24, 2026. OPNsense ACME automation is not required for this server. Ensure the obsolete dedicated certificate deployment does not overwrite the self-signed files. The public IP is a baseline observation; use the actual current NAT address when rebuilding.

### 5.1 Self-signed certificate generation and recovery

The certificate generated on November 24, 2026 uses RSA 4096, SHA-256, SAN `DNS:sip.chilimac.org`, and a 3650-day validity period (expires November 21, 2036). The original generation command was run as root in `/root/asterisk-build-configs/certificates/self-signed-20261124` with `umask 077`:

```bash
umask 077
openssl req -x509 -newkey rsa:4096 -sha256 -days 3650 -noenc \
    -keyout sip.chilimac.org.key -out sip.chilimac.org.crt \
    -subj "/CN=sip.chilimac.org" \
    -addext "subjectAltName=DNS:sip.chilimac.org" \
    -addext "basicConstraints=critical,CA:FALSE" \
    -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
    -addext "extendedKeyUsage=serverAuth,clientAuth" \
    -addext "subjectKeyIdentifier=hash"
```

For recovery, prefer restoring the existing certificate and matching key from secure backup. Generate a replacement only if necessary, in a protected staging directory. Verify the certificate and key before installation:

```bash
openssl x509 -in sip.chilimac.org.crt -noout -subject -issuer -dates -ext subjectAltName
openssl x509 -in sip.chilimac.org.crt -pubkey -noout | openssl sha256
openssl pkey -in sip.chilimac.org.key -pubout | openssl sha256
```

The two public-key hashes must match. After securely backing up the current files, the following are recommended installation commands (not a record of the original installation commands):

```bash
install -o asterisk -g asterisk -m 0644 sip.chilimac.org.crt /etc/asterisk/keys/sip.chilimac.org.crt
install -o asterisk -g asterisk -m 0600 sip.chilimac.org.key /etc/asterisk/keys/sip.chilimac.org.key
```

The local SIP phones do not enforce server certificate validation in this deployment. A self-signed certificate provides TLS encryption but does not establish trusted server identity for clients that do not validate it. If client validation is enabled later, configure appropriate trust. Asterisk's outbound verification of SIP Thor's certificates remains enabled using the system CA bundle; the local self-signed certificate does not replace that bundle. Client certificates are not required by the local transport.

### 5.2 Transport override and activation

Add the following to `/etc/asterisk/pjsip.transports_custom_post.conf` (merge, do not overwrite unrelated settings):

```ini
[0.0.0.0-tls](+)
allow_wildcard_certs=yes
```

This allows matching wildcard server certificates without disabling server verification. Transport changes require a controlled Asterisk restart in this configuration (`allow_reload=false`).

```bash
fwconsole restart
asterisk -rx 'pjsip show transport 0.0.0.0-tls'
```

### 5.3 OPNsense restricted inbound TLS (production, December 9–11)

**Required for the validated production baseline.** The previous no-inbound-forward design is superseded. Back up OPNsense configuration before rebuilding or changing rules. No new UDP 5060 or RTP forwarding was required by this remediation.

#### Firewall → Aliases

| Field | Value |
|---|---|
| Enabled | Yes |
| Name | SIPThor_Proxies |
| Type | Host(s) |
| Refresh frequency | Days/hours blank; effective TTL 300 seconds |
| Authorization | None |
| Statistics | Unchecked |
| Description | SIPThor authorized signaling proxies |

Content (one entry per line):

```text
108.163.134.186
174.142.205.46
212.95.45.179
37.58.58.217
proxy.sipthor.net
```

These are the four known addresses as of December 11, not a provider-guaranteed exhaustive or permanent list. The hostname adds current DNS answers; static entries survive DNS rotation. Review static entries against provider information periodically and when calls fail. Do not substitute a hostname-only alias without resolving the retention limitation described in Section 13.1.

#### Firewall → NAT → Destination NAT (DNAT)

| Field | Value |
|---|---|
| Interface | WAN (igc0) |
| IP version / protocol | IPv4 / TCP |
| Source | SIPThor_Proxies |
| Source port | Any (remote connections may use ephemeral ports) |
| Destination | WAN address |
| Destination port | 5061 (sip-tls) |
| Redirect target | 192.168.48.253 |
| Redirect port | 5061 |
| Filter rule association | Manage separately; explicit WAN pass rule below |

#### Firewall → Rules → WAN

| Field | Value |
|---|---|
| Action / direction | Pass / in |
| Quick | Yes |
| IP version / protocol | IPv4 / TCP |
| Source / source port | SIPThor_Proxies / Any |
| Destination / port | 192.168.48.253 / 5061 |
| State | Keep state |

The WAN filter matches the translated destination. Preserve default routing behavior; observed reply-to uses WAN gateway 104.183.252.1. NAT reflection was not required for the tested external path; its actual setting was not independently recorded. Do not add a broad WAN pass rule. Apply and inspect effective rules, not just GUI entries.

```sh
pfctl -t SIPThor_Proxies -T show
pfctl -sn | grep 5061
pfctl -sr | grep sip-tls
pfctl -ss | grep 5061
```

Observed effective rules (label omitted):

```text
rdr on igc0 inet proto tcp from <SIPThor_Proxies> to (igc0) port = sip-tls -> 192.168.48.253 port 5061
pass in quick on igc0 reply-to (igc0 104.183.252.1) inet proto tcp from <SIPThor_Proxies> to 192.168.48.253 port = sip-tls flags S/SA keep state
```

WAN address at validation: 104.183.253.92; LAN interface igc1. Use current addresses on recovery. PF may display service names rather than numeric ports. ALTQ warnings are informational for these checks. Existing outbound TLS states and new inbound states can coexist. The source restriction is an IP allowlist, not mutual TLS authentication; maintain PBX security and current proxy ownership checks.

Rollback: disable the dedicated WAN pass and DNAT rules, apply, and verify effective rules. Existing states may persist; selectively remove only affected states if required during a maintenance window. This rollback restores the prior architecture and may reintroduce the 32-second disconnect. Do not flush all states or remove unrelated rules.


#### Visual packet path — restricted inbound TLS

```mermaid
flowchart TD
 P["SIP Thor proxy<br/>Source port: any"] --> W["WAN igc0<br/>104.183.253.92:5061"]
 X["Other Internet sources"] --> W
 W --> Q{"Source in<br/>SIPThor_Proxies?"}
 Q -->|Yes| N["DNAT to 192.168.48.253:5061"]
 Q -->|No| B["No matching SIP Thor DNAT/pass rule"]
 N --> F["WAN pass rule<br/>Translated destination / keep state"]
 F --> A["LAN igc1 → Asterisk TLS listener"]
 classDef good fill:#e0f2e9,stroke:#16834b,color:#123c29
 classDef bad fill:#fce3e3,stroke:#b91c1c,color:#681717
 classDef gate fill:#fff0d6,stroke:#b87516,color:#623c09
 class P,N,F,A good
 class B bad
 class Q gate
```

**Figure 2.** Dedicated SIP Thor rule path. Other sources do not match these rules; the existing WAN policy governs them. The allowlist is not cryptographic authentication. RTP is not forwarded by this rule.

## 6. Standard SIP2SIP trunk (FreePBX GUI)

Connectivity > Trunks > Add PJSIP Trunk. Reproduce the following settings, then Submit and Apply Config.

### 6.1 General

| Field | Value |
|---|---|
| Trunk name | sip2sip.info |
| Hide CallerID | No |
| Outbound CallerID | 2233529733 |
| CID options | Allow Any CID |
| Maximum channels | Blank |
| Dial options | System (T) |
| Continue if busy / Disable trunk / Monitor failures | No / No / No |

### 6.2 PJSIP General

| Field | Value |
|---|---|
| Username | 2233529733 |
| Auth username | Blank |
| Secret | Actual SIP account password |
| Authentication | Outbound |
| Registration | Send |
| Language | Default |
| SIP server | sip2sip.info |
| SIP server port | 5060 |
| Context | from-pstn-e164-us |
| Transport | 0.0.0.0-tls |

The GUI server port is 5060 as observed, but generated server URI has no explicit port and the selected transport is TLS. Preserve the working combination rather than inferring a UDP connection from the GUI port.

### 6.3 PJSIP Advanced and codecs

| Field | Value |
|---|---|
| DTMF | Auto |
| Send Line in Registration / Send Connected Line | Yes / Yes |
| Permanent Auth Rejection / Allow Unauthenticated | No / No |
| Forbidden / Fatal / General retry | 30 / 30 / 60 seconds |
| Expiration / Max retries | 3600 / 10000 |
| Qualify frequency | 60 |
| Outbound proxy | `sip:proxy.sipthor.net\;lr` |
| User = Phone | No |
| Contact user | 2233529733 |
| From domain / From user | Blank / Blank |
| Client URI | sip:2233529733@sip2sip.info |
| Server URI | sip:sip2sip.info |
| Media address / AOR / Match (Permit) | Blank |
| AOR contact | sip:sip2sip.info |
| Support Path / T.38 / Fax detect | No / No / No |
| Trust RPID/PAI / Send RPID/PAI / Private CID | No / No / No |
| Match inbound authentication | Default |
| Inband progress / Direct media / Rewrite contact | No / No / No |
| RTP symmetric / Force rport | Yes / Yes |
| Media encryption | None |
| Message context | Blank |
| Codecs (ordered) | g722, ulaw, alaw |

### 6.4 Generated configuration reference

Do not manually edit FreePBX-generated files. Compare the generated objects with the baseline below.

`pjsip.endpoint.conf`:

```ini
[sip2sip.info]
type=endpoint
transport=0.0.0.0-tls
context=from-pstn-e164-us
disallow=all
allow=g722,ulaw,alaw
aors=sip2sip.info
send_connected_line=yes
rtp_keepalive=0
language=en
outbound_proxy=sip:proxy.sipthor.net\;lr
outbound_auth=sip2sip.info
contact_user=2233529733
user_eq_phone=no
t38_udptl=no
t38_udptl_ec=none
fax_detect=no
trust_id_inbound=no
t38_udptl_nat=no
direct_media=no
rtp_symmetric=yes
dtmf_mode=auto
```

`pjsip.aor.conf`:

```ini
[sip2sip.info]
type=aor
qualify_frequency=60
contact=sip:sip2sip.info
outbound_proxy=sip:proxy.sipthor.net\;lr
```

`pjsip.registration.conf`:

```ini
[sip2sip.info]
type=registration
transport=0.0.0.0-tls
outbound_auth=sip2sip.info
retry_interval=60
fatal_retry_interval=30
forbidden_retry_interval=30
max_retries=10000
expiration=3600
auth_rejection_permanent=no
line=yes
endpoint=sip2sip.info
contact_user=2233529733
server_uri=sip:sip2sip.info
client_uri=sip:2233529733@sip2sip.info
outbound_proxy=sip:proxy.sipthor.net\;lr
```

`pjsip.identify.conf`:

```ini
[sip2sip.info]
type=identify
endpoint=sip2sip.info
match=sip2sip.info
```

FreePBX generates the authentication object using the GUI credentials. The identify object uses `match=sip2sip.info` rather than hardcoded IP addresses. Asterisk defaults to `srv_lookups=yes`, satisfying the SIP2SIP DNS SRV lookup requirement without an explicit configuration entry. The effective value (`srv_lookups=true`) was confirmed using `pjsip show identify sip2sip.info`. The IP addresses displayed by the CLI are obtained through DNS resolution and are not manually configured. DNS-based identification does not guarantee continuous refresh according to DNS TTLs; if SIP Thor changes its infrastructure addresses, the identify object may need to be reloaded to resolve the updated addresses.

## 7. Custom SIP identity (native PJSIP)

Merge these sections into the existing custom files under `/etc/asterisk`. Do not replace unrelated content. The endpoint is inbound-only by design; outbound registration still needs authentication.

### 7.1 AOR — pjsip.aor_custom.conf

```ini
[sip2sip-chilimac-aor]
type=aor
contact=sip:sip2sip.info
qualify_frequency=60
outbound_proxy=sip:proxy.sipthor.net\;lr
```

The contact intentionally remains `sip:sip2sip.info`. The outbound proxy is now explicitly configured on the AOR so OPTIONS qualification follows the provider proxy path, consistent with the standard trunk.

### 7.2 Endpoint — pjsip.endpoint_custom.conf

```ini
[sip2sip-chilimac]
type=endpoint
transport=0.0.0.0-tls
context=from-chilimac-custom
disallow=all
allow=g722,ulaw,alaw
aors=sip2sip-chilimac-aor
from_user=dbrig
from_domain=chilimac.org
outbound_proxy=sip:proxy.sipthor.net\;lr
direct_media=no
rtp_symmetric=yes
force_rport=yes
rewrite_contact=yes
dtmf_mode=rfc4733
send_connected_line=yes
```

Endpoint outbound_auth and contact_user are intentionally omitted; registration handles authentication and contact identity. No outbound route uses this endpoint. Codec ordering now matches the standard trunk; actual negotiated codec depends on SDP negotiation.

### 7.3 Registration — pjsip.registration_custom.conf

```ini
[sip2sip-chilimac-reg]
type=registration
transport=0.0.0.0-tls
outbound_auth=sip2sip-chilimac-auth
server_uri=sip:chilimac.org
client_uri=sip:dbrig@chilimac.org
outbound_proxy=sip:proxy.sipthor.net\;lr
contact_user=dbrig
expiration=3600
retry_interval=60
forbidden_retry_interval=30
fatal_retry_interval=30
auth_rejection_permanent=no
line=yes
max_retries=10000
endpoint=sip2sip-chilimac
```

### 7.4 Authentication — pjsip.auth_custom.conf

```ini
[sip2sip-chilimac-auth]
type=auth
auth_type=userpass
username=dbrig
password=REPLACE_WITH_ACTUAL_SIP_PASSWORD
```

The short authentication username is intentional. The full URI belongs in client_uri. The authentication object resides in its own custom file, not the registration file. The custom registration now explicitly sets `max_retries=10000`, matching the standard trunk. At the general retry interval of 60 seconds this represents about 6.94 days of retries; actual recovery behavior depends on failure type and applicable retry interval.

### 7.5 Endpoint identification

No active identify object is configured for the custom endpoint. `line=yes` adds a registration-associated line parameter to Contact; when the provider returns that parameter on an incoming request, Asterisk can associate it with the registration's endpoint. This is the working mechanism used to distinguish the two accounts even when they share provider IPs. It is endpoint identification, not independent caller authentication.

The earlier custom identify object matching 108.163.134.186 remains commented out in `pjsip.identify_custom.conf` and is not active. Do not recreate it. Overlapping IP identify objects would risk ambiguous endpoint selection.

### 7.6 Custom inbound dialplan — extensions_custom.conf

```ini
[from-chilimac-custom]
exten => dbrig,1,NoOp(Incoming SIP Thor call for dbrig)
 same => n,Goto(from-pstn-e164-us,2233529733,1)
```

Only the intended URI user is mapped. Do not route external calls into `from-internal` or add a broad wildcard that grants access to outbound dialing.

### 7.7 Include verification and reload

FreePBX generated files and custom include chains must load the custom objects. Check the actual include hierarchy, not just the top-level pjsip.conf:

```bash
cd /etc/asterisk
grep -n '^#include' pjsip.conf pjsip.*.conf
fwconsole reload
asterisk -rx 'pjsip show registration sip2sip-chilimac-reg'
asterisk -rx 'pjsip show endpoint sip2sip-chilimac'
asterisk -rx 'pjsip show aor sip2sip-chilimac-aor'
asterisk -rx 'dialplan show from-chilimac-custom'
```

The top-level baseline includes pjsip_custom.conf, generated transport/endpoint/AOR/auth/registration/identify files, their custom_post counterparts, and pjsip_custom_post.conf. The active custom objects were verified at runtime. Do not duplicate include directives merely because the custom files are not listed directly in the top-level file.

## 8. FreePBX call routing

### 8.1 Inbound route

Connectivity > Inbound Routes:

| Field | Value |
|---|---|
| Description | sip2sip |
| DID | 2233529733 |
| CallerID | ANY |
| CID priority | No |
| Alert info / Ringer override | None / None |
| CID name prefix | Blank |
| Music on hold | Default |
| Destination | Extensions > 8003 Office |

The standard endpoint enters `from-pstn-e164-us` directly. The custom endpoint first maps `dbrig` to the numeric DID. Both proceed through `from-pstn` and the generated DID route to `from-did-direct,8003,1`. The observed generated context was `ext-did-0002`; its numeric suffix may change after recreation. Do not hardcode it.

### 8.2 Outbound route

Connectivity > Outbound Routes:

| Field | Value |
|---|---|
| Route name | to_sip2sip |
| Route CID / Password | Blank |
| Override extension | No |
| Route type | Neither Emergency nor Intra-Company |
| Music on hold | default |
| Timezone / Time group | System / Permanent Route |
| Trunk sequence | sip2sip.info only |
| Congestion | Normal Congestion |

Dial patterns (no prepend, prefix or CID restriction):

| Match pattern | Purpose |
|---|---|
| 223NXXXXXX | Numeric SIP2SIP accounts |
| 3333 | Provider media test |
| 4444 | Provider echo test |

Ensure this route precedes broader overlapping outbound routes where necessary. Exact relative route order was not supplied. The custom SIP identity is not an outbound trunk.

## 9. Site B — optional test platform

Site B (`sip5`) uses manually managed Asterisk PJSIP configuration. The following is the supplied original account configuration, excluding the historical disable comment. That comment did not actually disable the uncommented objects. Use an existing UDP transport named `transport-udp` or adapt to the local transport name. This is an outbound test endpoint; no inbound context or identify object was supplied.

```ini
[sip2sip.info]
type = auth
auth_type = userpass
username = 2233586405
password = REPLACE_WITH_SITE_B_SIP_PASSWORD

[sip2sip.info]
type = aor
contact = sip:sip2sip.info
outbound_proxy=sip:proxy.sipthor.net\;lr

[sip2sip.info]
type = endpoint
transport = transport-udp
disallow = all
allow = ulaw,alaw,g722
dtmf_mode = auto
aors = sip2sip.info
outbound_auth = sip2sip.info
from_user = 2233586405
contact_user= 2233586405
from_domain = sip2sip.info
direct_media = no
rtp_symmetric = yes
force_rport = yes
rewrite_contact = yes
outbound_proxy=sip:proxy.sipthor.net\;lr

[sip2sip.info]
type=registration
transport=transport-udp
outbound_auth=sip2sip.info
retry_interval=60
fatal_retry_interval=30
forbidden_retry_interval=30
max_retries=10000
expiration=3600
auth_rejection_permanent=no
line=yes
endpoint=sip2sip.info
contact_user=2233586405
server_uri=sip:sip2sip.info
client_uri=sip:2233586405@sip2sip.info
outbound_proxy=sip:proxy.sipthor.net\;lr
```

Add to the existing `[internal]` context in Site B `extensions.conf`:

```ini
exten => 6831,1,Dial(PJSIP/2233529733@sip2sip.info)
exten => 6832,1,NoOp(Calling dbrig@chilimac.org via SIP Thor)
 same => n,Dial(PJSIP/sip2sip.info/sip:dbrig@chilimac.org,60)
 same => n,NoOp(Dial status: ${DIALSTATUS})
 same => n,Hangup()
```

6831 uses endpoint/AOR-based dialing; 6832 explicitly supplies a destination SIP URI while using the same authenticated endpoint. Do not create a second endpoint just for the custom destination.

```bash
asterisk -rx 'pjsip reload'
asterisk -rx 'dialplan reload'
asterisk -rx 'pjsip show registrations'
asterisk -rx 'dialplan show 6831@internal'
asterisk -rx 'dialplan show 6832@internal'
```

## 10. Acceptance testing

### 10.1 Site A baseline checks

```bash
asterisk -rx 'core show version'
fwconsole --version
asterisk -rx 'pjsip show transports'
asterisk -rx 'pjsip show registrations'
asterisk -rx 'pjsip show endpoints'
asterisk -rx 'pjsip show identifies'
asterisk -rx 'pjsip show contacts'
asterisk -rx 'pjsip show registration sip2sip.info'
asterisk -rx 'pjsip show registration sip2sip-chilimac-reg'
asterisk -rx 'pjsip show identify sip2sip.info'
asterisk -rx 'dialplan show 2233529733@from-pstn-e164-us'
asterisk -rx 'dialplan show 2233529733@from-pstn'
asterisk -rx 'dialplan show 2233529733@ext-did'
```

Expected: both SIP registrations Registered; TLS transport bound to 5061; both AOR contacts Avail; only the standard account has an active SIP2SIP identify object. Other existing trunks and extensions should remain operational.

### 10.2 Functional checks

- From a Site A phone, dial 3333 and 4444 to verify outbound provider calls.
- From Site B, dial 6831; Site A extension 8003 should ring.
- From Site B, dial 6832; Site A extension 8003 should ring through the custom context.
- Answer both calls and verify bidirectional audio, hangup and DTMF where applicable.
- Verify provider Devices pages show the Site A FreePBX user agent with TLS registrations for both identities.
- Verify the custom account History page shows the Site B caller. Supplied history includes a 27-second call on December 2, 2026.
- Confirm both registrations recover after a controlled restart and repeat the call tests. Verify the restricted TCP 5061 DNAT and matching WAN rule (Section 5.3); do not expose SIP to arbitrary Internet sources.

The supplied December 4 runtime output confirms both accounts Registered and both contacts Avail. The user reports the deployment functional. The history and runtime evidence do not independently prove every acceptance test above was performed; use the checklist on rebuild.

### 10.3 December 7 production runtime validation

After the December 6 custom configuration refinements, the supplied December 7 CLI output confirmed:

| Check | Observed result |
|---|---|
| Standard and custom SIP2SIP registrations | Registered |
| All PJSIP registrations | 3 of 3 Registered |
| All PJSIP contacts | 9 of 9 Avail |
| Custom registration | max_retries=10000, expiration=3600, retry_interval=60, fatal/forbidden retry=30 |
| Registration association | line=true, endpoint=sip2sip-chilimac |
| Custom AOR | outbound_proxy=sip:proxy.sipthor.net;lr, qualify_frequency=60, qualify_timeout=3 seconds |
| Custom endpoint | (g722\|ulaw\|alaw), from-chilimac-custom, TLS on 5061 |
| NAT/media settings | direct_media=false, rtp_symmetric=true, rewrite_contact=true, force_rport=true |
| Standard AOR OPTIONS RTT | 149.610 ms |
| Custom AOR OPTIONS RTT | 568.818 ms |

Both SIP2SIP contacts were available. The higher custom AOR RTT is a single observation within the three-second qualification timeout, not RTP latency or evidence of a fault. No further tuning is indicated by this snapshot. 

### 10.4 December 7 end-to-end acceptance

The owner subsequently confirmed successful end-to-end calling, including making and receiving calls involving both `2233529733@sip2sip.info` and `sip:dbrig@chilimac.org`. Runtime and functional calling acceptance are complete based on the supplied CLI evidence and owner confirmation. The exact originating endpoint/account for outbound calls involving the custom URI was not specified; this does not establish outbound authentication using the custom identity itself. The documented custom endpoint remains inbound-only. Separate DTMF, restart recovery and detailed audio checks were not explicitly reported; retain the checklist for future rebuilds.

### 10.5 December 11 final acceptance (Rev3)

Following restricted DNAT implementation and RFC 5626 rollback, the owner explicitly confirmed final end-to-end testing complete. The requested acceptance procedure was to call 6831 and 6832 from Site B, maintain each answered call for at least two minutes, verify two-way audio and normal hangup. The owner confirmed the overall test, rather than supplying separate measured durations or new packet traces for each call. Technical remediation is closed; reboot recovery and experimental firewall-object cleanup were not separately confirmed.

Final registration snapshot:

| Registration | Status | Remaining expiry (seconds) |
|---|---|---:|
| callcentric | Registered | 8 |
| sip2sip-chilimac-reg | Registered | 2048 |
| sip2sip.info | Registered | 3233 |

All three were registered. Custom runtime settings: support_outbound=no, support_path=false, contact_header_params empty, line=true, security_negotiation=no, expiration=3600, max_retries=10000. The pre-experiment configuration comparison returned no differences. No further reload or restart was needed.

## 11. Troubleshooting

| Symptom | Investigation |
|---|---|
| Registration rejected | Check username, realm, secret, client/server URI and proxy; distinguish initial digest challenge from final rejection. |
| TLS verification fails | Check system time, CA bundle, certificate chain, wildcard matching and actual peer name. Do not disable verification as a routine fix. |
| Custom calls hit standard endpoint | Inspect REGISTER Contact and inbound INVITE for the line parameter; verify registration endpoint association and absence of overlapping custom identify objects. |
| Registration works but phone does not ring | Verify Request-URI user, custom context, numeric DID mapping and FreePBX inbound destination. |
| Endpoint unavailable | Inspect OPTIONS qualification, DNS, proxy reachability and firewall state. Qualification alone does not prove call success. |
| Answered call drops after about 32 seconds | Check missing ACK, repeated INVITE 200 OK responses, restricted DNAT, WAN pass rule and proxy alias membership. See Section 11.1. |
| One-way audio | Inspect SDP addresses, RTP traffic, NAT state and symmetric RTP; keep direct media disabled. |
| Provider addresses change | Recheck DNS, PF allowlist and runtime identify matches separately. Verify provider ownership before updating static entries; reload PJSIP only if needed and retest. |
| Site B cannot dial | Confirm endpoint exists and registration works; use the explicit URI syntax for 6832. |
| Custom registration stops retrying | Check registration state and logs; effective max_retries is now 10000. Investigate the failure type, retry exhaustion and provider connectivity before taking corrective action. |

Temporary signaling trace:

```bash
asterisk -rvvv
```

At the CLI:

```text
pjsip set logger on
```

Place one test call, inspect REGISTER/INVITE, responses, Contact/line, selected endpoint and dialplan execution. Then:

```text
pjsip set logger off
```

SIP traces can expose account identifiers, network addresses and authentication material. Redact before sharing. A 401 or 407 challenge followed by successful authenticated signaling is normal; a persistent rejection is not.

### 11.1 December 9 incident: answered calls disconnect after approximately 32 seconds

Symptoms: both numeric and custom URI calls could ring and answer, but disconnected after approximately 32 seconds. Registration and OPTIONS qualification alone did not detect the fault. Site B SIP trace showed repeated INVITE 200 OK responses and repeated ACK transmission toward the provider. Site A verbose output showed normal bridge creation and teardown, without an explicit RTP timeout. The timing was consistent with an unacknowledged INVITE final response (64 × T1 at 500 ms), not proof of an RTP or session-refresh timeout.

WAN/LAN packet captures showed established TLS flows and new inbound SYNs from 212.95.45.179 to public TCP 5061 that were not forwarded to the PBX. The encrypted captures cannot identify individual SIP messages. Together with the SIP trace and successful restricted DNAT test, this supports the diagnosis that new inbound signaling connections were blocked. The provider's internal routing logic was not independently established.

After implementing Section 5.3, an answered call survived two minutes. Subsequent custom URI tracing showed ACK and BYE arriving on separate TLS connections. Final acceptance was confirmed December 11 after removing experimental registration options.

#### Visual incident analysis — before and after

```mermaid
sequenceDiagram
 participant P as SIP Thor
 participant F as OPNsense
 participant A as Asterisk
 Note over P,A: Before remediation — reconstructed signaling path
 A->>F: Outbound TLS connection / REGISTER
 F->>P: Forward registration
 P-->>A: INVITE via established signaling path
 A-->>P: 200 OK
 rect rgb(252,225,225)
 P->>F: New inbound TCP SYN to 5061
 Note over F: No matching inbound DNAT/pass
 F--xA: New connection not forwarded
 Note over P,A: SIP ACK does not reach Asterisk
 end
 loop Final response retransmissions
 A-->>P: 200 OK
 end
 Note over A: Approx. 32 seconds — call cleared
```

**Figure 3.** Reconstructed failure mechanism, based on the WAN/LAN SYN comparison and SIP retransmission evidence. Encrypted TCP captures alone cannot identify which SIP request a blocked connection would have carried. Dashed signaling arrows abstract the existing TLS path.

```mermaid
sequenceDiagram
 participant P as SIP Thor 212.95.45.179
 participant F as OPNsense TCP 5061
 participant A as Asterisk 192.168.48.253
 Note over P,A: December 10 signaling example
 P->>F: INVITE / TLS source port 5061
 F->>A: Deliver INVITE
 A-->>P: 200 OK
 rect rgb(255,239,211)
 P->>F: ACK / new TLS source port 48471
 F->>A: Allowed by restricted DNAT and WAN pass
 end
 Note over P,A: Call established / RTP media exchanged separately
 rect rgb(255,239,211)
 P->>F: BYE / new TLS source port 53553
 F->>A: Allowed by restricted DNAT and WAN pass
 end
 A-->>P: 200 OK
 Note over P,A: Normal call termination
```

**Figure 4.** Successful signaling example from the December 10 investigation. Orange regions emphasize requests on separate TCP connections; source ports are historical examples, not firewall restrictions. The response paths are simplified and RTP is separate from SIP TLS. This figure summarizes the historical trace, not a new capture.

Diagnostic sequence if symptoms recur:

1. Check registrations and both AORs, then verify current PF alias membership and effective DNAT/pass rules.
2. Use `tmux` or GNU screen on Linux before long-running captures; on OPNsense use separate SSH sessions if a multiplexer is unavailable. Capture only for a bounded test and stop with Ctrl-C.
3. On Site A and Site B, enable `pjsip set logger on` in the Asterisk CLI, place a test call and correlate Call-ID, CSeq, tags, Contact, Record-Route, ACK and BYE. Disable logging afterward.
4. On OPNsense, compare simultaneous WAN and LAN captures:

```sh
tcpdump -ni igc0 -nn -tttt -s0 'tcp port 5061'
tcpdump -ni igc1 -nn -tttt -s0 'host 192.168.48.253 and tcp port 5061'
```

Run these in separate sessions. A WAN SYN with no corresponding LAN SYN or response suggests a filtering/NAT issue; check the source against the allowlist. A TCP ACK is not a SIP ACK. Protect logs and captures; do not publish credentials or digest material.

5. Repeat 6831 and 6832 for at least two minutes each after correction. Do not change RTP timeouts or open arbitrary WAN ports simply to mask a signaling failure.

Site B also experienced a separate PJSIP taskprocessor backlog and stalled REGISTER processing earlier in the investigation; restart restored processing. A deadlock was not proven. If recurring, collect `core show taskprocessors`, registration state and logs before a controlled restart. Site B test endpoint direct_media=no and rtp_timeout=0 were used during troubleshooting; do not confuse these with the Site A firewall fix.

## 12. Recovery, maintenance and rollback

1. Restore the base FreePBX/Asterisk platform, self-signed TLS certificate and matching private key (Section 5), and local network settings.
2. Restore or verify SIP Thor accounts and Hurricane Electric DNS records.
3. Restore FreePBX GUI-managed trunk and routes from backup or recreate through the GUI.
4. Merge the custom AOR, endpoint, registration, authentication, transport override and dialplan sections into their persistent files.
5. Restore credentials securely and preserve ownership and permissions.
6. Apply configuration; restart during a maintenance window if TLS transport settings or certificate files changed.
7. Restore and verify the restricted OPNsense alias, DNAT and WAN rule in Section 5.3.
8. Execute acceptance tests before declaring recovery complete.

For rollback, restore previous custom files and FreePBX settings, reload, and restart only if transport changes require it. If custom domain provisioning must be removed, remove its registration and routing without disturbing the numeric account. Avoid deleting unrelated SIP objects or DNS records.

Back up OPNsense configuration XML, FreePBX database/configuration, custom files, self-signed certificate and matching private key, DNS record inventory and provider provisioning details. Keep secrets separately protected. Periodically check registrations, certificate expiration, DNS resolution and call behavior. No new inbound firewall exposure should be introduced simply to troubleshoot a failed registration.

## 13. Baseline limitations and design history

- December 6–7 refinements: explicit custom AOR proxy, aligned codecs and retry limit, and confirmed separate authentication file. Runtime validation and owner-confirmed end-to-end calling passed December 7. Optional DNS service records documented. The hybrid management model is retained. Automated registration monitoring is deferred by owner choice; manual CLI checks and native registration retries remain the operational approach.

- November 24 certificate change: the dedicated Let's Encrypt deployment was superseded by a locally generated self-signed certificate; no ACME renewal automation is required for this server.
- Earlier UDP experiments on Site A are superseded by the final TLS configuration.
- Earlier fixed-IP custom identify configuration is retired; standard hostname-derived identify remains active.
- The unrelated `sip-endpoint-services` configuration is deliberately excluded.
- No custom domain outbound calling is implemented.
- Exact provider onboarding for a brand-new administrative account, unrelated OPNsense rules and Site B base transport definition are outside the supplied configuration scope. Restore these from their own operational documentation where needed.
- The original Site B comment dated November 9 said disable for now, but the supplied objects are active syntax. Treat Site B as optional; disable the actual registration/configuration if testing is no longer needed.
- This runbook records the supplied working baseline, not a live audit or a newly executed deployment. No production changes were made in preparing it.

### 13.1 DNS alias investigation (December 11; closed)

The owner created an unreferenced Host(s) alias `SIPThor_DNS_Test` containing only `proxy.sipthor.net`. Repeated DNS queries returned rotating subsets of three or four IPv4 addresses. Initially PF held all four; by the later inspection it held only 37.58.58.217, 108.163.134.186 and 174.142.205.46. The missing 212.95.45.179 had previously originated inbound signaling. Production remained protected by its static entries.

Installed OPNsense source examined:

- `/usr/local/opnsense/scripts/filter/update_tables.py`: collects resolved alias/dependency content and replaces PF contents when required.
- `lib/alias/base.py` beneath the filter scripts directory: creates a fresh DNS response set, requests A and AAAA, follows CNAMEs and collects addresses. Ordinary DNS errors can be handled internally rather than propagated.
- `lib/alias/__init__.py`: `resolve()` reads prior content for exception rollback, not historical union for Host(s); `pre_process()` can read existing PF contents for external/interface aliases. `expired()` compares hash file mtime against configured TTL. `resolve()` updates hash mtime even when content is unchanged.

Generated `/usr/local/etc/filter_tables.conf` confirmed `<ttl>300</ttl>` for both Host(s) aliases. Root cron invokes `update_tables.py --quick` every minute under `flock`; configd `refresh_aliases` invokes the same script without quick mode. Actual DNS refresh occurs when eligible, typically around five to six minutes, not every minute. DNS TTL and alias TTL are distinct.

Cache files under `/var/db/aliastables/`: `.md5.txt` is configuration checksum and refresh timestamp; `.self.txt` holds direct resolved content; `.txt` holds combined content. Complete DNS failure could empty a hostname-only alias if errors are handled internally; this was inferred from code, not deliberately tested. The previous content is restored for exceptions reaching the outer handler.

Read-only maintenance checks on `condo` (single-line commands compatible with its shell):

```sh
configctl unbound status
configctl dnsmasq status
drill proxy.sipthor.net
drill @1.1.1.1 proxy.sipthor.net
pfctl -t SIPThor_Proxies -vT show
ls -lT /var/db/aliastables/SIPThor*
grep -B 3 -A 12 '<name>SIPThor_Proxies</name>' /usr/local/etc/filter_tables.conf
```

Unbound is the existing primary resolver, forwarding to Cloudflare per owner description. `/etc/resolv.conf` lists loopback first, then Cloudflare IPv4/IPv6. `service unbound status` incorrectly reported stopped; `configctl unbound status` correctly reported PID 27273, matching process and socket evidence. Exact RC discrepancy was not investigated further.

**Decision:** retain hybrid static/dynamic `SIPThor_Proxies`. No custom scripts or DNS architecture changes. This is a conscious maintenance tradeoff: new addresses can disappear on refresh and retired static addresses can remain authorized until manually removed. Seek a provider-maintained complete signaling allowlist if infrastructure changes.

#### Visual DNS alias behavior

```mermaid
flowchart TD
 D["proxy.sipthor.net<br/>Rotating DNS answers"] --> R["Alias refresh<br/>TTL 300 seconds"]
 R --> H["Hostname-only test alias"]
 R --> U["Production hybrid alias"]
 H --> T["Latest answer: 37.58.58.217<br/>108.163.134.186<br/>174.142.205.46"]
 T --> L["212.95.45.179 missing<br/>New connections may be blocked"]
 S["Four known static proxy IPs"] --> U
 U --> K["Union of static entries<br/>and current DNS answers"]
 K --> V["All four known proxies retained<br/>New DNS addresses included while resolved"]
 classDef bad fill:#fce3e3,stroke:#b91c1c,color:#681717
 classDef good fill:#e0f2e9,stroke:#16834b,color:#123c29
 class L bad
 class K,V good
```

**Figure 5.** Observed hostname-only address loss versus the retained production strategy. The hybrid alias does not guarantee discovery or retention of every future proxy.

### 13.2 Dnsmasq alternative (investigated, not adopted)

Dnsmasq 2.93 installed with ipset and DNSSEC compiled support; service initially stopped. Port 53053 was unused. An unreferenced External alias `SIPThor_Dynamic` was created and verified empty with statistics enabled. Proposed experiment: Dnsmasq on 53053, explicit `proxy.sipthor.net` upstream 1.1.1.1:53, no system-defined DNS forwarding, no DHCP/RA, external alias accumulation with proposed 86400-second expiry. Unbound would eventually selectively forward the domain to loopback port 53053. Direct upstream avoids a forwarding loop even when both services use Cloudflare.

Loopback was unavailable in the GUI interface selector; LAN-only binding was considered but not validated. No direct-query accumulation, expiration, reboot recovery or DNSSEC behavior was demonstrated. DNS-derived membership cannot guarantee coverage of inbound-only provider proxies. Owner chose not to add this complexity. Do not implement these experimental settings as part of recovery.

Cleanup still to verify: discard any saved experimental Dnsmasq settings, ensure service disabled, remove `SIPThor_Dynamic` and `SIPThor_DNS_Test` if still present and unreferenced. Preserve production alias and rules. This administrative cleanup is not a blocker to validated calling.

### 13.3 RFC 5626 outbound experiment (rolled back and verified)

Asterisk 22 exposes `support_outbound` to advertise outbound support and `contact_header_params` to append Contact parameters. Source review distinguished low-level PJSIP registration handling from PJSUA account-level outbound flow management. Advertising support alone does not establish complete RFC 5626 behavior; RFC 5923 connection reuse is a separate mechanism.

The custom registration was temporarily configured with `support_outbound=yes`, `support_path=yes` and Contact header parameters `reg-id=1` and a stable `+sip.instance` UUID. REGISTER traces showed Supported: path, outbound and the requested Contact parameters. Successful authenticated 200 OK responses did not contain Require: outbound; no Flow-Timer was observed. Flow-Timer is optional, but the missing outbound confirmation means negotiation was not established in these tests. This is not proof that the provider never supports RFC 5626. Provider Contact received parameters described NAT mapping; they did not establish outbound flow negotiation. Re-registration could select a different proxy. Manual `pjsip send register` was observed to unregister then register, so do not treat it as interruption-free.

The experiment did not replace the need for restricted inbound TLS. All three temporary options were removed from `/etc/asterisk/pjsip.registration_custom.conf`; original `line=yes` was retained. December 11 verification:

```sh
diff -u /etc/asterisk/pjsip.registration_custom.conf.pre-rfc5626 /etc/asterisk/pjsip.registration_custom.conf
asterisk -rx 'pjsip show registration sip2sip-chilimac-reg'
asterisk -rx 'pjsip show registrations'
```

Diff returned no output; runtime contact_header_params empty, support_outbound=no, support_path=false, line=true. All three registrations Registered. No further reload or restart necessary. Final end-to-end testing confirmed by owner. Retain the pre-experiment backup as a recovery reference, not an active include.

#### Visual RFC 5626 experiment outcome

```mermaid
sequenceDiagram
 participant A as Asterisk custom registration
 participant P as SIP Thor
 A->>P: REGISTER (Supported: path, outbound; reg-id; instance)
 P-->>A: 401 authentication challenge
 A->>P: Authenticated REGISTER
 P-->>A: 200 OK (no Require: outbound)
 Note over A,P: Registration succeeds; outbound negotiation not established
 Note over A: Remove experimental parameters; retain line=yes
 Note over A,P: Restricted inbound TLS remains required for validated baseline
```

**Figure 6.** Registration success did not establish RFC 5626 negotiation in the experiment. The sequence abstracts the observed authenticated registration and does not imply that SIP Thor never supports outbound.

## 14. References

- SIP2SIP: https://sip2sip.info/
- SIP2SIP settings (service discovery, presence, MSRP and STUN): https://sip2sip.info/settings/
- SIP2SIP help: https://sip2sip.info/help/
- SIP Thor provisioning: https://mdns.sipthor.net/provisioning_mdns.phtml?service=customers
- SIP Thor domain registration view: https://mdns.sipthor.net/dns_zone.phtml?zType_form=domains
- Hurricane Electric DNS: https://dns.he.net/
- Asterisk documentation: https://docs.asterisk.org/
- Source baseline: supplied provider and FreePBX screenshots, DNS output, native PJSIP files, Asterisk runtime output and Site B dialplan/configuration.

- RFC 5626: https://www.rfc-editor.org/rfc/rfc5626
- RFC 5923: https://www.rfc-editor.org/rfc/rfc5923
- OPNsense aliases: https://docs.opnsense.org/manual/aliases.html
- OPNsense Dnsmasq: https://docs.opnsense.org/manual/dnsmasq.html
- Rev3 evidence: December 9–11 owner-supplied SIP and PF diagnostics, installed OPNsense source, registration output and final acceptance confirmation. Historical trace findings are summarized, not a fresh audit of every original capture.
