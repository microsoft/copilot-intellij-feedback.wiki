## Resolving the ENOSPC File Watcher Error on Linux

When a workspace is large, Linux's inotify watch limit can be exhausted, producing an `ENOSPC` error. Increase the limit as follows.

### Step 1: Check the current limit

```bash
cat /proc/sys/fs/inotify/max_user_watches
```

### Step 2: Increase the limit persistently

Append the new value to /etc/sysctl.conf (or create a file under /etc/sysctl.d/, e.g. /etc/sysctl.d/99-inotify.conf):

```
fs.inotify.max_user_watches=524288
```

### Step 3: Apply the new value

```bash
sudo sysctl --system
```

Memory Consideration

524288 is the maximum supported. Each watch consumes ~1,080 bytes, so full utilization costs roughly 540 MiB of kernel memory. On memory-constrained systems, choose a lower value.