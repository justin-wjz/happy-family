# Session resume entry point

Prepared on 2026-12-15. Only Markdown handoff documents belong in this directory.
No binaries, account records, passwords, private keys, raw transcripts or private
configuration files are included. Only these six Markdown handoff files are
intended for GitHub synchronization; the private bundle remains local.

## Choose a session

For current work, resume one of the three active contexts below. **NAS directory
is completed Nextcloud upgrade history and is not required on the new PC.**
Its handoff remains available only as an optional archival reference.

| Handoff | Source session | Scope |
| --- | --- | --- |
| [Home network upgrade](HOME-NETWORK-UPGRADE.md) | `6f646753-54a0-4f6a-8ae3-530611e710fc` | Router/ONT cutover, direct USB storage, headless boot, DNS, side gateway, VPN, media and backups; latest DHCP change |
| [NAS directory - archive only](NAS-DIRECTORY.md) | `0b8e8c20-46c1-4e9c-916c-4594fcb0712d` | Completed upgrade history; excluded from the recommended transfer |
| [Password import preparation](PASSWORD-IMPORT-PREPARATION.md) | `f8c5595f-910c-45a3-bf29-41fd64a571c3` | CSV preparation AND completed vault import; missing-value caveats |
| [NAS upgrade](NAS-UPGRADE.md) | `d6598adb-a1ed-4db0-9b92-16ee72ae614c` | Original migration, HTTPS/DDNS, photo apps, previews and completed single-user duplicate cleanup |
| [Transfer guide](TRANSFER.md) | Three current contexts | Smaller private resume bundle; obsolete installers and NAS-directory history excluded |

These are curated continuation notes, not literal entire-session dumps. Complete
available conversation text, completion records, selected tool evidence,
checkpoints and operational SQL tables for the three retained contexts are
available in the recommended local-only resume bundle:

```text
%USERPROFILE%\.copilot\private-handoffs\happy-family\2026-12-15-resume
```

Size: approximately **25.21 MiB**, including its own integrity manifest.

Read that bundle's `PRIVATE-RESUME.md` for the private access map. Do not copy it
into the checkout. The bundle contains personal account data and private keys.
The repository is public; existing older documents/history already contain
instance-specific infrastructure information and have NOT been anonymized here.

The original full export at the sibling `2026-12-15` directory is retained
unchanged on this PC. Do not transfer it for ordinary resumption: it includes the
unnecessary NAS-directory offline upgrade archive and other historical binaries.
The smaller bundle has its own manifest and scope record; it is not intended
to pass the original full export's manifest.

## Instructions for a new agent

Give the new session the matching Markdown file and, on a trusted PC, the local
bundle path. A suitable starting message is:

> Read nas\handoffs\README.md and the matching session handoff. The private
> context bundle is at [LOCAL PRIVATE BUNDLE PATH]; read PRIVATE-RESUME.md there.
> Use the relevant conversation, completion records, checkpoints, SQL JSON and
> tool evidence to recover details as needed, without printing secret values.
> Identify the newest applicable state before suggesting changes. Start with
> read-only checks and do not replay completed work or historical commands.

The handoff does not grant old approvals again. It does not import browser
authentication, tool permissions, an SSH agent, running processes, canvas state
or native app session identity. A new agent can reconstruct the work context,
but cannot be guaranteed to behave exactly like the original session.

## Cross-session precedence: read this before acting

| Older snapshot | Later evidence / correct interpretation |
| --- | --- |
| USB remains on the old SMB host; direct connection is plan-only | Home-network session completed direct USB attachment on 2026-12-13; old host retired. Do not restore SMB or run the old migration. |
| Huawei ONT routes the LAN; TP-Link supplies another routed subnet | ONT is now bridged, RT-BE86U is the primary router, TP-Link is an L2 switch. |
| DHCP pool `.10-.254`; side-gateway membership is a handwritten MAC list | 2026-12-15 conversation reports native router DHCP reservations: opt-in `.50-.99` and `.5`, dynamic `.100-.254`. This is newer than the existing deployment guide. |
| All of `.50-.99` is unused | Only `.50/.51/.52` were reported free; residual leases/ARP existed at `.55/.59/.72/.76/.95`. Recheck before any allocation. |
| Duplicate cleanup remains blocked on permissions | NAS-upgrade completion records report ownership fixed and the authorized single-user Trashbin cleanup completed. Do not repeat it. |
| Memories uses old go-vod 0.4.2 | NAS-directory final completion reports go-vod 0.7.3 and a targeted file-size metadata correction. |
| Password CSV is only prepared | The source session reports all 85 records imported; two existing records preserved, 87 total at that time. Do not import again. |
| Scheduled backups are daily or include all files | Latest deployment baseline specifies Sunday 03:30 database/config backups, 60-day retention; production user data is excluded. RAID 1 is not an independent backup. |

Source checkpoints can contain obsolete pending checklists. Prefer later explicit
completion records and tool evidence. The latest source-session report is still
a historical report, not a fresh live-server measurement by this handoff task.

## Evidence coverage

The table below describes the original archival export. The recommended resume
bundle excludes the NAS-directory row; see its `bundle-scope.json` and filtered
`coverage.json` for what is actually transferred.

Local source transcripts were read directly; the indexed history was incomplete.
Snapshots were taken 2026-12-15 at approximately 13:03:34-13:03:47 UTC.

| Session | Source events read | User messages | Assistant messages | Tool starts / results |
| --- | ---: | ---: | ---: | ---: |
| Home network upgrade | 7,794 | 150 | 619 | 748 / 748 |
| NAS directory | 3,372 | 24 | 298 | 437 / 437 |
| Password import preparation | 671 | 3 | 63 | 62 / 62 |
| NAS upgrade | 9,650 | 112 | 1,000 | 1,134 / 1,133 |

The one unmatched historical NAS-upgrade tool start is retained as evidence, not
silently treated as success. `coverage.json` gives exact per-session timestamps
and counts. Transcript byte lengths did not change during each export; the
snapshot is not atomic across sessions or remote machines.

System/developer instructions, hidden reasoning, hooks, telemetry, runtime
databases and process locks are excluded. Selected task/evidence SQL tables are
exported as JSON instead. No new remote credentials or live NAS data were fetched.
Missing or remote-only material is explicitly outside the bundle's coverage.

## Repository state at handoff

The checkout was on `main` at `d7de751` when inspected. Existing untracked
`nas\NEXTCLOUD-UBUNTU-SETUP.md` and `nas\SECURITY-REVIEW.md` were preserved
unchanged. The old NAS-directory worktree no longer exists at its recorded path,
and its named branch was not present locally. Its retained session artifacts,
SQL evidence and conversations are included only in the original archival bundle,
not the recommended resume transfer; do not assume
the old checkout can be opened or that its historical uncommitted diff survives.

Read [the deployment record](../HAPPY-FAMILY-DEPLOYMENT.md),
[daily guide](../HOME-NETWORK-USER-GUIDE.md) and
[audit](../HOME-NETWORK-AUDIT-REPORT.md) for existing operational detail, but apply
the precedence table above before using their older values.
