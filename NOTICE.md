# Modification Notice — Osprey OS Fork of `linux-aegis`

This repository is a modified fork of
[`Athena-OS/linux-aegis`](https://github.com/Athena-OS/linux-aegis).

The repository license remains the **GNU General Public License v3.0**
(see [LICENSE](LICENSE), reproduced verbatim from the Free Software Foundation),
and the Linux kernel source built by `PKGBUILD` remains **`GPL-2.0-only`**.

## Prominent Notice of Modifications (GPLv3 Section 5(a))

Modified by **Jack Stevens (Osprey OS)** — `2026-12-29` through `2026-12-30`:

- **2026-12-29:** Updated `PKGBUILD` from Linux `7.3.10` to **`7.4.0`**
  (`cachyos-7.4.0-1`) and refreshed checksums.
- **2026-12-29:** Added `kali-wifi-injection-7.4.patch`, rebasing the
  `net/wireless/chan.c` hunk for Linux 7.4's
  `cfg80211_can_set_monitor_channel(rdev, chandef)`.
- **2026-12-29:** Updated `.github/workflows/build-and-publish.yml` to make GPG
  signing and Cloudflare R2 publishing optional when secrets are unset, fix
  passphrase handling (`--passphrase-file`), and publish to the **`osprey`** R2
  repository.
- **2026-12-29:** Added `.github/workflows/mirror-athena-to-r2.yml` (and
  subsequent `osprey-dory` / R2 signing workflows) for automated Osprey OS
  package publishing.

## Upstream Attribution

- **Athena OS Team** (`Athena-OS/linux-aegis`) — original Aegis profiles and PKGBUILD.
- **CachyOS Team** (`Peter Jung`, `Piotr Gorski`, `Vasiliy Stelmachenok`) —
  BORE scheduler, patchset, and base kernel configs.
- **Kali Linux** — WiFi injection, `carl9170`, Intel IOMMU, and platform keyring patches.
