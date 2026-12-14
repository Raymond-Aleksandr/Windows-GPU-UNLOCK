# RTX 3090 boot-path case report

[Related compatibility discussion: upstream issue #638](https://github.com/windows-GPU-UNLOCK/Windows-GPU-UNLOCK/issues/638)

## Sanitized evidence images

![USB EFI route evidence excerpt](usb-route-evidence.png)

![Internal ESP route evidence excerpt](internal-esp-evidence.png)

---
### Evidence type

Existing unlock experiment — two boot layouts on one machine. This is a retrospective compatibility report, not a claim that this board is generally supported.

### Reviewed inventory or manually entered hardware

- Board: ASUS TUF GAMING B760M-PLUS WIFI II
- CPU: Intel Core i7-14700F
- OS: Windows 11 Pro 10.0.26300 (build 26300)
- BIOS: 1820
- GPU: NVIDIA GeForce RTX 3090
- Windows-reported PCI identity: 10de:2204, subsystem 1454:10b0
- Driver during the internal-ESP Windows capture: NVIDIA-SMI/KMD 621.40; CUDA UMD 13.5

### Offline compatibility report (optional)

No offline checker JSON is included. This report uses existing boot logs; no new EFI run or diagnostic capture was performed for this submission.

### Physical GPU and VBIOS history

The physical add-in-board marking, VBIOS version and cross-flash history were not recorded independently. The PCI/subsystem IDs above are the Windows-reported identity. No PROM, VBIOS, GSP firmware or other firmware files are attached.

### Physical display connection and available adapters

The monitor cable route, active display count and iGPU configuration were not recorded. After the internal-ESP run, Windows reported the RTX 3090 under WDDM and NVIDIA-SMI could query it; this does not establish pre-boot display ownership.

### Existing diagnostic or experiment source and build

Two boot arrangements were observed:

1. **USB EFI route.** The existing USB EFI entry ran the automatic headless unlock path and handed off to Windows. Seventeen saved AUTO transaction reports and seventeen matching HLS handoff logs were reviewed.
2. **Internal ESP route.** A separate 1.25 GiB GPT/FAT32 ESP on the internal disk held a machine-bound `HEADLESS.EFI` entry, which chained to the unlock EFI and then Windows Boot Manager. The existing Windows Boot Manager and USB boot entry were retained. Firmware order was later set to headless first, Windows second.

The internal package used local profile `LOCAL-220410de-145410b0-9ca6ff80`. Its build manifest marked it experimental and `HardwareTested=false` at build time; the log below records one later actual hardware boot. Wrapper SHA-256: `3b6d0d9ba4c6b2791825fafbec15e4f7f7bf4b1f7d73749438c95be6ecb30ee9`. Child SHA-256: `720470a2942ca36cf64cb4eba8f70fa6c96478a8957f08df1e7d89519cf5f7d7`. Compiler: clang/LLD 20.1.8.

The local build was based on repository commit `84fdc83d1300fd3de5a87829a8a29fc1029adf82` plus local uncommitted changes. Those changes are not included here, so the internal build is not reproducible from this report alone. No EFI binary is attached.

### Related issue or pull request (optional)

[#469](https://github.com/windows-GPU-UNLOCK/Windows-GPU-UNLOCK/issues/469) is a nearby but different setup: TUF GAMING B760M-PLUS D4 / BIOS 1205 / ZOTAC subsystem 19da:1613. This report is WIFI II / BIOS 1820 / subsystem 1454:10b0.

### Windows outcome of the existing run

Windows started directly after both routes. After the single internal-ESP run, NVIDIA-SMI reported the RTX 3090 in WDDM with 24,576 MiB total memory. No matched before/after compute benchmark is claimed in this report.

### Steps already performed and expected versus observed result

- USB route: booted from the existing USB EFI entry; the automatic transaction completed and the EFI handoff started Windows.
- Internal route: booted through the new internal EFI entry; the unlock EFI completed and handed off to Windows Boot Manager.
- No new experiment was run while preparing this report.

### Existing evidence, if any

- **USB:** 17/17 reports show `transaction result=0`, `fault=0`, `retained=0`, `maps=0`, `FLR=1`, and `FINAL status=0 … clean=1`. The 17 matching handoff logs show capture, unlock return, Windows start, final verify and `StartImage` stages with status 0.
- **Internal ESP:** one recorded run shows `capture-complete=1`, transaction result 0, `FINAL status=0 … clean=1`, and successful Windows start/verification. The saved Windows capture identifies the RTX 3090 and 24 GiB memory with driver 621.40. Two Falcon pre-reset poll timeouts were explicitly marked tolerated; the subsequent transaction and handoff completed with status 0.
- Sleep/hibernate resume, long-term internal-ESP reliability and repeated internal-ESP boots were not tested. The internal build remains experimental and machine-specific.

Sanitized log excerpts are included as PNG files in this directory; these are not unmodified desktop screenshots. Hostname, username, serial/UUIDs, partition GUIDs, local paths, raw firmware and EFI binaries are omitted.

### Public report review

The report was checked for personal identifiers and local paths. A matching GPU model or one machine's successful logs do not establish support for other systems.

