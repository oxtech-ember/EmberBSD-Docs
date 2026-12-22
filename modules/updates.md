# Update architecture

An enrolled EmberBSD installation uses one base program, `ember-update`, for packages and OS releases.
The storage profile determines when an update takes effect and how the device can recover.
Python, the development SDK and S3 publisher credentials belong on the build host.

## From the build host to the device

| Component | Responsibility |
| --- | --- |
| Ports and OS build host | Build binary packages, distribution sets, kernels and matching modules. |
| SDK publisher | Resolve package dependencies for each target. Publish immutable artifacts, a signed release and the signed channel pointer to S3. |
| Base service | Fetch the channel over HTTPS. Verify both CMS signatures, validity periods, target identity, archive sizes and SHA-256. Select an eligible OS generation and installed packages. |
| Common installer | Prepare the inactive FFS root from a snapshot of the running system. Install verified local package archives with `pkg_add`. |
| Boot adapter | Report the running and confirmed slots. Arm, cancel or confirm a one-time trial using the firmware's boot interface. |
| Hardware profile | Identify the target ABI, boot files, partition labels, hardware reset provider and local health check. |
| Discover and the notifier | Read local update state. Discover uses polkit to request an update or to install the package version selected in the Store. The base service owns the transaction. |

The TLS certificate store authenticates the HTTPS endpoint. The release root in
`/etc/openssl/emberbsd-release-root.pem` authenticates the publisher.
Machines with a compatible target can share package archives. Their OS profiles also identify the kernel, boot files and modules.
[Native client and signed release contract](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md)

The S3 channel serves one current inventory. After switching the signed channel pointer, the publisher removes superseded metadata and files.
Records that enrolled devices still need to download must stay in the current inventory.
After an unconfirmed trial, the loader selects the confirmed local root on the next boot, even without a network connection.
[S3 layout and retention](https://github.com/oxtech-ember/EmberBSD-SDK/blob/main/docs/s3-distribution.md)

## Enable automatic updates

Enrolled images start `/etc/rc.d/ember_update` after networking and TLS initialization.
The service checks at boot and then hourly for eligible work. It retries delivery failures.
Automatic OS checks have their own daily schedule.
The default package interval is `hourly`. Set `ember_update_packages_interval=daily` for daily Store updates.
Manual checks and installations follow their own commands and do not reset the automatic schedule.
A device that loses time while powered off can temporarily reject a new signed channel.
Check UTC with `date -u`. If NTP is enabled, `ntpq -pn` shows the selected peer.
After the clock synchronizes, the service retries automatically. If the channel has expired at the correct time, the publisher must refresh it.
At boot, the rc script also checks an already staged trial when periodic updates are disabled.
The image supplies `/etc/ember-update-profile.json`. Administrators set policy in `/etc/rc.conf`.
This example selects the current channel, daily package updates and a restart window from 01:00 to 04:00 local time.

```sh
certctl_init=YES
ember_update=YES
ember_update_packages=YES
ember_update_packages_interval=daily
ember_update_os=YES
ember_update_channel=current
ember_update_reboot="01:00-04:00"
```

The default restart policy is `ask`. A prepared update waits for an authorized restart.
Run `ember-update status` and `ember-update history` as an ordinary user.
As root, run `ember-update` without arguments to update manually. It checks the channel, installs the selection and restarts at once when the new slot needs a restart.
Running the command is the consent to restart; `ember_update_reboot` governs only the service and the Store.
Manual and background installations use the same lock.
With a local kernel, status reports an OS hold. Compatible package updates can proceed.
[Service startup](https://github.com/oxtech-ember/EmberBSD/blob/main/etc/rc.d/ember_update) · [Client settings and commands](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md)

## What happens at installation

| Installed profile | Result |
| --- | --- |
| Single root | The service updates installed packages in place. Each successful registration is visible immediately. An interruption can leave a partially applied package selection. For an OS upgrade, use the profile's separate installation procedure. |
| Embedded system with two FFS roots | Stage the OS, installed packages and their registrations on the spare root. The application and OS can roll back together. |
| Workstation with two FFS roots and a shared data volume | Stage the OS separately. An OS-only trial uses the installed package tree on the data volume. Store updates prepare a separate package tree there. The two system roots mount the same home directories. |

Both two-slot profiles require a qualified boot adapter. The installed storage
profile selects the behavior on any supported CPU architecture. The signed
release, target checks, confirmation and hardware reset contract are common.

The signed boot set supplies drivers for its kernel. The installed profile
specifies which modules the device requires. A release can add an optional
driver without changing that profile or enabling the driver at startup.
The [slot installer contract](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md#publication-and-installation)
also explains how local kernel updates select modules.

Embedded images use memory for runtime files, temporary files and logs by default.
A restart discards these files. Mail and its queues stay on disk.
On the first boot of an updated slot, the system adopts this policy for the original embedded GPT layout.
Custom layouts and the previous slot keep their settings.
Early images did not record a choice to keep files on disk.
See [mount settings](https://github.com/oxtech-ember/EmberBSD/blob/main/ember/tools/docs/automatic-system-update.md) to keep the old layout or retain only the logs.

Slot preparation uses disk space on the active root. Size this root for temporary update files as well as the installed system.
The installer keeps its work files out of the new root.

For an embedded package-only update, the installer compares the spare root with a snapshot of the running system.
It keeps matching files on the spare root, removes stale entries and copies changes, including local settings.
The comparison takes time even for a small package, but saves writes to the device.
On an empty spare root every file must be copied.
After a forced restart the spare file system can fail its check. The installer then creates a fresh one and copies the snapshot.
The package and its registration change together on the spare root. A failed trial returns to the previous versions of both.

On a workstation the system roots contain the base, kernel and local OS configuration.
Size them for installation and update staging. Allocate the other space to
the data volume. Application files, their package database and personal files
can then share capacity. An OS-only release keeps the current applications
in place. The Store installs a changed package and its registration in the
candidate package tree before activation. A failed trial can still select the
previous package tree. User documents stay current across both boots.
On a workstation with `shared_data` and daily package checks, an automatic pass handles only the OS when both checks are due.
This pass checks the kernel, drivers and base as part of the OS release.
The Store check remains due for the next eligible pass. If the OS pass prepares a slot, the Store waits for confirmation or rollback.
Applications that change their document or database formats need their own
migration and recovery path. See the [workstation storage contract](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md#workstation-storage).

On two-slot systems the installer compares the previous and new distribution defaults with the site's configuration.
A conflicting edit stops preparation. The service arms the loader only after it verifies the installation receipt.
The loader consumes the trial request before entering the candidate.
The updater verifies the candidate's boot identity and runs the profile's local health check.
It retries the check while startup services become ready. All attempts share one time limit.
A successful check permits confirmation. If the trial fails, the reset provider restarts the system from the confirmed root.
The service records the failed OS generation and waits for a newer compatible release.
Applications that share data across slots must support its format after rollback.

The service writes public state atomically to `/var/db/ember-update/state.json`.
It records the last verified channel release, available OS generation, packages, reboot requirement, kernel hold and recent history.
The desktop reads this public state for update notifications. Read the local history after restarting to distinguish preparation, confirmation and rollback.
After confirmation, the available generation clears. Root can read the installed generation from the private receipt in `/var/db/ember-update/os-release.json`.

Discover obtains its Store catalog from `ember-update catalog`. An ordinary user can read it.
Installation requires authorization. The client verifies that the selected version still belongs to the current signed catalog.
It installs the application and its dependencies with the same storage and rollback policy as other package changes.
[Store command contract](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md#store-catalog-and-application-installation)

## Older installations and other media

Check for `/usr/sbin/ember-update` and the installed profile first.
An older image with `ember_os_update` uses its original release and recovery procedure until it migrates or is reinstalled.
Its one signed transition release was published for the only enrolled legacy U-Boot FFS profile, `a733-zero3w-ember64-minimal-noldap-comp`.
The old service stages the candidate. At first boot the native service checks the old receipt, the running kernel and local health.
The confirmed generation becomes the minimum for later updates. The service imports the old OS and package enable flags.
On that boot the rc script reads the imported settings, applies local overrides, and starts the native service if enabled.
If an earlier transition left the service stopped with `ember_update=YES`, a normal system reboot starts it.
Later updates use the standard sets.
[First boot and recovery](https://github.com/oxtech-ember/EmberBSD/blob/main/usr.sbin/ember-update/README.md#one-time-transition-from-the-former-ffs-updater)

Use the hardware profile to check boot and recovery support. A second partition alone cannot reset a hung kernel.
A NOR image needs space for a complete recoverable candidate and firmware that can select it.
[Installed-system procedures](https://github.com/oxtech-ember/EmberBSD/blob/main/ember/tools/docs/installed-system-update.md) · [Hardware profiles](https://github.com/oxtech-ember/EmberBSD-DevBoards/blob/main/catalog.json)
