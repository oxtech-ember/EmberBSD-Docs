# Sources and review baseline

[Guide](README.md)

This guide was checked against published sources on 2026-11-15.
The table records the source revisions used for the initial explanation.
Page links normally follow `main` so readers can find the current owner contract.
Use these pinned revisions when comparing the guide with its original baseline.

| Owner | Reviewed revision | Main material used |
| --- | --- | --- |
| EmberBSD | [`4b0a7d3299c6`](https://github.com/oxtech-ember/EmberBSD/tree/4b0a7d3299c6f5e287e50730d4c8cc7f241175ab) | README, ownership, contribution guide, `EMBER64`, user guide, littlefs contract, and subsystem entry points |
| Ports | [`038f206fd08f`](https://github.com/oxtech-ember/EmberBSD-Ports/tree/038f206fd08f4422139029c3c092f3e8821ce737) | README, package selection, and package-set definitions |
| SDK | [`e73222fdba3c`](https://github.com/oxtech-ember/EmberBSD-SDK/tree/e73222fdba3cfc582e84686573f88e35c240d65e) | README, tool selection, package selection, client configuration, and selector implementation |
| DevBoards | [`81f916b8a45d`](https://github.com/oxtech-ember/EmberBSD-DevBoards/tree/81f916b8a45d545848fc3c130f42ecc2e4055edd) | Reader entry points, hardware ownership, and catalog structure |
| Spark | [`4f4f91e2e018`](https://github.com/oxtech-ember/EmberBSD-Spark/tree/4f4f91e2e01881ba933ea7fa5d64da42de600aeb) | README, runtime/extensions, cross-build guide, and build options |
| Runtime | [`4eb00179fae3`](https://github.com/oxtech-ember/EmberBSD-Runtime/tree/4eb00179fae3d79c69acc86476a567d89b50b9da) | Purpose and explicit design-stage boundary |
| Examples | [`fe58ba7dad1a`](https://github.com/oxtech-ember/EmberBSD-Examples/tree/fe58ba7dad1a98ae23b95c1bd144f75bd22880a9) | Application catalog and ownership |

The guide summarizes these sources in original prose.
Source code is also documentation; exact interfaces and configuration references remain with their implementation owners.
Each source repository retains its own licensing and attribution.
New guide text uses [BSD-2-Clause](LICENSE).

## Wi-Fi review

The [Wi-Fi chapter](modules/wifi.md) was reviewed on 2026-11-18.

| Owner | Reviewed sources | Scope |
| --- | --- | --- |
| EmberBSD | [net80211](https://github.com/oxtech-ember/EmberBSD/tree/139d373fe22caf2781f34b23a1b92be096ffd959/sys/net80211), [experimental iwx](https://github.com/oxtech-ember/EmberBSD/tree/139d373fe22caf2781f34b23a1b92be096ffd959/ember/development/iwx-be200) | Native association, scan input, HT/VHT, iwx HE/EHT limits, SAE key ownership, aggregation and recovery |
| EmberBSD | [ESP](https://github.com/oxtech-ember/EmberBSD/tree/139d373fe22caf2781f34b23a1b92be096ffd959/sys/arch/riscv/espressif), [bwfm](https://github.com/oxtech-ember/EmberBSD/blob/139d373fe22caf2781f34b23a1b92be096ffd959/sys/dev/ic/bwfm.c), [aicwf](https://github.com/oxtech-ember/EmberBSD/blob/139d373fe22caf2781f34b23a1b92be096ffd959/sys/dev/sdmmc/if_aicwf.c) | FullMAC station capabilities, Action transport and connected scans |
| Ports and base | [Ports WPA recipe and checks](https://github.com/oxtech-ember/EmberBSD-Ports/tree/7f56946263c59f55a67b5aa1d379c4beba956376/pkgsrc/net/wpa_supplicant), [base build](https://github.com/oxtech-ember/EmberBSD/tree/139d373fe22caf2781f34b23a1b92be096ffd959/external/bsd/wpa) | Shared BSD backend, build profiles and BTM response handling |
| EmberBSD, Ports | [SAE request channel](https://github.com/oxtech-ember/EmberBSD/blob/c308bc3eea262745cb71d01a462c8495a77a9288/sys/net80211/ieee80211_ioctl.h), [AIC adapter](https://github.com/oxtech-ember/EmberBSD/blob/c308bc3eea262745cb71d01a462c8495a77a9288/sys/dev/ic/aicwf.c), [AIC FT-SAE notes](https://github.com/oxtech-ember/EmberBSD/blob/c308bc3eea262745cb71d01a462c8495a77a9288/sys/dev/sdmmc/docs/aicwf-sae.md), [Ports FT-SAE patch](https://github.com/oxtech-ember/EmberBSD-Ports/blob/77e13ef0610d9f7cff9a8f1359ed1254f3ffda7c/pkgsrc/net/wpa_supplicant/patches/patch-zzz-emberbsd-ft-sae) | 802.11r FT-SAE and FT-PSK boundary, reviewed on 2026-11-29 |

For physical results, use the [DevBoards hardware profiles](https://github.com/oxtech-ember/EmberBSD-DevBoards/tree/main/boards).
The [iwx bench criteria](https://github.com/oxtech-ember/EmberBSD/blob/139d373fe22caf2781f34b23a1b92be096ffd959/ember/development/iwx-be200/README.md#software-verification-and-bench-remainder)
identify the radio checks still open for BE200 firmware TX.

## Graphics and compute review

The [graphics and compute chapter](modules/graphics-and-compute.md) was checked on 2026-11-15 against:

| Owner | Reviewed revision | Material used |
| --- | --- | --- |
| EmberBSD | [`8ae54fdfcf56`](https://github.com/oxtech-ember/EmberBSD/tree/8ae54fdfcf56eed96c4466b7d1fec12bc452e0c8) | DRM device/GEM/KMS interfaces; native identity, submission, syncobj, DMA-BUF, import/mmap and hotplug contracts; V3D, PowerVR, display, VirtGPU and NPU integration boundaries |
| Ports | [`865fa793bbe6`](https://github.com/oxtech-ember/EmberBSD-Ports/tree/865fa793bbe677d705ba40e304a948ee99a15f83) | Shared Mesa recipe/options, libdrm and Vulkan loader ownership, native generators, device/input integration, Qt bsdfb offscreen presentation, and UI measurement |

The [startup and idle section](modules/graphics-and-compute.md#startup-and-idle-devices) also uses [EmberBSD a69943f105ef](https://github.com/oxtech-ember/EmberBSD/tree/a69943f105ef48474968cd50cd2c37f2843cb063).
It covers firmware availability at root mount and display detection before mode setup.

The review separates API availability, backend selection, buffer sharing, hardware execution, and presentation.
Upstream Mesa and Khronos references explain API semantics, not EmberBSD device acceptance.
Hardware support records remain in DevBoards; no new GPU execution or conformance result is claimed.

## Ethernet review

The [Ethernet chapter](modules/ethernet.md) was checked on 2026-11-15 against EmberBSD
[`d0b62867b447`](https://github.com/oxtech-ember/EmberBSD/tree/d0b62867b4479ecf126f6e1ad795c15471e15f90).
The review covers interface/Ethernet lifecycle, packet queues and capabilities, MII/MDIO helpers,
GENET and EQOS controller paths, wm registration/offloads, PHY adapters, usbnet consumers, VirtIO,
VLAN/bridge/lagg interfaces, and the enabled wired supplicant backend.
IEEE references identify standards; source interfaces and driver behavior define the implementation boundary.
No new controller build, physical-link test, or standards conformance result is claimed.

## NPU review

The [NPU and inference chapter](modules/npu.md) was checked on 2026-11-15 against:

| Owner | Reviewed revision | Material used |
| --- | --- | --- |
| EmberBSD | [`049b6f9e2754`](https://github.com/oxtech-ember/EmberBSD/tree/049b6f9e27543300e969c2ee848d6792db646af8) | Native NPU attachment and VIPLite subset, fixed NN task, host fixture generation, MMU/DMA ownership, frontend/run completion, clock/power contracts, and executable source checks |
| Ports | [`865fa793bbe6`](https://github.com/oxtech-ember/EmberBSD-Ports/tree/865fa793bbe677d705ba40e304a948ee99a15f83) | ONNX Runtime features/options, LiteRT shared sources and CPU profiles, Compass userspace probe, Mesa Teflon selection, and openTPU tools |

Upstream ONNX, ONNX Runtime, LiteRT and Mesa references explain formats and extension mechanisms.
The review distinguishes a source package, runtime backend, native transport and executed workload.
It establishes no new arbitrary-model support, hardware execution, benchmark or standards-conformance result.
Hardware applicability and physical acceptance remain in DevBoards.

## Bluetooth review

The [Bluetooth chapter](modules/bluetooth.md) was checked on 2026-11-15 against:

| Owner | Reviewed revision | Material used |
| --- | --- | --- |
| EmberBSD | [`73529b6e94a8`](https://github.com/oxtech-ember/EmberBSD/tree/73529b6e94a8f004ef148928cc8857db03db697e) | HCI/L2CAP/RFCOMM/SCO contracts and implementations; USB/UART adapters; controller/firmware setup; pairing helpers and key service; HID, SPP, PAN and audio profiles; startup and focused checks |
| Ports | [`a2d6d55e841b`](https://github.com/oxtech-ember/EmberBSD-Ports/tree/a2d6d55e841b1ab4223198028a9f5ac5d56da30c) | BluezQt/Bluedevil client boundaries and the native HCI recorder |

Bluetooth SIG references define terminology and standard/profile roles, not EmberBSD conformance.
The proposed extension architecture compares primary FreeBSD, Zephyr, Apache NimBLE and BlueZ documentation, reviewed on the same date.
Those upstream implementations are design references, not installed EmberBSD capabilities.
No new build, pairing, profile-interoperability or physical acceptance result is claimed.

## Driver architecture review

The [driver architecture chapter](modules/drivers.md) was checked on 2026-11-15 against EmberBSD
[`379a9dcfe484`](https://github.com/oxtech-ember/EmberBSD/tree/379a9dcfe4843631379869c56264c0dbedd73fa6).
The review covers autoconfiguration and detach, bus-space/DMA manuals and ARM32 DMA implementation,
mutex and softint constraints, callout/workqueue lifetime, power transitions, usbnet stop/detach,
wm queue/watchdog paths, and native NVMe submission/completion and polled timeout handling.
It separates existing kernel mechanisms from the design obligations of each driver.
The examples establish the named interactions, not complete recovery or hardware support for every adapter.
No OS build, execution or physical-device acceptance result is added.

The [FUSB302 example](https://github.com/oxtech-ember/EmberBSD/blob/cc13911387bc6e4c3f23cee8805403e68a7fb198/sys/dev/i2c/fusbtc.c)
uses EmberBSD `cc13911387bc`. The review covers level interrupt masking,
thread context and polling when an interrupt route is unavailable.

## Bus and discovery review

The [bus and discovery chapter](modules/buses-and-discovery.md) was checked on 2026-11-15 against EmberBSD
[`e2943bdad622`](https://github.com/oxtech-ember/EmberBSD/tree/e2943bdad62240d6d61eb00eda06dcae9e137427).
The review covers ACPI namespace/resource handling and I2C imports; FDT attachment, providers and child imports;
PCI configuration-space discovery; USB hub/device/interface enumeration; SD/MMC host and SDIO function contracts;
I2C direct/indirect configuration; SPI controller/client interfaces and optional transfer capabilities.
DesignWare I2C ACPI/FDT attachments illustrate reuse of one controller core.
The linked ACPI and Devicetree specifications define terminology and description models, not EmberBSD conformance.
No build, bus interoperability or physical-device acceptance result is added.

## Evidence limits

The initial guide checked documentation, configuration names, command interfaces, and links.
It does not report a new OS build, package release, deployment, or hardware test.
Support records and executable evidence remain with their owners.

Conceptual explanations link to exact commands, configuration, and extension contracts at their owners.
When an implementation changes, update its exact documentation at the owner.
Update this guide when its conceptual explanation or source navigation changes.
Record a new baseline for the affected owner when checking a later revision.
Keep architecture intent, implemented behavior, and tested behavior distinguishable.

## Installation and configuration review

The installation/update model, service configuration and documentation ownership were reviewed on 2026-11-15
against EmberBSD [`343fff8fac54`](https://github.com/oxtech-ember/EmberBSD/tree/343fff8fac548e30560a55a28bd32c68bcfef2c4)
and SDK [`33a7cf5efba4`](https://github.com/oxtech-ember/EmberBSD-SDK/tree/33a7cf5efba4875404802cead6f66e26d5ef554e).
The former OS `doc/guide` material was synthesized into the existing configuration and development structure.
Exact installer procedures remain beside sysinst, which links the immutable historical VM receipts.
Startup, account, SSH and package details link to source manuals; DevBoards remains the hardware owner.
The review checked current guided/expert installation limits and separates the implemented host SDK
from the proposed device Runtime. It adds no build, VM or hardware acceptance result.

## Build architecture review

The [SDK build architecture](modules/sdk.md#build-architecture) was reviewed on 2026-11-22
against SDK [`acb763c`](https://github.com/oxtech-ember/EmberBSD-SDK/commit/acb763c),
Ports [`334dacdbb`](https://github.com/oxtech-ember/EmberBSD-Ports/commit/334dacdbb)
and EmberBSD [`25fbc4a`](https://github.com/oxtech-ember/EmberBSD/commit/25fbc4a).
It uses the SDK build profile, build workflow and client contracts, the prefix lock implementation,
and the Ports cross-build README on revision-only changes.
It adds no new build result.

## Kernel architecture review

The [kernel architecture](configuration/kernel-and-hardware.md#kernel-architecture) was reviewed on 2026-11-23
against EmberBSD [`230bbbc0`](https://github.com/oxtech-ember/EmberBSD/commit/230bbbc0):
the kernel guide, `sys/arch/evbarm/conf/EMBER64` and `ember/build-kernel.sh`.
It adds no new build result.

The [CPU idle section](modules/base-os.md#time-and-idle-cpus) uses
[EmberBSD c69f9c68e865](https://github.com/oxtech-ember/EmberBSD/tree/c69f9c68e865559a873c31029a729617407a639c)
for timer ownership, PSCI core power-down and interrupt restoration.

## Input review

The [input chapter](modules/input.md) was checked on 2026-11-24 against:

| Owner | Reviewed revision | Material used |
| --- | --- | --- |
| EmberBSD | [`2cc0af18d191`](https://github.com/oxtech-ember/EmberBSD/tree/2cc0af18d19151e3b0c5c5d8a093aa852d462f6d) | wscons event and gesture interface, Precision Touchpad driver settings and contract tests, laptop touchpad discovery |
| Ports | [`e1f07b796a42`](https://github.com/oxtech-ember/EmberBSD-Ports/tree/e1f07b796a4234411a51137c58cf6b19fc2cf9e6) | libopeninput wscons backend, hwdb scan code mapping and its test, `fnmedia` layout options |
| systemd | [`v262.2`](https://github.com/systemd/systemd/blob/v262.2/hwdb.d/60-keyboard.hwdb) | hwdb record format and the keyboard records that the libopeninput package installs |

The review describes the mapping mechanism. It claims no physical key result for a laptop model.

## Binary updates

The base client selects packages and OS sets from the signed S3 channel.
Its contract covers local policy, state, trial confirmation and rollback.
The rc service orders its first check after TLS trust initialization.
[OS client](https://github.com/oxtech-ember/EmberBSD/blob/2d137ce06dd080824bc3f10a55405870833a714c/usr.sbin/ember-update/README.md) · [Image mount policy](https://github.com/oxtech-ember/EmberBSD/blob/2d137ce06dd080824bc3f10a55405870833a714c/ember/tools/docs/automatic-system-update.md) · [Service ordering](https://github.com/oxtech-ember/EmberBSD/blob/9bc3439c46e/etc/rc.d/ember_update) · [SDK release format](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/sdk-client.md)
