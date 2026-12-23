# Running Docker and Kind on a Rescued 10-Year-Old HDD: tmpfs, Page Cache and What I Measured 

I thought my 10-year-old laptop hard drive had died. I ordered an enclosure, connected it, and to my surprise, it booted. That gave me the chance to run hands-on experiments and see how far I could get with the hardware I had.

## TL;DR

### The problem

My old laptop HDD runs Linux on a machine with 8 GB of RAM and 8 CPU threads, yet the system felt painfully slow. During Docker and Kubernetes workloads, disk utilization sat between 90% and 100%, while the CPU spent much of its time in I/O wait. The machine was not short on CPU or memory; the disk was the bottleneck.

### The cause

Mechanical hard drives handle sequential data well, but typically manage only around 75–150 random I/O operations per second (IOPS). In my case, Docker's `overlay2` storage, image extraction, container logs, and Kubernetes components such as etcd generated many small, scattered reads and writes. Each request can require the drive's read/write head to seek to a different location. As a result, the disk can be fully occupied even when the amount of data being transferred is relatively small.

### The change

I used Linux `tmpfs`, a memory-backed filesystem, for selected directories. I mounted `/var/log` and `/var/tmp` on `tmpfs`, and also tested mounting `/var/lib/docker` with a 5 GB size limit. This moved much of the workload's filesystem activity away from the HDD while the system was running. During my Docker and Kubernetes (kind) sessions, the drive's utilization fell close to zero. Some background activity, such as journal or filesystem writes, could still wake the drive periodically.

## Why mechanical hard drives struggle with this workload

Hard disk drives (HDDs) store data magnetically on platters that spin beneath read/write heads. An actuator arm positions the heads over tracks on the platters. Unlike solid-state drives (SSDs), which use flash memory and have no moving parts, HDDs must wait for both the head to seek to the right track and the platter to rotate the requested sector into position.

Sequential reads and writes can proceed efficiently because nearby data is accessed in order. Frequent small operations are harder: file data, metadata, and journal updates may be in different locations, so the actuator repeatedly moves across the platter. The drive can spend much of its time seeking even if each operation transfers very little data.

Creating, updating, and deleting short-lived build artifacts or container scratch files also generates metadata operations and I/O scheduling work. Linux services and background processes can perform these operations even when I am not interacting with the machine.

## My machine and the goal

This article looks at disk activity on an old mechanical HDD running Linux. The machine has 8 GB of RAM, an approximately 467 GB disk, and 8 CPU threads. It had enough CPU and memory for the tasks I was running, but Docker and Kubernetes still felt laggy because storage was saturated.

My goal was to reduce unnecessary disk activity and make better use of the available memory. I focused on moving temporary files and Docker's working data to RAM-backed storage, then observing how that changed disk utilization. The aim was to reduce disk activity during these workloads, not to claim that the drive would never be accessed.

## Understanding the disk workload

A mechanical drive exposes storage through logical block addresses (LBAs). The operating system requests data by LBA, and the drive controller maps those requests to physical locations. The details of tracks, sectors, and platter position are managed by the drive.

Docker's `overlay2` storage driver presents a container filesystem by stacking read-only image layers (`lowerdir`) beneath a writable layer (`upperdir`). When a container starts, its filesystem is assembled from these layers. New or changed files are written to the writable layer. If a container modifies a file that exists in a lower layer, OverlayFS copies the file into the upper layer before applying the change. Deleting a lower-layer file creates a whiteout marker in the upper layer so the file is hidden from the container.

These operations can touch file data, inodes, directory entries, and the filesystem journal in different places on the disk. Image pulls and extraction add many small file operations. Container startup and Kubernetes components add more activity. The result is a workload with many scattered requests, which can saturate an HDD on seek time and rotational delay rather than raw bandwidth.

![Overlay2 layers and operations](./assets/overlay2_layers_and_operations.png)

The diagram shows how `overlay2` stacks read-only image layers beneath a writable layer and presents them as one merged view. (A) Reading an unchanged file uses a lower layer. (B) The first write to a lower-layer file triggers copy-up into `upperdir`, after which the change is applied. (C) Deleting a lower-layer file creates a whiteout marker in `upperdir`. `workdir` is internal scratch space used by OverlayFS.

![Overlay2 HDD head seeks](./assets/overlay2_hdd_head_seeks.png)

The same operations viewed from the disk's perspective: metadata, lower-layer data, the copy-up destination, and journal updates can reside in different regions of the platter. The head must seek between them. Each seek adds latency, so a workload that transfers little data can still keep the drive busy.

For more detail, see Docker's [OverlayFS storage driver documentation](https://docs.docker.com/engine/storage/drivers/overlayfs-driver/).

## Optimization 1: quieter filesystem activity

### What is `/etc/fstab`?

`/etc/fstab` (the filesystem table) is a configuration file that describes filesystems and where they should be mounted. Each entry specifies a device or filesystem, a mount point, a filesystem type, mount options, and boot-time handling.

In plain terms, `/etc/fstab` tells Linux what storage to attach to which directory and which mount options to use. Mounting attaches a filesystem to a directory, so it can be accessed like part of the normal directory tree. For example, mounting `tmpfs` at `/var/log` makes that directory use memory-backed storage while the mount is active.

### Changes I made

The following is an excerpt from my `/etc/fstab`. Device UUIDs are abbreviated here.

```fstab
# Root filesystem: original line commented out; new line includes extra options
#UUID=15dece7e-...  /  ext4  errors=remount-ro  0  1
UUID=15dece7e-...   /  ext4  errors=remount-ro,noatime,commit=60  0  1

# Swap disabled (original entry commented out)
#UUID=473ef631-...  none  swap  sw  0  0

# RAM-backed filesystems for logs and temporary files
tmpfs  /var/log  tmpfs  defaults,noatime,nosuid,nodev,noexec,mode=0755,size=100M  0  0
tmpfs  /var/tmp  tmpfs  defaults,noatime,nosuid,nodev,mode=1777,size=200M       0  0
```

The `size=` value sets a maximum capacity for each `tmpfs`; it does not reserve that amount of RAM at mount time. If a filesystem reaches its limit, writes can fail because there is no space left. The `nosuid`, `nodev`, and `noexec` options restrict set-user-ID behavior, device files, and executable files on the relevant mounts. The `mode` option sets the initial directory permissions. For `/var/tmp`, mode `1777` allows users to create files while the sticky bit restricts who can remove or rename another user's files.

I made four changes with the goal of reducing disk activity:

1. **`noatime` on the root filesystem.** Linux can record a file's last-access time when files are read. `noatime` disables those access-time updates, avoiding that source of writes.

2. **`commit=60` on the ext4 root filesystem.** Ext4 normally commits journal updates on a short interval. Setting `commit=60` lengthens that interval to 60 seconds, which can reduce journal activity. The tradeoff is that, after a sudden crash or power loss, recent changes may be lost. I used this machine as a lab system without important personal data.

3. **`/var/log` and `/var/tmp` on `tmpfs`.** Logs and temporary files can generate frequent small writes. With these directories mounted on `tmpfs`, their writes go to memory while the mounts are active. The configured limits are 100 MB for logs and 200 MB for temporary files.

   Tradeoffs:
   - Logs stored in `/var/log` disappear when the system reboots, including after a crash. Kernel messages may still be available through `dmesg`, depending on what remains in the kernel ring buffer.
   - The 100 MB log limit can be reached. I also limited journald's runtime storage with `RuntimeMaxUse=` in `/etc/systemd/journald.conf`.
   - `/var/tmp` is normally expected to preserve files across reboots, so placing it on `tmpfs` changes that behavior. This suited my disposable lab setup.

4. **Swap disabled.** Swap is disk space Linux can use when memory is under pressure. With swap disabled, the system cannot move memory pages to this HDD, which avoids swap-related disk traffic. The tradeoff is less protection against memory exhaustion: applications may be terminated by the out-of-memory handler if RAM runs out. This configuration is only appropriate when the memory use is monitored and the workload fits in RAM.

## Optimization 2: Docker and kind on `tmpfs`

Docker's `overlay2` driver stores image layers and container writable data as files. Pulling an image can create many files, and containers add writable data, logs, and metadata. In my kind cluster, etcd also generated frequent `fsync()` calls. This is a demanding pattern for an HDD: many small, scattered writes, each potentially requiring a seek. During these workloads, disk utilization reached 90–100% even though CPU and memory were available.

### Cold starts and the page cache

The Linux page cache uses available memory to keep recently accessed file data. When a file is first read, Linux usually reads it from storage and keeps cached data in RAM. A later read may be served from the page cache, avoiding another disk read. Writes and durability requests can still reach the disk, so the page cache does not eliminate all disk activity.

A cold start happens when the data a workload needs is not already cached. After a reboot, Docker's first startup and image access can require substantial disk reads. Later runs may feel faster because some data is in the page cache. This is one reason I compared disk activity across runs rather than assuming every start would behave the same way.

### Mounting `/var/lib/docker`

For the experiment, I mounted a 5 GB `tmpfs` at `/var/lib/docker`:

```sh
sudo mount -t tmpfs -o rw,nosuid,nodev,size=5G tmpfs /var/lib/docker
```

This provides Docker with RAM-backed storage for its data directory while the mount is active. It can reduce HDD activity, but the contents are volatile and disappear when the system reboots or the mount is removed. The 5 GB limit is a maximum, not a reservation; Docker writes can fail if the mount fills. Docker images and containers must also fit within the available memory budget.

Before mounting `tmpfs` over `/var/lib/docker` on an existing installation, Docker must be stopped, and its existing data must be handled deliberately. Mounting over a populated directory hides the underlying files while the mount is active. In this experiment, I started the Docker engine after mounting the filesystem.

The `findmnt` output below shows the relevant mounts:

```text
TARGET                                      SOURCE FSTYPE OPTIONS
/dev/shm                                    tmpfs  tmpfs  rw,nosuid,nodev,inode64
/run                                        tmpfs  tmpfs  rw,nosuid,nodev,noexec,relatime,size=813772k,mode=755,inode64
|-/run/lock                                 tmpfs  tmpfs  rw,nosuid,nodev,noexec,relatime,size=5120k,inode64
|-/run/user/1000                            tmpfs  tmpfs  rw,nosuid,nodev,relatime,size=813768k,nr_inodes=203442,mode=700,uid=1000,gid=1000,inode64
|-/run/credentials/systemd-journald.service tmpfs  tmpfs  ro,nosuid,nodev,noexec,relatime,nosymfollow,size=1024k,nr_inodes=1024,mode=700,inode64,noswap
`-/run/credentials/getty@tty1.service       tmpfs  tmpfs  ro,nosuid,nodev,noexec,relatime,nosymfollow,size=1024k,nr_inodes=1024,mode=700,inode64,noswap
/tmp                                        tmpfs  tmpfs  rw,nosuid,nodev,nr_inodes=1048576,inode64
/var/log                                   tmpfs  tmpfs  rw,nosuid,nodev,noexec,noatime,size=102400k,mode=755,inode64
/var/tmp                                   tmpfs  tmpfs  rw,nosuid,nodev,noatime,size=204800k,inode64
/var/lib/docker                            tmpfs  tmpfs  rw,nosuid,nodev,relatime,size=5242880k,inode64
```

The output confirms that `/var/log`, `/var/tmp`, and `/var/lib/docker` were mounted as `tmpfs`. I then checked filesystem use and memory:

```text
Filesystem      Size  Used Avail Use% Mounted on
udev            3.9G     0  3.9G   0% /dev
tmpfs           795M  9.1M  786M   2% /run
/dev/sda1       457G   96G  339G  22% /
tmpfs           3.9G  4.0K  3.9G   1% /dev/shm
tmpfs           3.9G   40K  3.9G   1% /tmp
tmpfs           5.0M  8.0K  5.0M   1% /run/lock
tmpfs           1.0M     0  1.0M   0% /run/credentials/systemd-journald.service
tmpfs           100M  1.6M   99M   2% /var/log
tmpfs           200M     0  200M   0% /var/tmp
tmpfs           1.0M     0  1.0M   0% /run/credentials/getty@tty1.service
tmpfs           795M  164K  795M   1% /run/user/1000
tmpfs           5.0G  160K  5.0G   1% /var/lib/docker
```

After starting Docker, I checked the Docker mount and memory again:

```text
Filesystem      Size  Used Avail Use% Mounted on
tmpfs           5.0G  160K  5.0G   1% /var/lib/docker
               total        used        free      shared  buff/cache   available
Mem:           7.8Gi       1.7Gi       1.2Gi        10Mi       5.1Gi       6.0Gi
Swap:             0B          0B          0B
```

The `buff/cache` figure shows memory Linux was using for buffers and cached data. It is not memory permanently reserved for the cache: Linux can reclaim much of it for applications when needed. The `available` figure is a better estimate of memory that can be used by new workloads without swapping.

## Observations

### `ttyplot` observations

In the following output graph the tool used is ttyplot where the graph shows the peak usage of the highbat which is the commit value we set in /etc/fstab where the filesystem writes any leftover data per 60 seconds based on the fstab configuration.Other Screenshot represents the smaller reads that are being happened.

### `iotop` observations

With Docker on the normal disk and the page cache warm, iostat showed five consecutive 2-second intervals with zero I/O, followed by a single burst of about 0.14 MB/s. iotop agreed: current reads were 0 B/s and writes about 174 KB/s. The writes that remain are small, batched flushes from the kernel and the ext4 journal, not Docker's startup storm.

### Screenshots

see screenshots below.. from the commandline tools of iostat,iotop and ttyplot disk utilities.
![commit operation every 60s](./assets/commitflag.png)

![ttyplot utility disk check](./assets/burstwrites.png)

![iotop I/O check](./assets/iotop.png)

### `iostat` output

```text
                                                                                                                                          

damu in ssh kali in kubernetes on git main [!?] 
> lsblk -f               
NAME   FSTYPE FSVER LABEL UUID                                 FSAVAIL FSUSE% MOUNTPOINTS
sda                                                                           
├─sda1 ext4   1.0         15dece7e-ad26-422d-9402-3bd2a57561c0  336.3G    21% /
├─sda2                                                                        
└─sda5 swap   1           473ef631-1c11-4455-9c62-a085b81f955e                
sr0                                                                           
                                                                                                                                          

damu in ssh kali in kubernetes on git main [!?] 
> iostat -d -m /dev/sda 2
Linux 6.11.2-amd64 (kali) 	16/12/26 	_x86_64_	(7 CPU)

Device             tps    MB_read/s    MB_wrtn/s    MB_dscd/s    MB_read    MB_wrtn    MB_dscd
sda               6.02         0.06         0.15         0.00       2236       5422          0


Device             tps    MB_read/s    MB_wrtn/s    MB_dscd/s    MB_read    MB_wrtn    MB_dscd
sda               0.00         0.00         0.00         0.00          0          0          0


Device             tps    MB_read/s    MB_wrtn/s    MB_dscd/s    MB_read    MB_wrtn    MB_dscd
sda               0.00         0.00         0.00         0.00          0          0          0


Device             tps    MB_read/s    MB_wrtn/s    MB_dscd/s    MB_read    MB_wrtn    MB_dscd
sda               0.00         0.00         0.00         0.00          0          0          0

^C
> 
```
In the `iostat` output above, the first block reports the average since boot (`6.02` tps, `2236` MB read, `5422` MB written). The next three 2-second intervals show zero disk activity (`0.00` tps, `0.00 MB/s`), reflecting how quiet `/dev/sda` stayed with the `tmpfs`, `noatime`, and `commit=60` changes in effect.

## The Unknown Imposter: `updatedb.plocate` Eating Disk I/O on Boot

`updatedb.plocate` is the background indexing job for the `plocate` command, which maintains a searchable database of file paths across the system. It scans the drive's directories—skipping excluded paths such as `/proc`, `/sys`, and `/tmp` configured in `/etc/updatedb.conf`—and writes the updated filename index to `/var/lib/plocate/plocate.db`.

In the `ps aux` output below, `updatedb.plocate` (PID `1127`) shows up at `09:13` using `9.6%` CPU, roughly `180 MB` of RAM, and sitting in the **`DNsl`** state—a strong clue that it is actively driving disk activity and waiting on storage I/O:

```text
root         921  0.0  0.0      0     0 ?        S    09:11   0:00 [psimon]
root         922  0.0  0.0      0     0 ?        I    09:11   0:00 [kworker/1:3]
damu         923  0.0  0.0  21616  3564 ?        S    09:11   0:00 (sd-pam)
damu         941  0.0  0.1 109544 13704 ?        S<sl 09:11   0:00 /usr/bin/pipewire
damu         942  0.0  0.0  84728  5368 ?        Ssl  09:11   0:00 /usr/bin/pipewire -c filter-chain.conf
damu         943  0.3  0.0  10888  7000 tty1     Ss   09:11   0:00 -zsh
damu         944  0.4  0.4 643936 33992 ?        S<sl 09:11   0:00 /usr/bin/wireplumber
damu         945  0.0  0.0  98608  7932 ?        S<sl 09:11   0:00 /usr/bin/pipewire-pulse
damu         947  0.0  0.0   7528  4744 ?        Ss   09:11   0:00 /usr/bin/dbus-daemon --session --address=systemd: --nofork --nopidfile --systemd-activation --syslog-only
rtkit        957  0.0  0.0  21628  3092 ?        SNsl 09:11   0:00 /usr/libexec/rtkit-daemon
polkitd      961  0.1  0.1 383280 10980 ?        Ssl  09:11   0:00 /usr/lib/polkit-1/polkitd --no-debug --log-level=err
root        1127  9.6  2.2 192752 180940 ?       DNsl 09:13   0:08 /usr/sbin/updatedb.plocate
damu        1263  0.0  0.0   9568  4488 tty1     R+   09:14   0:00 ps aux
damu        1264  0.0  0.0   5592  1900 tty1     S+   09:14   0:00 tee ps.log
```

During this scan, disk utilization spiked to peak levels.

> **Reference log:** [View the full `ps` log file](./logs/hdd-tmpfsarticle/ps.log)

Checking the active `systemd` timers confirmed what triggered it. `plocate-updatedb.timer` had last fired at `09:13:11 IST`—matching the `ps aux` start time—and was already scheduled for another run the next day (alongside several other periodic maintenance jobs such as `chkrootkit`, `man-db`, `apt-daily`, and `e2scrub_all`):

```text
NEXT                            LEFT LAST                              PASSED UNIT                         ACTIVATES
Wed 2026-12-23 13:39:00 IST 3min 36s Wed 2026-12-23 13:09:11 IST    26min ago phpsessionclean.timer        phpsessionclean.service
Wed 2026-12-23 13:40:29 IST     5min Wed 2026-12-23 12:42:11 IST    53min ago fwupd-refresh.timer          fwupd-refresh.service
Thu 2026-12-24 00:00:00 IST      10h -                                      - atop-rotate.timer            atop-rotate.service
Thu 2026-12-24 00:00:00 IST      10h Wed 2026-12-23 09:09:18 IST 4h 26min ago chkrootkit.timer             chkrootkit.service
Thu 2026-12-24 00:00:00 IST      10h Wed 2026-12-23 09:09:18 IST 4h 26min ago dpkg-db-backup.timer         dpkg-db-backup.service
Thu 2026-12-24 00:00:00 IST      10h Wed 2026-12-23 09:09:18 IST 4h 26min ago exim4-base.timer             exim4-base.service
Thu 2026-12-24 00:13:05 IST      10h -                                      - lynis.timer                  lynis.service
Thu 2026-12-24 00:31:48 IST      10h Wed 2026-12-23 09:13:11 IST 4h 22min ago plocate-updatedb.timer       plocate-updatedb.service
Thu 2026-12-24 00:37:16 IST      11h Wed 2026-12-23 09:35:01 IST  4h 0min ago logrotate.timer              logrotate.service
Thu 2026-12-24 01:24:53 IST      11h Wed 2026-12-23 10:09:31 IST 3h 25min ago man-db.timer                 man-db.service
Thu 2026-12-24 02:19:25 IST      12h Wed 2026-12-23 10:43:52 IST 2h 51min ago apt-daily.timer              apt-daily.service
Thu 2026-12-24 09:23:50 IST      19h Wed 2026-12-23 09:23:50 IST 4h 11min ago systemd-tmpfiles-clean.timer systemd-tmpfiles-clean.service
Sat 2026-12-26 12:06:17 IST   2 days Wed 2026-12-23 12:13:11 IST 1h 22min ago geoipupdate.timer            geoipupdate.service
Sun 2026-12-27 03:10:22 IST   3 days Mon 2026-12-21 10:57:08 IST            - e2scrub_all.timer            e2scrub_all.service
Mon 2026-12-28 01:14:37 IST   4 days Mon 2026-12-21 11:38:47 IST            - fstrim.timer                 fstrim.service

15 timers listed.
```

To stop the active scan right away, I terminated the process with `sudo kill 1127`, which exited as soon as its current I/O call returned. To prevent `systemd` from triggering it automatically on future boots, I checked the timer state and then stopped and disabled it:

```bash
# Check the timer schedule and current status
systemctl list-timers --all plocate-updatedb.timer --no-pager
systemctl is-enabled plocate-updatedb.timer
systemctl is-active plocate-updatedb.timer

# Stop and disable the timer (and stop any active service run)
sudo systemctl disable --now plocate-updatedb.timer
sudo systemctl stop plocate-updatedb.service
```
Disabling this timer is optional, I turned it off to keep the HDD idle and responsive, accepting that `plocate`'s filename index will no longer update automatically unless I run `sudo updatedb.plocate` manually.
## What is `inotify`?

### The idea

Programs often need to know when a file or folder changes—for example, when a config file is edited, a new file lands in a directory, or a log is rotated. The slow way is polling, where the program checks the file every second or so. That wastes CPU, and on an HDD it can mean a stream of small metadata reads.

`inotify` (inode notify) is a Linux kernel feature that avoids this. A program tells the Linux kernel, "Watch this file or folder and tell me when something happens," and then sleeps. When a change occurs, the kernel sends the program an event. Nothing is checked until something actually changes.

### How it works

1. A program creates an `inotify` instance (a handle to the kernel's notification system) with `inotify_init`.
2. It adds watches to that instance with `inotify_add_watch`. Each watch names one file or directory and the events of interest, such as `IN_CREATE`, `IN_MODIFY`, `IN_DELETE`, or `IN_MOVED_TO`.
3. It reads events from the instance's file descriptor and blocks until one arrives.

### Who uses it

Many programs you run already depend on it: file managers, editors and IDEs (VS Code watches your project folders), `systemd`, log tools, and the Go `fsnotify` library, which wraps `inotify`. In a Kubernetes node, `kubelet` watches pod manifests and the files behind mounted ConfigMaps and Secrets, while `containerd` and other components watch their own directories.

### Why limits exist

Each instance and watch uses unswappable kernel memory, so Linux caps them per user (per UID). Three settings control these limits:

| Setting | What it limits |
| :--- | :--- |
| `fs.inotify.max_user_watches` | Maximum number of files or directories a user can watch across all instances |
| `fs.inotify.max_user_instances` | Maximum number of `inotify` instances a user can open |
| `fs.inotify.max_queued_events` | Maximum number of unread events queued per instance before events are dropped |

### Why it matters for `kind`

A `kind` node is a Docker container, but containers share the host kernel, so every node counts against the same per-user limits on the VM. A multi-node cluster stacks the watchers of several `kubelet` and `containerd` processes on top of each other and can exhaust the defaults. The result is errors such as `too many open files` or `failed to create fsnotify watcher`, even though `ulimit -n` is fine and you have not run out of real file descriptors.

### Checking current usage and limits

First, see how much is in use right now across all processes:

```text
damu in ssh kali in kubernetes on git main [!?>] 
> # inotify instances open across all processes
sudo find /proc/*/fd -lname 'anon_inode:inotify' 2>/dev/null | wc -l

# watches in use, summed across all processes
sudo grep -c '^inotify' /proc/*/fdinfo/* 2>/dev/null | awk -F: '{s+=$2} END{print s}'
[sudo] password for damu: 
25
1980
```

These counts are system-wide, while the limits are enforced per user (per UID). Inside `kind` nodes, `kubelet` and `containerd` typically run as `root`, while editor tools run under your regular user account (`damu`), so the `root` share is what matters for `kind`.

Next, check the current limits. These are the raised limits I configured earlier for my Docker and `kind` cluster work (this command reads the active values rather than setting them):

```text
damu in ssh kali in kubernetes on git main [!?>] 
> sysctl fs.inotify.max_user_watches fs.inotify.max_user_instances fs.inotify.max_queued_events
fs.inotify.max_user_watches = 524288
fs.inotify.max_user_instances = 1024
fs.inotify.max_queued_events = 32768
```

At 25 instances and 1,980 watches, usage sits at about 2.4% of the instance limit and well under 1% (~0.4%) of the watch limit, leaving plenty of headroom.

## Breaking the Ceiling: Triggering the Linux OOM Killer on `tmpfs`

Moving `/var/lib/docker` onto `tmpfs` eliminates mechanical disk bottlenecks, but it trades disk latency for a harder constraint: **finite RAM**. On an `8 GB` (~`7.8 GiB` usable) machine with swap disabled (`Swap: 0B`), the `size=5G` mount option acts as a guardrail. If containers write too much data to `overlay2`, writes fail cleanly with `ENOSPC` (`No space left on device`) before the host runs out of memory.

To verify what happens when that guardrail is removed—and to observe how the Linux kernel handles RAM exhaustion under Docker—I ran a controlled OOM (Out-Of-Memory) test.

### Why `tmpfs` Changes the Failure Mode

Normally, when a Linux host runs low on RAM, the kernel reclaims clean file-backed page cache by dropping pages that can be re-read from disk. `tmpfs` does not work that way:

- Files written into `/var/lib/docker` live in RAM as **`shmem`** pages.
- Because there is no backing disk for `tmpfs` and `Swap: 0B` is configured, those pages **cannot be evicted or swapped out**.
- Every gigabyte written into a container's writable layer permanently reduces the RAM available to running processes until the container or image layer is deleted.

### Lifting the Guardrail and Running the Test

To force a real host-level OOM event instead of hitting `ENOSPC` at `5 GB`, I temporarily raised the `/var/lib/docker` `tmpfs` cap to `9G` (exceeding physical RAM) via a live remount:

```bash
sudo mount -o remount,size=9G /var/lib/docker
df -h /var/lib/docker
```

In a second terminal pane, I started logging memory pressure every two seconds with `vmstat` directly to `/dev/sda1` so the trace would survive if the shell froze:

```bash
vmstat -t -w 2 | tee ./logs/hdd-tmpfsarticle/oom-vmstat1.log
```

Next, I launched an unconstrained `python:3-alpine` container designed to consume memory from two directions at once: first writing `3 GB` into its `overlay2` filesystem (locking `3 GB` of non-reclaimable `shmem` in `tmpfs`), and then allocating `256 MB` of active process memory every second until the kernel intervened:

```bash
docker run --name oom-test python:3-alpine python3 -u -c '
import time
with open("/fill.bin", "wb") as f:
    for _ in range(3072):
        f.write(b"a" * 1024 * 1024)
a = []
for i in range(1, 33):
    a.append(b"x" * (256 * 1024 * 1024))
    print(f"{i * 256} MB")
    time.sleep(1)
'
```

### Observing the Kill

In `vmstat`, both phases show up clearly. From `14:00:47` to `14:01:04`, `cache` climbs from `2.6 GB` to `3.7 GB` as `/fill.bin` writes into `tmpfs`. From `14:01:04` to `14:01:41`, `cache` stays pinned around `3.7 GB` while `free` RAM drops all the way to `96,176 KB` (~`94 MB`) with swap (`si`/`so`) flat at `0`. One second after the kill (`14:01:43`), `free` jumps straight back to `4,290,292 KB` (~`4.1 GiB`), yet `cache` remains stuck near `3.58 GB`:

```text
   1    0            0      5209232         6220      2617680    0    0     0     0  448  262   0   9  91   0   0   0 2026-12-23 14:00:47
   2    0            0      5039268         6220      2787592    0    0     0     0  548  324   0  10  90   0   0   0 2026-12-23 14:00:49
   1    0            0      4868288         6220      2958696    0    0     0     0  454  273   0   8  91   0   0   0 2026-12-23 14:00:51
   2    0            0      4727768         6220      3099488    0    0     0     0  445  262   0   9  91   0   0   0 2026-12-23 14:00:53
   1    0            0      4607224         6220      3220192    0    0     0     0  575  404   0   8  91   0   0   0 2026-12-23 14:00:55
   1    0            0      4466696         6220      3361772    0    0     0     0  332  206   0   7  93   0   0   0 2026-12-23 14:00:57
   4    0            0      4302376         6220      3525132    0    0    60     0  504  332   0   8  90   2   0   0 2026-12-23 14:01:00
   3    0            0      4160824         6220      3667348    0    0     0     0  338  220   0   7  93   0   0   0 2026-12-23 14:01:02
--procs-- -----------------------memory---------------------- ---swap-- -----io---- -system-- ----------cpu---------- -----timestamp-----
   r    b         swpd         free         buff        cache   si   so    bi    bo   in   cs  us  sy  id  wa  st  gu                 IST
   5    0            0      3972504         6220      3695768    0    0     0     0  448  176   0   9  91   0   0   0 2026-12-23 14:01:04
   7    0            0      3873948         6220      3695772    0    0     0     0  180   88   0   2  98   0   0   0 2026-12-23 14:01:06
   1    0            0      3824796         6220      3695772    0    0     0     0  290  163   0   3  97   0   0   0 2026-12-23 14:01:09
   0    0            0      3607204         6220      3695772    0    0     0     0  285  242   0   2  98   0   0   0 2026-12-23 14:01:11
   0    0            0      3338940         6224      3695772    0    0     2     0  370  215   0   3  94   2   0   0 2026-12-23 14:01:13
   1    0            0      3066092         6228      3700928    0    0  2610     0  579  418   0   3  94   3   0   0 2026-12-23 14:01:15
   0    0            0      2803692         6228      3701008    0    0     0     0  311  209   0   1  99   0   0   0 2026-12-23 14:01:18
   5    0            0      2526864         6228      3705684    0    0  2328     4  845  763   0   5  91   3   0   0 2026-12-23 14:01:20
   0    0            0      2251360         6228      3705700    0    0     0     0  805  920   0   5  95   0   0   0 2026-12-23 14:01:22
   0    0            0      1723956         6228      3705700    0    0     0     0  819  816   1   5  95   0   0   0 2026-12-23 14:01:24
   0    0            0      1197000         6228      3705704    0    0     0     0 1336 1602   1   6  94   0   0   0 2026-12-23 14:01:26
   3    0            0       934352         6228      3705704    0    0     0     0  187   84   0   1  99   0   0   0 2026-12-23 14:01:29
   1    0            0       671200         6228      3705704    0    0     0     0  329  355   0   1  99   0   0   0 2026-12-23 14:01:31
   4    0            0       532468         6228      3705704    0    0     0     0  429  474   0   5  95   0   0   0 2026-12-23 14:01:33
   1    0            0       354368         6228      3705704    0    0     0     0  520  226   0   6  94   0   0   0 2026-12-23 14:01:35
   2    0            0       149568         6228      3705704    0    0     0     0  699  217   0   9  90   0   0   0 2026-12-23 14:01:38
   3    2            0        96176          608      3648824    0    0     2    20  291  139   0   3  97   0   0   0 2026-12-23 14:01:41
   2    1            0      4290292          336      3578040    0    0  6318     2  729  750   0  10  75  14   0   0 2026-12-23 14:01:43
   1    1            0      4262488          396      3587008    0    0  8508    10 1407 1317   1   6  80  13   0   0 2026-12-23 14:01:45
   0    2            0      4261480          488      3593160    0    0  3126     0 1084  772   1   2  55  42   0   0 2026-12-23 14:01:47
```

> **Reference log:** [View the full `vmstat` memory ramp](./logs/hdd-tmpfsarticle/oom-vmstat1.log)

At `14:01:42`, once reclaimable caches were exhausted and the kernel could no longer satisfy page allocations, the OOM killer fired. Extracting the event from `dmesg` confirmed the exact task scores and kill line:

```bash
sudo dmesg -T --color=never | sed -n '/invoked oom-killer:/,/Killed process/p' > ./logs/hdd-tmpfsarticle/oom-dmesg.log
```

```text
[Wed Dec 23 14:01:42 2026] [   4491]     0  4491    79548     1601      416     1185         0   139264        0             0 upowerd
[Wed Dec 23 14:01:42 2026] [   5545]     0  5545     1821      817      147      670         0    57344        0             0 login
[Wed Dec 23 14:01:42 2026] [   5549]  1000  5549     3626     1830      885      945         0    81920        0             0 zsh
[Wed Dec 23 14:01:42 2026] [   6133]     0  6133     2770      848      256      592         0    61440        0          -900 sshd
[Wed Dec 23 14:01:42 2026] [   6888]     0  6888     4238     1178      401      777         0    73728        0             0 sshd-session
[Wed Dec 23 14:01:42 2026] [   6896]  1000  6896     4303     1066      459      607         0    77824        0             0 sshd-session
[Wed Dec 23 14:01:42 2026] [   6897]  1000  6897     3558     1419      715      704         0    61440        0             0 zsh
[Wed Dec 23 14:01:42 2026] [   7504]  1000  7504     5956     2315     1652      663         0    81920        0             0 tmux: client
[Wed Dec 23 14:01:42 2026] [   7506]  1000  7506     5958     2479     1678      801         0    73728        0             0 tmux: server
[Wed Dec 23 14:01:42 2026] [   7507]  1000  7507     3610     2028      785     1243         0    69632        0             0 zsh
[Wed Dec 23 14:01:42 2026] [   7569]  1000  7569     2723     1617      626      991         0    65536        0             0 zsh
[Wed Dec 23 14:01:42 2026] [   7974]     0  7974   504620     7655     3259     4396         0   335872        0          -999 containerd
[Wed Dec 23 14:01:42 2026] [   7988]     0  7988   589392    16583    10540     6043         0   507904        0          -500 dockerd
[Wed Dec 23 14:01:42 2026] [   9612]  1000  9612     2031      822       64      758         0    57344        0             0 vmstat
[Wed Dec 23 14:01:42 2026] [   9613]  1000  9613     1398      470        0      470         0    49152        0             0 tee
[Wed Dec 23 14:01:42 2026] [   9656]  1000  9656   461687     7548     2547     5001         0   274432        0             0 docker
[Wed Dec 23 14:01:42 2026] [   9698]     0  9698   477760     1821     1402      419         0   245760        0          -998 containerd-shim
[Wed Dec 23 14:01:42 2026] [   9717]     0  9717  1051368  1050503  1049376        0      1127  8527872        0             0 python3
[Wed Dec 23 14:01:42 2026] oom-kill:constraint=CONSTRAINT_NONE,nodemask=(null),cpuset=docker-6c6b65e6daf513f73ec94df12367bbefc73584bda60298f3ff43b360fe96a6c3.scope,mems_allowed=0,global_oom,task_memcg=/system.slice/docker-6c6b65e6daf513f73ec94df12367bbefc73584bda60298f3ff43b360fe96a6c3.scope,task=python3,pid=9717,uid=0
[Wed Dec 23 14:01:42 2026] Out of memory: Killed process 9717 (python3) total-vm:4205472kB, anon-rss:4197504kB, file-rss:0kB, shmem-rss:4508kB, UID:0 pgtables:8328kB oom_score_adj:0
```

> **Reference log:** [View the full kernel OOM trace](./logs/hdd-tmpfsarticle/oom-dmesg.log)

### What Happened Under the Hood

Four concrete details stand out in the logs:

1. **The container died, not the Docker stack:** The `dmesg` task table shows negative `oom_score_adj` values shielding core services—`containerd` (`-999`), `containerd-shim` (`-998`), `sshd` (`-900`), and `dockerd` (`-500`). Meanwhile, `python3` (PID `9717`) sat at `oom_score_adj: 0` holding `4,197,504 kB` (~`4.0 GiB`) of anonymous RSS, making it the clear target for `SIGKILL`.
2. **Host-level `global_oom`, not a container limit:** The `oom-kill:` line explicitly reports `constraint=CONSTRAINT_NONE` and `global_oom`. Because the container had no `--memory` cgroup cap, the kill came from the host kernel itself (producing `ExitCode=137`, while `docker inspect` can still show `OOMKilled=false` since no cgroup limit tripped).
3. **`tmpfs` stayed allocated after the kill:** Terminating `python3` immediately returned ~`4.1 GiB` to `free` at `14:01:43`, matching its `anon-rss`. However, `cache` stayed pinned around `3.58 GB` (`3,578,040 KB`) because the `3 GB` `/fill.bin` file remained inside the stopped container's `overlay2` layer on `tmpfs` until the container was removed.
4. **Brief disk read spike during recovery:** Right after the kill (`14:01:43`–`14:01:47`), `vmstat` shows block reads (`bi`) jumping to `6318`–`8508` and I/O wait (`wa`) spiking to `42%` as the system faulted evicted clean executable pages back in from `/dev/sda1`.

### Recovery and Takeaway

Removing the dead container released the remaining `3 GB` of `shmem` back to the host, and remounting `/var/lib/docker` back to `5G` restored the memory boundary:

```bash
docker rm -f oom-test
sudo mount -o remount,size=5G /var/lib/docker
df -h /var/lib/docker && free -h
```

The experiment highlights why an explicit `size=` cap is essential whenever `tmpfs` backs a heavy directory like `/var/lib/docker` on a swapless machine. Leaving `tmpfs` uncapped turns runaway image pulls or container writes into a host-wide OOM event, whereas a `5G` ceiling isolates the failure to Docker with a predictable `ENOSPC` error while leaving headroom for the kernel and shell.

## Results

With `noatime`, `commit=60`, and `tmpfs` mounts handling `/var/log`, `/var/tmp`, and `/var/lib/docker` (capped at `5G`), steady-state disk activity on `/dev/sda` dropped to `0.00` tps and `0.00 MB/s`, turning an older mechanical HDD with `8 GB` of RAM and `Swap: 0B` into a responsive lab for Docker and `kind`. Disabling `plocate-updatedb.timer` eliminated surprise boot-time spikes from `updatedb.plocate`, while raising `inotify` limits (`524288` watches, `1024` instances, `32768` events) prevented file-watch `ENOSPC` errors across container workloads. Temporarily lifting Docker's `tmpfs` cap to `9G` also verified the host's memory boundary by triggering a `global_oom` kill on the runaway container, showing why the `5G` cap is essential on a swapless machine. In reality, the HDD's role has completely shifted: instead of grinding through constant random container writes and background scans, `/dev/sda` now sits mostly idle as cold persistent storage—only waking up at boot, when loading uncached binaries, or when I explicitly write files and logs to disk. The tradeoff is losing `/var/log` and Docker state on reboot, which is a fair exchange for cutting disk wear and keeping a spinning drive quiet and fast enough for daily container and Kubernetes labs.

## Conclusion

I set out to understand what was loading an old HDD during Docker and `kind` work, change the things that were cheap to change, and record the evidence. This is what I found.

### What I changed and what the evidence showed

| Change | Evidence | Trade-off |
|---|---|---|
| `noatime`, `commit=60`, swap disabled | With Docker on the normal disk and a warm page cache, `iostat` showed zero I/O in most 2-second intervals, and `iotop` showed about 174 KB/s of current writes. The remaining writes were small batched flushes from the kernel and the ext4 journal. | Up to about 60 seconds of recent writes can be lost after a crash. With no swap, memory exhaustion ends in an OOM kill instead of a slowdown. |
| `/var/log` and `/var/tmp` on tmpfs | The mounts are confirmed in the `findmnt` and `df` output. | Logs and temporary files disappear on reboot, and the size caps (100 MB and 200 MB) can fill. |
| `/var/lib/docker` on a 5 GB tmpfs | During the 3 GB write in my OOM test, `vmstat` showed block writes (`bo`) at 0 and I/O wait near 0, so those writes never reached the disk. | Everything in it is lost on reboot, and it uses RAM that cannot be reclaimed. |
| Disabling `plocate-updatedb.timer` | `ps` showed `updatedb.plocate` (PID 1127) in the `DNsl` state at about 9.6% CPU shortly after boot, and the timer list matched its start time. | `plocate`'s index no longer updates automatically. |
| Raising the `inotify` limits | At 25 instances and 1,980 watches, usage was about 2.4% of the instance limit and 0.4% of the watch limit. | Each watch uses a small amount of unswappable kernel memory. |

### What the OOM test showed

To see how the kernel handles memory exhaustion with Docker's data directory on tmpfs, I raised the tmpfs cap to 9 GB and ran a container that first wrote 3 GB into its writable layer and then kept allocating memory.

- `vmstat` showed free memory falling to about 94 MB with no swap activity, then the kernel killed the container's `python3` process.
- The `dmesg` report shows `constraint=CONSTRAINT_NONE` and `global_oom`, so this was a host-level kill and not a container memory limit. The process had about 4.0 GiB of anonymous memory.
- `containerd` (-999), `containerd-shim` (-998), `sshd` (-900), and `dockerd` (-500) had negative `oom_score_adj` values, while the victim was at 0.
- Killing the process returned about 4.1 GiB to `free`, but `cache` stayed near 3.6 GB. The 3 GB file was still in the stopped container's layer on tmpfs, and tmpfs pages are not file cache that the kernel can drop. They stayed until I removed the container.
- Right after the kill, I/O wait rose to 42% while evicted executable pages were read back from the disk.

The test shows that tmpfs data counts as memory that cannot be reclaimed, so a large Docker directory on tmpfs competes directly with process memory. The size cap should be chosen with the machine's other memory needs in mind. A 5 GB cap on a 7.8 GiB machine leaves about 2.8 GB for everything else, so a cap lowers the risk and doesn't remove it.

### When this approach makes sense

- A disposable lab machine where images can be pulled again and nothing in the containers matters after a reboot.
- Short, I/O-heavy sessions such as Kubernetes practice, where the working set fits comfortably in RAM.

It is a poor fit for persistent volumes, databases you care about, or machines with little RAM. For a machine you rely on, a cheap SSD is the better fix.

### Limitations

- **Virtual machine.** All measurements come from a VirtualBox guest (7 vCPUs, 7.8 GiB RAM, a 500 GB virtual disk). They show I/O from the guest's point of view, and the host may cache part of the disk file, so they don't describe the physical drive's mechanics.
- **No controlled before-and-after comparison.** I did not run the same workload with Docker on the HDD and on tmpfs under identical cache conditions, so this article does not claim a speedup or a specific reduction in utilization from tmpfs.
- **One OOM test.** The result shows the mechanism, and I haven't tested other workloads or cap sizes.
- **Warm-cache observations.** The idle-disk captures were taken with a warm page cache and the background jobs I found already disabled.
