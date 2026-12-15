# Local-only context and binary transfer

Only handoff Markdown is added to the repository. No installer, archive,
credential export or raw session history is copied into Git, committed or pushed.
This guide does not perform any network transfer.

## Recommended transfer: current context only

Nextcloud has already been upgraded. **Do not transfer `nas-directory` or its
approximately 1.4 GB of upgrade artifacts.** The recommended bundle is:

```text
%USERPROFILE%\.copilot\private-handoffs\happy-family\2026-12-15-resume
```

Transfer that entire **25.21 MiB** directory, not the original `2026-12-15` archive.
It contains the Home-network, NAS-upgrade and Password-import contexts plus their
private access files. It excludes NAS-directory history, old offline upgrade
packages, router firmware/ZIPs, other archived installers and the redundant
repository snapshot. No original files were deleted.

The smaller bundle has its own `PRIVATE-RESUME.md`, `bundle-scope.json`,
`coverage.json` and `manifest.json`. Verify THAT manifest using the instructions
below. Get public documentation by cloning this repository separately.

## Optional archival inventory: not needed for resumption

The NAS-directory artifact snapshot contains **206 files, 1,441,939,511 bytes**
(1.442 decimal GB / approximately 1.343 GiB). It is installation/staging evidence,
not a NAS user-data backup.

| Category | Files | MiB |
| --- | ---: | ---: |
| Main deployable offline archive | 1 | 617.40 |
| Unpacked base-image archive, duplicated in the deployable bundle | 1 | 492.69 |
| Rebuildable APT work/cache | 14 | 139.10 |
| Offline Debian packages | 147 | 111.61 |
| Image-transfer executable | 1 | 12.54 |
| Reports, scripts and other metadata | 42 | 1.80 |

Largest files, relative to `nas-directory\files\php-remediation-20261026`:

| File | MiB |
| --- | ---: |
| `nextcloud-php-security-offline-20261026.tar` | 617.40 |
| `offline-bundle\nextcloud-35.0.2-php8.5.12.tar` | 492.69 |
| `linux-package-work-uhjd4vma\state\lists\deb.debian.org_debian_dists_trixie_main_binary-amd64_Packages` | 54.00 |
| `linux-package-work-uhjd4vma\cache\pkgcache.bin` | 41.39 |
| `linux-package-work-uhjd4vma\cache\srcpkgcache.bin` | 41.39 |
| `offline-bundle\debs\libllvm19_1%3a19.1.7-3+b1_amd64.deb` | 24.77 |
| `offline-bundle\regctl.exe` | 12.54 |
| `offline-bundle\debs\libflite1_2.2-7_amd64.deb` | 12.22 |
| `offline-bundle\debs\mesa-libgallium_25.0.7-2+deb13u1_amd64.deb` | 9.18 |
| `offline-bundle\debs\libz3-4_4.13.3-1_amd64.deb` | 8.16 |

The original full archive's `source-artifacts.json` lists every one of the 206
original artifact paths with exact bytes and SHA-256. These files remain only in
the original `2026-12-15` export; they are not in the recommended resume bundle.

Other useful local binaries are also preserved: router firmware and its ZIP
(approximately 72.12 and 66.88 MiB), Caddy's Linux archive (approximately 17.27 MiB),
Duplicate Finder's signed package and ACME sources. They are historical versions,
not recommendations to flash/install them now.

No historical installer is required to continue managing the already-upgraded
system. Keep the original archive on this PC only if future recovery/rebuild
research needs it. Do not rerun its scripts or transfer it by default.

## Where the private bundle lives

On the source PC:

```text
%USERPROFILE%\.copilot\private-handoffs\happy-family\2026-12-15-resume
```

It includes plaintext password-import files, SSH/WireGuard private keys, PPPoE
information, account notes and secret-bearing tool evidence. The source root
has restricted Windows ACLs; **ACLs are not encryption**.

Use a trusted BitLocker-encrypted removable drive, or an approved end-to-end
encrypted file-transfer path. Never use public links, an unencrypted USB stick,
Git/LFS, an issue attachment or a cloud-synced checkout for this bundle.
Do not disable a corporate VPN/firewall to force a transfer.

## 1. Copy from this PC to an encrypted drive

The examples use drive `E:` as a placeholder. Confirm it is the intended,
unlocked, encrypted drive first. Run locally in PowerShell; do not paste secret
contents into commands or logs.

```powershell
$source = Join-Path $env:USERPROFILE '.copilot\private-handoffs\happy-family\2026-12-15-resume'
$transport = 'E:\PrivateHandoffs\happy-family-2026-12-15-resume'
if (-not (Test-Path -LiteralPath 'E:\')) { throw 'Transport drive is unavailable.' }
if (Test-Path -LiteralPath $transport) { throw 'Use a new empty destination.' }
New-Item -ItemType Directory -Path $transport | Out-Null
robocopy $source $transport /E /COPY:DAT /DCOPY:DAT /R:1 /W:1 /XJ
if ($LASTEXITCODE -ge 8) { throw 'Bundle copy failed.' }
```

Do not add `/MIR`, `/PURGE` or `/MOVE`. Do not copy the bundle inside this
repository. Safely eject and physically protect the encrypted drive.

## 2. Prepare the destination PC and copy

Use a new directory outside any repository or sync folder. Restrict its ACL
BEFORE copying. The private key files must inherit the destination user's
permissions, not the original PC user's SID.

```powershell
$transport = 'E:\PrivateHandoffs\happy-family-2026-12-15-resume'
$destination = Join-Path $env:USERPROFILE '.copilot\private-handoffs\happy-family\2026-12-15-resume'
if (Test-Path -LiteralPath $destination) { throw 'Use a new empty destination.' }
New-Item -ItemType Directory -Path $destination -Force | Out-Null
$sid = [System.Security.Principal.WindowsIdentity]::GetCurrent().User.Value
icacls.exe $destination /inheritance:r /grant:r "*${sid}:(OI)(CI)F" '*S-1-5-18:(OI)(CI)F'
if ($LASTEXITCODE -ne 0) { throw 'Cannot restrict destination permissions.' }
robocopy $transport $destination /E /COPY:DAT /DCOPY:DAT /R:1 /W:1 /XJ
if ($LASTEXITCODE -ge 8) { throw 'Bundle copy failed.' }
```

`/COPY:DAT` deliberately does not import the source ACL. Do not overwrite
`%USERPROFILE%\.ssh`, existing keys or an existing session-state directory.

## 3. Verify every file before using it

Run this on the source transport copy and again on the destination PC, setting
`$bundle` to the appropriate local directory. It validates containment, presence,
exact length, SHA-256 and absence of unexpected files. It reports no secret values.
The manifest excludes itself; compare its hash separately through a trusted
channel as shown below. This protects transfer integrity, not trust in an
unknown sender's manifest.

```powershell
$bundle = Join-Path $env:USERPROFILE '.copilot\private-handoffs\happy-family\2026-12-15-resume'
$root = (Get-Item -LiteralPath $bundle -ErrorAction Stop).FullName.TrimEnd('\')
$entries = @(Get-Content -LiteralPath (Join-Path $root 'manifest.json') -Raw | ConvertFrom-Json)
$expected = @{}
$failures = 0
foreach ($entry in $entries) {
    $path = [IO.Path]::GetFullPath((Join-Path $root $entry.path))
    if (-not $path.StartsWith($root + '\', [StringComparison]::OrdinalIgnoreCase)) {
        throw 'Manifest path escapes bundle.'
    }
    if ($expected.ContainsKey($path)) { throw 'Duplicate manifest path.' }
    $expected[$path] = $true
    if (-not (Test-Path -LiteralPath $path -PathType Leaf)) { $failures++; continue }
    $item = Get-Item -LiteralPath $path -ErrorAction Stop
    if (($item.Attributes -band [IO.FileAttributes]::ReparsePoint) -ne 0) {
        throw 'Unexpected reparse point.'
    }
    if ($item.Length -ne [long]$entry.bytes) { $failures++; continue }
    $hash = (Get-FileHash -LiteralPath $path -Algorithm SHA256 -ErrorAction Stop).Hash
    if ($hash -ne $entry.sha256) { $failures++ }
}
foreach ($item in Get-ChildItem -LiteralPath $root -File -Recurse -Force -ErrorAction Stop) {
    if ($item.FullName -eq (Join-Path $root 'manifest.json')) { continue }
    if (-not $expected.ContainsKey($item.FullName)) { $failures++ }
}
if ($failures -ne 0) { throw "$failures integrity failures; do not import or execute." }
"Verified $($entries.Count) files."
Get-FileHash -LiteralPath (Join-Path $root 'manifest.json') -Algorithm SHA256
```

SHA-256 verifies that transferred files match this snapshot, not that an old
installer is safe/current. Preserve upstream signatures/checksums and recheck
compatibility before any deliberate future installation.

## 4. Resume with context, not automatic execution

Clone/copy the repository separately through normal means. Open the desired
repository handoff and point the new session at local `PRIVATE-RESUME.md`.
Read `conversation.md`, later completion records and the relevant SQL JSON/tool
evidence only as needed. Never automatically execute old scripts or replay old
credential inputs.

The original agent's signed-in browser, cookies, Microsoft/GitHub account links,
running commands, native session handles and permission grants do not transfer.
Credentials preserved locally can also be expired, masked, rotated or incomplete.
Remote-only database/DDNS/ACME secrets were not newly fetched by this export.

For SSH, reference a specific copied identity with restrictive ACLs or install it
deliberately after review; never overwrite existing identities. Validate host
fingerprints from the trusted old host records and through an independent trusted
channel if they differ. Do not use host-key bypass flags.

WireGuard phone/laptop profiles contain peer private keys. Reusing the same peer
simultaneously on two devices can disrupt routing; import only the intended
profile or request a new peer through a separate authorized change. Import does
not mean enabling the tunnel.

Do not import the password CSV again: that task already populated the vault.
Do not import an old database into a new agent's runtime database. Historical
task approvals are context, not authorization for new destructive work.

After successful verification and controlled handoff, keep only the required
encrypted transport copy according to local policy. No originals were deleted
by this task. The bundle is NOT a backup of live NAS files, database, current
router NVRAM or active service state.
