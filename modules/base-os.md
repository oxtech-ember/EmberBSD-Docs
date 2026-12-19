# Base operating system

[Modules](README.md) · [Kernel configuration](../configuration/kernel-and-hardware.md)

The base OS provides the execution environment shared by applications.
The kernel manages processes, virtual memory, scheduling, files, sockets, and device access.
Base userland supplies system libraries, administration commands, startup scripts, and services.

## Interfaces and dependencies

Applications use supported POSIX/BSD interfaces and the target ABI.
Kernel subsystems use internal OS interfaces with explicit locking and resource lifetimes.
The kernel, headers, libc, startup objects, and selected runtime must form a compatible target set.
Host libraries belong to native tools, not target application links.

Desktop sessions, Spark and the [embedded QML renderer](runtime.md) are optional consumers of the base OS.
A bootable composition still needs the selected architecture, boot path, drivers, and root filesystem.
Small-memory targets can have narrower supported configurations.

## Time and idle CPUs

A timecounter measures elapsed time. A timer interrupts a CPU when work is due.
These functions must remain independent so time can advance while a CPU sleeps.

The scheduler decides when a CPU can rest. Callouts manage timeouts and cancellation.
The [clock interrupt queue](https://github.com/oxtech-ember/EmberBSD/blob/main/share/man/man9/clockintr.9) selects the next deadline on each CPU.
Only the local timer driver programs the hardware. An earlier request from another CPU can wake the owner.

With a one-shot timer, an idle secondary CPU can defer its regular tick and account for missed periods on wake.
The primary CPU keeps the system tick. Profiling can require regular ticks on all CPUs.
Platforms with periodic timers retain tick-based waits. Applications use the same sleep interfaces in either mode.

A deferred tick can let a secondary CPU power down through Arm PSCI.
The board must describe a state that accepts an interprocessor wake signal.
If the local timer stops, the primary CPU covers the deadline. The sleeping CPU still owns its queue.
On wake, the kernel restores the CPU and interrupt priorities before it handles pending work.
Short waits and unsupported states use the normal idle instruction. Cluster sleep requires a separate wake path.

## Memory ownership

UVM tracks swap space by page offset within an anonymous object.
Wiring a page releases its own swap slot. Discarding a range removes its slot references.
Other pages keep their backing storage.
If a page is still on loan, UVM wires a private copy and leaves the original with the borrower.

On AArch64, the native pmap synchronizes cached RAM when it adds or removes an uncached mapping.
Avoid writes through a cached alias while the uncached mapping is active.
Drivers still use `bus_dmamap_sync` when ownership passes between the CPU and a device.

## Source map

| Path in the OS repository | Responsibility |
| --- | --- |
| `sys/kern`, `sys/uvm` | Core kernel services and virtual memory |
| `sys/arch`, `sys/dev` | Architecture code and device support |
| `sys/fs`, `sys/ufs` | Filesystem implementations |
| `sys/net`, `sys/netinet`, `sys/netinet6`, `sys/net80211` | Network stacks |
| `lib`, `libexec`, `bin`, `sbin`, `usr.bin`, `usr.sbin` | Libraries, services, and commands |
| `etc`, `share`, `distrib` | Configuration, shared build rules, and distribution integration |
| `tests`, `regress`, `ember/tests` | Tests and EmberBSD integration checks |

Kernel configuration chooses compiled capabilities.
Build variables choose base outputs. Installed service configuration chooses what starts.
These are separate controls; see the [configuration map](../configuration/README.md).

## Read the owner

- [OS build guide](https://github.com/oxtech-ember/EmberBSD/blob/main/README.ember.md)
- [Kernel development](https://github.com/oxtech-ember/EmberBSD/blob/main/ember/development/kernel.md)
- [Service and application configuration](https://github.com/oxtech-ember/EmberBSD-Docs/blob/main/configuration/services-and-applications.md)
- [OS source tree](https://github.com/oxtech-ember/EmberBSD)

Source availability does not qualify every inherited architecture or configuration.
Use the selected platform's current build and execution evidence.
