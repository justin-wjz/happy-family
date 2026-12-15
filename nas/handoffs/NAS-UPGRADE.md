# NAS upgrade - continuation handoff

Source: `d6598adb-a1ed-4db0-9b92-16ee72ae614c`, a standalone chat. Its indexed title
was also recorded as "Linux trojan VPN setup"; this is the same source session.
Read [README.md](README.md) first. Last substantive completion captured:
2026-12-07 13:16:39 UTC.

## Original goal and architecture decisions

Set up a manually toggled Linux Trojan/TUN client, then migrate the old ARM64
Nextcloud 18.0.4 installation to a new x86 Ubuntu host while preserving users,
shares, comments, contacts, activity, versions, Trashbin and client identity.
The user chose Docker Compose, not Kubernetes/K3s. Databases and frequent writes
belong on the new host's internal disk. The user declined copying/backing up all
USB user data and chose reuse of the existing disk.

Initially the disk stayed on the old host and was accessed by an encrypted,
source-restricted SMB share because the old kernel lacked NFS server support.
Old application containers were stopped, restart-disabled and guarded before
the new instance became the exclusive writer. That storage topology was later
superseded by the completed Home-network direct-USB cutover.

## Work completed across the session

| Phase | Recorded outcome |
| --- | --- |
| Host proxy | Official checksum-verified sing-box 1.14.2, TLS validation, tunneled DNS, LAN bypass, `trojan-vpn on/off/status/logs`; manual and boot-disabled in the final baseline |
| Migration | Original database/config/app state restored; sequential compatible major/PHP/DB upgrade stages, backups before steps, original identity/history preserved; eventual Nextcloud 35 deployment |
| History protection | Verified all 38,447 original activity events at the inspected checkpoint, extended activity retention and retained versions/Trashbin |
| Guarded services | Mount-marker checks, dedicated data/application/TLS services, Caddy, DB, Redis, cron and go-vod; DB remains internal |
| Public HTTPS | Caddy + Let's Encrypt DNS-01 through dynv6; canonical HTTPS on public `:8443`; HTTP disabled by user request |
| DDNS/cert automation | Validated independent public-IP sources, direct interface routing and VPN-policy checks; periodic DDNS and daily renewal checks |
| Passwords app | Installed/enabled verified app package; later actual vault population belongs to the separate Password-import handoff |
| Photo apps | Memories upgraded to 11.1.4; Recognize 13.2.0 installed with verified runtime/models; People grouping confirmed |
| Preview generation | Existing Preview Generator 5.15.0 enabled without moving preview storage; queue observed draining |
| Duplicate Finder | Version 1.11.1 verified, installed/enabled, scheduled and scanned; later authorized single-user cleanup completed |

The NAS-directory session separately upgraded Nextcloud to 35.0.2/PHP 8.5.12 and
later go-vod to 0.7.3. Never rerun the original major-upgrade runner against the
current system. Earlier statements that VPN must remain on for downloads,
HTTP must remain available, or direct USB is "plan only" are no longer current.

## HTTPS, data and service invariants

Only the designated current Nextcloud instance writes production data. Never
restart old application containers, initialize a new empty data directory,
run `docker compose down -v`, delete volumes or bulk-adjust user-data ownership.
No HTTP reopening for certificate challenges: DNS-01 avoids that requirement.
Certificates remain Let's Encrypt and DNS remains dynv6 unless changed explicitly.

Key current paths retained from the deployment:

| Path | Meaning |
| --- | --- |
| `/srv/nextcloud/html` | Application/config storage on internal disk |
| `/srv/nextcloud/db-10.11` | Database on internal disk |
| `/srv/nextcloud/logs` | Host log mount |
| `/srv/nextcloud/memories-cache` | Transcoding cache |
| `/var/log/nextcloud/nextcloud.log` | Application log inside app container, not data-directory `nextcloud.log` |
| `/mnt/nextcloud-usb-data` | Stable host data bind-mount target |
| `/var/www/html/data` | Container data mount |
| `/srv/nextcloud-https` | TLS/DDNS policy, scripts and certificate configuration; private |
| `/etc/trojan-vpn` | Host proxy configuration; private |

The `.ncdata` guard tests for its required header LINE rather than exact
whole-file equality. Never dump complete `.env`, config.php, ACME credentials or
proxy configuration while diagnosing. Dynamic IPs and certificate validity are
historical observations, not constants.

## Recognition and preview behavior

Recognize, not Memories alone, supplies face detection/grouping. The separate
Face Recognition app was not chosen because its advertised supported release
range did not include this Nextcloud version. Memories' People integration
requires Recognize enabled and `faces.enabled` equal to string `"true"`.

Normal background discovery/classification and clustering were retained. The
default per-account eligible-face threshold was not lowered to fabricate early
groups. After enough detections, normal clustering persisted five initial groups;
later observations reached approximately 16,799 queued images, 10,458 detections
and 93 groups. These counts are historical and expected to change.

The user wanted incremental processing merged into existing People groups, not a
new full recrawl. Do not restart recognition from scratch or clear clusters.
In Nextcloud 35 the recorded UTC maintenance start 18 covers Beijing 02:00-06:59
for time-insensitive jobs. Observe normal cron and queue progress before forcing
work. "Mark person in preview" is an individual person's menu option, not an
admin setting or the People overview.

Previews stayed on production USB under `appdata_<instanceid>/preview`, as
requested; Preview Generator was already installed but `job_disabled=true`.
It was changed to false and queue progress observed without moving storage or
restarting containers. Later direct attachment changed the physical transport,
not permission to move/delete the preview tree.

The session also discussed AI burst-photo culling versus exact duplicate finding.
Picturesque/digiKam were recommendations, not installed Nextcloud plugins.
External tools must not delete directly inside the live data directory.

## Duplicate cleanup: completed, not pending

Old checkpoint 007 ends with an unresolved permission diagnosis. Later tool and
completion records show the fix and authorized cleanup finished December 7.

Two independent blockers existed:

1. Stale filecache permission mask 17 omitted delete/write rights. A targeted
   photo-tree `occ files:scan` updated 8,788 records with zero removals/errors.
2. Actual old-host filesystem ownership still blocked SMB rename/unlink into
   Trashbin. The affected 8,775 items were owned by the wrong OS principal.
   The source applied a scoped ownership/write-permission correction to
   `www-data:www-data` and verified a one-file Trashbin smoke test.

Duplicate Finder's built-in `occ duplicates:*` commands inspected/indexed data;
they did not supply the desired CLI deletion command. The source used the app's
`FileService::deleteFile()`/Nextcloud node APIs, preserving Last-Copy,
Origin-Folder and Live-Photo protections. Raw filesystem deletion was forbidden.

Only the specifically authorized primary account was cleaned. The keep rule
preferred organized `/Photos/...` over the shorter automatic-upload tree, then
path length, depth, oldest mtime and alphabetical order. A naive shortest-path
rule would have removed organized albums; do not omit that safeguard.

Final source completion reported 1,164 processed groups, 1,373 files moved to
Trashbin, about 7.57 GB, and zero errors/skips. A later per-user `occ` result
reported zero remaining same-user groups/files/reclaimable bytes. Other users
and cross-user-only duplicates were left untouched. Trashbin then contained
3,938 items / approximately 21 GB total.

Do not interpret 7.57 GB moved into Trashbin as 7.57 GB physically freed.
Do not empty Trashbin or clean other users without a new request. An intermediate
plan/progress denominator of 1,211/1,212 differs from the final reported 1,373;
retain the original evidence rather than rewriting the historical counts.
A broad raw-table query also returned 3,511 "remaining" groups despite the
per-user `occ` result being zero. The session did not reconcile that query's
semantics; do not present it as a new verified backlog or as proof of corruption.

The source gave Web UI rescan directions after completion. Treat those menu
labels as historical guidance and verify the installed UI before clicking;
normal incremental/background scans remain the first option.

## Last question: SSH while the Windows PC uses corporate VPN

The inspected PC was then on a different local `/24` from the NAS. A corporate
full-tunnel route captured traffic for the NAS subnet, even though its directly
attached local subnet remained reachable. Advice was to use the NAS's home LAN
directly or an approved home-VPN route; any corporate routing exception depends
on policy. No corporate VPN/firewall bypass was implemented.

That old second-router topology has since been replaced. Check the actual current
interfaces and route table; do not blindly add the historical host route.
The Linux host's own Trojan client already had LAN bypass, a different issue
from the Windows corporate VPN. Router WireGuard was added later by the network
session for remote home-LAN access.

## Private evidence and next step

Read private `nas-upgrade\conversation.md` INCLUDING completion records, then
`operations.jsonl`, seven checkpoints, `files\HOME-SERVER-DEPLOYMENT.md` and the
57 `sql\nextcloud_migration_notes.json` records as needed. The supplementary chat
workspace preserves historical migration/HTTPS/duplicate-app scripts and signed
packages. All are evidence, not startup scripts.

There is no unfinished duplicate-deletion batch to resume based on the captured
completion. Start a newly requested task with read-only current mount, application
version, cron/queue and selected-user status checks. Use the newer network
handoff for storage, networking, DNS, remote access, media and backup reality.
