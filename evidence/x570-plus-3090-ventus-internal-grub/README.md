# X570-Plus / RTX 3090 Ventus — internal ESP chainloaded from GRUB

## Provenance and build scope

One machine, contributor-reported, 2026-12-13. The maintainer has not run a hardware test for it.
The EFI hashes in [summary.json](summary.json) are the exact files that booted.

They were built from upstream `7341e51` with four local patches
(`0001-build-profile-local-flag`, `0002-single-rtx-console-diagnostics`,
`0003-headless-child-contract-and-prepare`, `0004-allow-local-internal-build`), clang 23.1.7 and
Python 3.13, with the wrapper flags
`-DGU_FULL_UNLOCK -DGU_AUTOMATIC_BOOT -DGU_PROFILE_LOCAL -DGU_HEADLESS_RESEARCH -DGU_SINGLE_RTX_CONSOLE`
and the child built as `-HardwareProfile local -InternalBoot -AutomaticBoot -HeadlessResearch -AllowLocalInternal`.
That base is 47 commits behind `main` at the time of writing, so **the current source is not what ran**.

The patches are documented for reproduction, not proposed here as accepted source changes. The
wrapper embeds this machine's Windows ESP identity, so its hash differs on any other machine.

Full source, release zip, patch set, tools and logs: https://github.com/g3org3yo/rtx3090-msi-ventus3x-internal-unlock
(tagged `v1.0.0`, all binaries and source covered by `checksums.txt`).

## Authorship

Drafted with an AI agent (Hermes) working from this machine's own retained log files. Every value in
[summary.json](summary.json) and [report-excerpt.txt](report-excerpt.txt) was copied programmatically
from those files; none was reconstructed from memory. The hardware runs, the partition work and the
boot selections were performed by the contributor.

## Machine

| Item | Value |
|---|---|
| Board | ASUS TUF GAMING X570-PLUS (WI-FI), AMI Aptio, BIOS 5021 |
| CPU | AMD Ryzen 7 5800X (no iGPU) |
| GPU | MSI GeForce RTX 3090 Ventus 3X OC 24 GB — `10de:2204` / `1462:3881`, BDF `0000:0a:00.0`, VBIOS `94.02.42.00.2f` |
| Chip / memory | `0xb72000a1` / `0x6000` MiB reported usable |
| OS | Windows 11 Pro `10.0.26300`, driver 621.47 KMD, CUDA UMD 13.5 |
| Display | all monitors on the RTX; single-slot console release (`GU_SINGLE_RTX_CONSOLE`) |
| Firmware | CSM off, Fast Boot off, Fast Startup off (`HiberbootEnabled=0`) |
| Secure Boot | **disabled** — `Confirm-SecureBootUEFI` = `False`, `UEFISecureBootEnabled` = `0`; a custom `sbctl` keyset is enrolled from an earlier Linux install but is inactive |

Same physical machine as the USB evidence in issue #316, on a different boot route.

## Route: GRUB chainload, not firmware registration

```
GRUB (Linux install on a second disk)
├─ Windows 11 - RTX 3090 unlocked → chainload (hd0,gpt3)/EFI/WindowsGPUUnlock/AUTO.EFI
│                                   AUTO.EFI → UNLOCK-HEADLESS.EFI → transaction → StartImage(bootmgfw.efi)
└─ Windows 11 - stock             → chainload (hd0,gpt1)/EFI/Microsoft/Boot/bootmgfw.efi   (untouched)
```

The payload lives on a dedicated 1 GiB FAT32 partition on the internal Windows disk, typed *EFI
System* (`c12a7328-…`), separate from the 100 MiB Windows ESP, which is not modified. The volume
holds `\EFI\WindowsGPUUnlock\AUTO.EFI` and `\EFI\WindowsGPUUnlock\UNLOCK-HEADLESS.EFI`.

What is new here relative to `docs/HEADLESS.en.md`:

* **No firmware boot entry is registered.** `Headless.ps1 -Register` / `-EnableAutomatic` was not
  used; firmware boot order and `displayorder` are unchanged. The unlock happens only when the GRUB
  *unlocked* entry is chosen, and the stock entry next to it always boots untouched Windows.
* **Boot loader is the selector, not the firmware** — so BIOS/firmware differences in
  `bootsequence`/`displayorder` handling do not affect the route, at the cost of a GRUB install on
  the machine.
* **Secure Boot was off.** `Confirm-SecureBootUEFI` returns `False`, `UEFISecureBootEnabled` is `0`,
  and no recorded boot captured a Secure-Boot-on state — so this evidence says nothing about Secure
  Boot *enabled*. The firmware does hold a custom keyset (PK `CN=Platform Key`, KEK
  `CN=Key Exchange Key`, db `CN=Database Key` twice plus a `CachyOS EAC CA`, alongside Microsoft's
  certificates) from an earlier Linux install, but with Secure Boot off it verifies nothing. An
  earlier attempt to run this machine with Secure Boot on reportedly failed; nothing from it was
  captured, so it is not evidence either way, and a re-test is planned.

Not covered: GRUB versions other than the CachyOS install on this machine, single-disk layouts with
no second OS, and any firmware other than BIOS 5021.

## Recorded runs

One full log set was retained (`HLS000000.TXT` + `AUTO000000\REPORT.TXT`); two unlocked boots were
benchmarked.

| Run | Boot | Pre-check | Entry SS0 / SS1 | Result | FP16 measured |
|---|---|---|---|---|---|
| A | full shutdown, GRUB unlocked entry | passed (cold) | `0x70240130` / `0` | `FINAL status=0 clean=1`, one FLR, Windows started, display recovered | 111.49 TFLOPS (1.85×) |
| B | full shutdown, GRUB unlocked entry | passed (cold) | `0x70240130` / `0` | same transaction shape | 110.24 TFLOPS (1.83×) |

After the transaction: `SS0=0x88888888 SS1=0x8`, GFW boot completed, WPR2 cleared, BME off, no
retained mappings (`transaction result=0 containment=0 started=1 quiesced=1 fault=0 retained=0 maps=0 FLR=1`).
The wrapper log ends with `verify-complete` and `StartImage` of Windows Boot Manager.

## Where a USB build does not survive this route

Four separate failures appeared while moving from a working USB build to this one. Each produced a
different, initially opaque symptom:

| # | Change made | Symptom | Fix |
|---|---|---|---|
| 1 | profile not compiled in | profile constants default to `0xf5000000`, cold check rejects the card | build the wrapper with `-DGU_PROFILE_LOCAL` |
| 2 | no headless/single-GPU console flags | `console-prepare-preflight=0x8000000000000003` (`EFI_UNSUPPORTED`), "HANDOFF STOPPED" | add `-DGU_HEADLESS_RESEARCH -DGU_SINGLE_RTX_CONSOLE` |
| 3 | child name differs from the USB child | wrapper loads `UNLOCK-HEADLESS.EFI`, volume only had `UNLOCK-AUTO.EFI` | build and stage the internal headless child |
| 4 | child contract regenerated from the USB child | size/SHA gate rejects the payload (`EFI_CRC_ERROR`) | regenerate `child-contract.h` from the internal child after every child build |

Cosmetic leftover, no functional effect: the internal build still prints
`ARMED: one transaction is starting. Do not reset or remove the USB.` (REPORT.TXT line 90).

## Gates and transaction

Selected verbatim lines from the retained logs (full excerpt in
[report-excerpt.txt](report-excerpt.txt); PROM image, raw graph log, driver dumps and partition
identifiers excluded):

```
internal-handoff-v1 status=0x0000000000000000
disp-single-mode status=0x0000000000000001
console-prepare-preflight status=0x0000000000000000
full-preparation-result status=0x0000000000000000
original-unlock-return status=0x0000000000000000
verify-complete status=0x0000000000000000
full-windows-start status=0x0000000000000000

live PROM hash matched=1
cold observed: profile=entryLatchedSs1Full chip=0xb72000a1 memory=0x6000 SS0=0x70240130 SS1=0
entry selectors: latched_once=1 SS0=0x70240130 SS1=0 SS0target=0x88888888 SS1policy=full SS1target=0x8
pre-FLR selectors: ss0=0x88888888 expected=0x88888888 ss1=0x8 expected=0x8
post-FLR SEC2 reset released, GSP halted, BME=0 pending=0 WPR2=1ffffe00:00000000 SS0=88888888 SS1=00000008
BME containment: attribute_status=0 hardware_status=0 command=0x3 cached=0x300 pending=0
transaction result=0 containment=0 started=1 quiesced=1 fault=0 retained=0 maps=0 FLR=1
FINAL status=0 stage=transaction attempted=1 driver_release=0 clean=1
```

## Measurements

`torch 2.11.0+cu128`, CUDA 12.8, cuDNN 91900, median of repeated GEMM sweeps, nothing else on the
GPU, stock clocks. The stock column was captured on this machine by booting the stock GRUB entry.

| Precision | Stock | Run A | Run B |
|---|---|---|---|
| FP16 tensor | 60.38 TFLOPS | 111.49 (1.85×) | 110.24 (1.83×) |
| BF16 tensor | 60.36 | 114.55 (1.90×) | 115.56 (1.91×) |
| TF32 tensor | 31.83 | 55.67 (1.75×) | 54.21 (1.70×) |
| FP32 CUDA cores | 21.74 | 22.38 (1.03×) | 23.06 (1.06×) |

FP32 is the negative control: raster/CUDA-core throughput is unchanged, so the gain is in the tensor
path and not in clocks. Absolute TFLOPS are only comparable across machines if the same torch build,
input shapes and clock policy are used.

## Volume maintenance finding

The wrapper writes an `HLSnnnnnn.TXT` per boot (~905 KB) plus one `AUTOnnnnnn` folder per transaction.
On a 1 GiB volume that fills after roughly 1,100 boots, after which the wrapper starts failing with
`EFI_VOLUME_FULL`. A `SYSTEM` scheduled task at system start keeps the newest 5 logs and 3 report
folders (`tools/trim-logs.ps1` in the archive). This is the one operational footgun of the stickless
route; the USB route hides it by starting from a fresh stick.

## Not established

* repeated cold-boot reliability beyond the recorded runs; no long soak
* Windows restart (warm) behaviour through this route — recorded runs are full shutdowns
* sleep/hibernate resume
* any card or board other than this one, including other `10de:2204` / `1462:3881` cards
* GRUB routes other than this one on BIOS 5021
* Secure Boot **enabled** on this machine: the custom keyset is enrolled but Secure Boot is off, and
  a Secure-Boot-on attempt (reported as failing earlier, nothing captured) has not been reproduced
* Microsoft-keys-only Secure Boot, and re-signing `AUTO.EFI`
* long-term stability, games/applications, anti-cheat behaviour
* any claim about the current `main` source, which is 47 commits ahead of the base built here

## Related

* [#316](https://github.com/windows-GPU-UNLOCK/Windows-GPU-UNLOCK/issues/316) — USB-route evidence
  for the same machine, GPU and benchmarks
