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

During [process creation](https://github.com/oxtech-ember/EmberBSD/blob/main/lib/libc/gen/posix_spawn.3), the child applies its attributes before the caller resumes.
File actions can depend on the caller, for example when opening a FIFO.
Applications that need setup errors directly can request synchronous completion.

Desktop sessions, Spark and the [embedded QML renderer](runtime.md) are optional consumers of the base OS.
A bootable composition still needs the selected architecture, boot path, drivers, and root filesystem.
Small-memory targets can have narrower supported configurations.

## Time and idle CPUs

A timecounter measures elapsed time. A timer interrupts a CPU when work is due.
These functions must remain independent so time can advance while a CPU sleeps.

The scheduler decides when a CPU can rest. Callouts manage timeouts and cancellation.
The [clock interrupt queue](https://github.com/oxtech-ember/EmberBSD/blob/main/share/man/man9/clockintr.9) selects the next deadline on each CPU.
Each timer driver programs its own hardware. An earlier request from another CPU can wake the owner.

Application timers use deadlines on one-shot hardware. Periodic timers count elapsed intervals when delivery is late.
The [minimum interval](https://github.com/oxtech-ember/EmberBSD/blob/main/share/man/man7/sysctl.7) limits the requested rate.
It does not guarantee delivery latency. CPU timers still account for processor time in ticks.

Network protocols own their deadlines. [Route queues](https://github.com/oxtech-ember/EmberBSD/blob/main/share/man/man9/rt_timer.9) and IPv6 addresses use the next expiration.
[Protocol timers](https://github.com/oxtech-ember/EmberBSD/blob/main/sys/sys/protosw.h) run while work remains, such as fragment reassembly or multicast reports.
Their tick counts cannot measure elapsed time during idle periods.

[TCP](https://github.com/oxtech-ember/EmberBSD/blob/main/sys/netinet/tcp_var.h) reads uptime when it needs a timestamp or an idle interval.
Its clock keeps half-second units without a periodic wakeup.
Each connection retains its own deadlines for retransmission and keepalive.

With one-shot timers, each idle CPU can defer its regular tick until the next deadline.
The primary CPU updates the [timecounter](https://github.com/oxtech-ember/EmberBSD/blob/main/share/man/man9/timecounter.9) before it can wrap.
A wide counter allows up to ten seconds between updates. Other deadlines can wake the CPU sooner.
Clock corrections and leap seconds require updates at second boundaries.
An independent counter keeps time and supplies the system tick count while the primary CPU sleeps.
Each CPU accounts for idle periods on wake. Profiling or hardware requirements can keep periodic ticks active.
Applications use the same sleep interfaces in either mode.

The primary CPU accounts for the first due event at each timer interrupt.
One interrupt can serve several deadlines. An interrupt during active work does not imply a return from idle.

Arm PSCI lets a CPU power down when its next deadline permits.
A secondary CPU can stop its timer if the primary CPU covers its deadline.
It keeps its timer running if delegation would interrupt the primary during tickless idle.
Secondary CPUs can share a wakeup when the gap is too short for another deep sleep.
Each CPU keeps its queue and runs events only when due.

A separate timer must deliver a test interrupt to the primary before the kernel allows cluster idle.
On supported systems, `machdep.psci_cluster=1` permits cluster requests. The default is off.
Firmware selects the shared state. A CPU resume alone cannot establish cluster residency.
On wake, the interrupt controller restores priorities. Short waits use the normal idle instruction.

CPU frequency and idle depth are independent.
With `-f`, [powerd](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/powerd/powerd.8) selects a frequency for each shared clock domain from its busiest CPU.
The kernel owns voltage sequencing, supported operating points and thermal limits.
The administrator sets the upper target before starting the service.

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
