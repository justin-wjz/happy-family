# NAS directory - continuation handoff

**Archive only:** Nextcloud was already upgraded. This session and its offline
upgrade binaries are excluded from the recommended new-PC resume bundle.
Retain this Markdown only as an optional historical reference, not a task to rerun.

Source: `0b8e8c20-46c1-4e9c-916c-4594fcb0712d`.
Read [README.md](README.md) first. This session imported the NAS-upgrade context,
assessed the installation, remediated PHP, wrote a generic guide, then repaired
Memories transcoding. Final substantive completion: 2026-12-06 15:02:16 UTC.

## Completed work and evidence

| Phase | Result |
| --- | --- |
| Context import | Imported the NAS-upgrade session and 17 `nas_context` SQL records. |
| October 7 assessment | Read-only NAS, Nextcloud, container, public HTTPS and router review. Private full report and sanitized public summary preserved. No exploit payloads. |
| October 26 remediation | Authorized offline Nextcloud 35.0.1 -> 35.0.2 maintenance upgrade; PHP 8.5.11 -> 8.5.12; Apache -> 2.4.69. Private DB/app/config backups, controlled interruption and post-upgrade checks. |
| Public guide | Standalone English `nas\NEXTCLOUD-UBUNTU-SETUP.md` for a fresh Ubuntu server; generic examples rather than personal deployment details. |
| December 6 transcoding | Replaced go-vod 0.4.2 with matching 0.7.3 for Memories 11.1.4, then corrected the affected video's stale size metadata. Original video unchanged. |

Historical local commits recorded by the source: `8374ab8` summary,
`fc08948` move under `nas`, `7d38b27` deployed security-fix record. The source
reported these as not pushed. Do not assume they remain on the current branch.
The old worktree and its named branch were absent when this handoff was created.
The current checkout's two existing untracked guide/security files were preserved.

## Security assessment: interpretation matters

The original review found missing 2FA, weak public-share controls, SSH/firewall
hardening opportunities, ambiguous external IPv6 reachability, patch backlog,
weak legacy guest Wi-Fi settings, LAN HTTP router administration and lack of an
independent recovery regimen. It also verified trusted HTTPS, TLS 1.2/1.3 only,
sampled intended IPv4 exposure, authenticated DAV, clean core integrity,
private container networking and encrypted/restricted SMB at that time.

Those observations are historical. The later network session replaced the old
router topology, enabled IPv6 firewalling, moved USB storage local and added
limited scheduled backups. Do not carry the old findings forward as live facts
without rechecking. A vulnerable package version or missing hardening control
does not prove an exploitable public attack path.

The source confirmed PHP advisories CVE-2026-109618 and CVE-2026-109619 applied to
the then-running 8.5.11 runtime and used 8.5.12 as the fixed 8.5 release. It did not
verify the user's other proposed identifier CVE-2026-115560. Do not claim that
identifier was fixed, nonexistent or exploitable without current vendor evidence.

Avoid old false positives: check distribution backports rather than version
strings alone, actual Apache modules, application advisory version ranges and
reachable prerequisites. Nextcloud's PHP WebDAV is not Apache `mod_dav`, and
HTTP/2 terminated at Caddy rather than Apache in the inspected configuration.

## Offline remediation and rollback context

Direct upstream downloads were unreliable. The approved workflow downloaded a
complete bundle on this PC while its VPN was enabled, then transferred over LAN
after disabling the PC VPN. The NAS's temporary host VPN was restored off.

The 617.40 MiB top-level archive includes an offline Nextcloud base image,
FFmpeg/dependency packages and build/deployment material. Its unpacked staging
directory duplicates much of that content; the total source set is about 1.44 GB,
not 1.44 GB of unique application data. See [TRANSFER.md](TRANSFER.md).

Builds used `--network=none --pull=false`. Preserved fixes include handling a
containerd manifest digest as image identity, permitting local `.deb` acquisition
inside a network-isolated build rather than misusing APT `--no-download`, and
setting go-vod configuration ownership/mode to UID:GID 33:33 and 0400.

The authorized upgrade backed up database, application and configuration, not
USB user files; retained guard behavior and app set; checked cron, core integrity,
HEIC, synthetic H.264 encode, live PHP, external HTTPS and anonymous DAV 401.
`session.upload_progress.enabled=0` and `fatal_error_backtraces=0` were part of the
recorded final state. Existing unrelated schema warnings were not repaired.

Private evidence records a blocked cleanup of temporary artifacts on the relay
host after SSH timed out. Its temporary download server had stopped. Whether
those files were later removed is not verified. Removal of the temporary
server-side sudo file is also unverified. These are follow-up checks, not permission
to remove unknown files or recreate an insecure credential file.

## Transcoder repair: latest completed task

The error was a real API mismatch: Memories 11.1.4 expected go-vod 0.7.3, while
0.4.2 rejected the newer JSON with:

```text
cannot unmarshal object into Go struct field VodRequest.query of type string
Transcoder returned 400
```

This happened before decoding and was not evidence that the video or HTTPS was
broken. The matching binary was already in the installed, integrity-checked
Memories package. A replacement was built offline and tested alongside the old
service. Temporary-address callback restrictions required checking at the
registered production address; that restriction was not simply disabled.

After replacement, a second independent issue appeared: Nextcloud's recorded
file size was smaller than the original, truncating final audio bytes. Only that
file's metadata was refreshed; the video itself was unchanged. Final completion
explicitly reports both fixes done and other Nextcloud services kept running.
Do not stop at an earlier "building/testing" progress message or repeat the repair.

## Public-guide scope

The fresh-install guide uses directly attached storage, guarded mount/startup,
app + cron + MariaDB + Redis + Caddy, private backend networking, explicit proxy
trust, HTTPS, backups, restore drills, upgrades and optional photo/video features.
It is not the personal system's migration script.

The source statically checked shell/YAML and configuration invariants. It did NOT
prove a full fresh installation end-to-end. Do not turn that documentation check
into a claim of a successful clean deployment. Publishing that generic guide does
not anonymize the rest of the repository or its history.

## Private evidence and resumption

Use private `nas-directory\conversation.md`, `operations.jsonl`, the two original
checkpoints, and `files` including the full assessment and remediation directory.
`sql\nas_context.json` has 17 records; `sql\security_evidence.json` has 17 records,
including later remediation entries that older checkpoints do not contain.
Task/dependency JSON is also preserved.

Current-state authority is the later Home-network handoff: direct USB, new router,
wired interface, opt-in proxy, DNS and backup layout. Do not restore historical
SMB or rerun offline upgrade scripts. Begin any new task with version/status,
mount, timer and affected-service checks only; obtain the actual new change
request before restarting or upgrading anything.
