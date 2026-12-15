# Home network upgrade - continuation handoff

Source: `6f646753-54a0-4f6a-8ae3-530611e710fc`.
Read [README.md](README.md) for evidence coverage, private context and safety.
Last substantive source response captured: 2026-12-15 13:02:41 UTC.

## Goal and boundaries

Upgrade the home network without sacrificing latency or hardware acceleration;
move production storage directly to the primary NAS; retain Nextcloud HTTPS;
add opt-in overseas routing, DNS filtering, remote access and local media.
Keep ordinary devices on the main router rather than globally forcing the side
gateway. Do not reflash firmware, reconnect the old storage host, format disks,
change PPPoE, modify Azure resources or replay the cutover merely to resume.

Account names, actual device identities/MACs, public endpoints, ISP credentials,
SSH keys and WireGuard keys are mapped in the private bundle, not this file.

## Work completed, in order

1. Prepared/flashed RT-BE86U with Asuswrt-Merlin `3.0.0.6.102.9_0`, preserved
   offline cutover instructions and private configuration records.
2. Converted the TP-Link TL-XDR1860 to a four-port gigabit L2 switch, disabled
   its DHCP/Wi-Fi and removed the former second routed subnet.
3. Bridged the Huawei OptiXstar V271-20 Internet connection with VLAN 10
   retained; preserved IPTV and management access; moved PPPoE to RT-BE86U.
4. Switched the NAS from Wi-Fi to static wired `enp2s0`, prepared guarded local
   mounts, safely stopped both storage hosts, then physically moved the existing
   ext4 production disk to the primary NAS. Direct USB 3.0 operation was confirmed
   on December 13; old SMB storage host retired. No reformat/reinitialization.
5. Fixed monitorless cold boot: text-mode GRUB, `multi-user.target`, sleep targets
   masked and wired Wake-on-LAN. Reported reboot recovery was about 20 seconds.
6. Added macvlan `side-gateway`, native router WireGuard, AdGuard Home, a separate
   4 TB ext4 media/backup disk, SMB3 shares, Jellyfin and Intel UHD 620/QSV support.
7. Created/refined the deployment record, everyday guide, audit and topology.
   Audit/topology and later guide changes were committed in the source workflow;
   this handoff task does not repeat those Git actions.
8. Upgraded the side gateway to Hysteria2, VLESS+Reality and legacy Trojan;
   installed local MetaCubeXD; tuned MTU/QUIC; first enabled MAC-based opt-in,
   then changed membership management to the router's native reservation UI.

## Current reported architecture

| Component | State / location |
| --- | --- |
| Main router | RT-BE86U, `192.168.1.1`; ONT is bridge-only |
| Side gateway | `192.168.1.2`, sing-box 1.14.2, Docker `lan-macvlan` on `enp2s0` |
| Side-gateway UI / explicit proxy | `http://192.168.1.2:9090/ui/`; mixed proxy `:7890` |
| DNS filtering | AdGuard Home `192.168.1.3`; normal DHCP uses `.3` primary, `.1` fallback |
| Primary NAS | `192.168.1.182`, wired/static; Ubuntu 24.04; Nextcloud 35.0.2 |
| Living-room L2 switch | `192.168.1.207`; old DHCP/Wi-Fi disabled |
| Production disk | Existing approximately 1.8 TB ext4/RAID-1 enclosure, direct USB 3.0 |
| Extra disk | 4 TB ext4 at `/mnt/hdd-4t`, `nofail`; media/shared folders and DB/config backups |
| Remote access | Router WireGuard `UDP 51820`, tunnel `10.6.0.0/24`; Nextcloud `TCP 8443` to NAS `:443` |
| Media | Jellyfin `:8096`; SMB3 media/shared, LAN/VPN only |

The dynamic public IP, public hostname and storage UUIDs are available in the
existing instance record/private evidence. Never identify a disk by the old
`/dev/sdX` name alone. No Nextcloud HTTP exposure should be restored.

## Latest change: native DHCP reservation UI, December 15

The user selected the router's built-in UI rather than a new custom add-on page.
The source agent reports:

- Dynamic DHCP pool changed to `192.168.1.100-192.168.1.254`.
- Static reservations in `.50-.99`, plus `.5` for the game console, receive the
  `sidegw` tag through `/jffs/scripts/dnsmasq.postconf`.
- Two phones and a personal laptop were reserved at `.50/.51/.52` respectively.
  Their exact labels and MACs remain in private evidence.
- `/jffs/configs/dnsmasq.conf.add` gives tagged clients gateway AND DNS `.2`,
  using the higher-specificity dual tag `tag:lan,tag:sidegw`.
- Scripts were converted from Windows CRLF to Unix LF; `dnsmasq --test` passed.
- `.50/.51/.52` were reported unused before reservation. Residual lease/ARP
  observations existed at `.55/.59/.72/.76/.95`; these were NOT a free address
  block and should be checked again before future reservations.
- Only manual reservations are tagged, not every device temporarily holding an
  address in that range. Existing untagged leases should not become proxied.
- Clients need Wi-Fi reconnect/DHCP renewal to receive the new reservations.

Operational UI: LAN -> DHCP Server -> manual-assignment list. Add an unused
`.50-.99` reservation (or `.5` for the game console), apply, then renew the
client. Removing the reservation and renewing returns to ordinary routing.
Do not act on these instructions until a change is actually requested.

The repository deployment and user guides still describe the earlier handwritten
MAC list and `.10-.254` pool. Updating those sections to the December 15 behavior
is a valid next documentation task, not something already completed here.

## Routing and reliability details worth preserving

`/srv/side-gateway/{compose.yaml,config/config.json,ui/config.js}` hold the
deployment. Configurations contain credentials: never dump them.

The `proxy` selector serves general overseas traffic; `ps5-game` serves the
reserved console source IP `.5`; `GLOBAL` is not a replacement for the intended
rule-based split-routing design. The last reported live choice for both selectors
was `azure-hy2-game`. VLESS+Reality and Trojan remain fallbacks.

Domestic destinations and large game/download CDNs bypass the overseas host,
including DNS choice, to avoid unnecessary latency and paid egress. The source
used a 100 GB/month Azure free-egress assumption; verify current billing/region
terms before relying on that historical number.

Overseas browser QUIC and UDP/443 rejection rules must come AFTER domestic-direct
and console rules. `tun0` MTU is 1400. This followed observed QUIC fallback stalls
and evening throughput of about 5.51 MB/s on Hysteria2 versus 0.67/0.82 MB/s on
the tested TCP alternatives; these measurements are historical, not guarantees.

Normal IPv6 remains enabled, but the postconf hook strips DHCPv6 DNS option 23,
and side-gateway DNS uses `ipv4_only` for opted-in clients. Preserve both the
tagging hook and this prior DNS behavior when editing the same script.

Replacing a single-file bind-mounted config can leave the old inode mounted.
Validate with `sing-box check` and deliberately recreate the affected container
when an authorized config replacement requires it; do not restart unrelated
services. Selector choices can persist in `cache.db`.

Corporate-VPN computers should normally use a per-app `:7890` proxy rather than
transparent gateway changes. A corporate DNS agent can rewrite DNS observations;
confirm actual routing through service evidence, not `nslookup` alone.

## Storage, backup and boot invariants

Production mount flow: disk UUID -> `/mnt/nextcloud-usb-root` -> bind its `data`
directory to `/mnt/nextcloud-usb-data` -> container `/var/www/html/data`.
The guard checks for the exact marker LINE `# Nextcloud data directory` in
`.ncdata`, not equality of the whole marker file. Database, logs and frequent
writes stay on the internal disk.

Use `/usr/local/bin/nextcloud-usb-eject` for production storage and
`/usr/local/sbin/hdd-4t-safe-eject.sh` for the extra disk. Never unplug first.
The weekly `nextcloud-backup.timer` runs Sunday 03:30, retains 60 days and covers
DB/service configuration only. It excludes user data; RAID 1 is not a backup.
The extra disk's absence should not prevent the core NAS from booting.

Do not restore graphical GRUB or unmask sleep targets on this headless machine.
Keep router `fc status` hardware acceleration enabled. Do not enable AdGuard
cloud safety/parental lookups that caused upstream delays. Game consoles remain
excluded from game-blocking rules. Host `trojan-vpn.service` stays manual and
boot-disabled; it is separate from the always-on side-gateway container.

## Where to resume

Read private `home-network-upgrade\conversation.md`, especially its final
December 15 exchange, before older checkpoints. Private supplementary router
records, PPPoE files, SSH identities and four WireGuard client profiles are mapped
in `PRIVATE-RESUME.md`. Router firmware/archives are local-only; see TRANSFER.md.

Start with read-only confirmation of the DHCP pool, generated reservation tags,
LF syntax, DNS override precedence, client renewals and ordinary-device routing.
Then update the older repository DHCP sections if asked. Existing audit items
such as independent user-data backup, restore drills, UPS/monitoring, reachability,
Jellyfin metadata fetching and go-vod hardware acceleration are recommendations,
not evidence that remediation was authorized or completed.
