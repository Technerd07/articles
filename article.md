# Giving a Rescued 10-Year-Old HDD a Second Life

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



## Results and next steps

In my tests, moving Docker's working directory to `tmpfs` reduced HDD activity substantially during Docker and kind workloads. The drive still had occasional background activity, so the result was close to idle rather than literally zero activity. The tradeoff is that Docker data on `tmpfs` is temporary and consumes memory, so this approach works best for a lab machine where images can be downloaded again and the workload fits in RAM.

### Measurements to add

- Add disk utilization graphs for a cold start with `/var/lib/docker` on the HDD and with it on `tmpfs`.
- Record the commands and workload used for each measurement so the comparison is repeatable.
- Add the final result graphs and a short summary of the observed change.
