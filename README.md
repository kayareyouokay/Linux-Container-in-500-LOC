# contained

A minimal Linux container runtime in ~500 lines of C.

`contained` creates isolated process environments using the same kernel primitives that power Docker and LXC — namespaces, capabilities, seccomp, cgroups, and pivot_root — without the abstraction layers.

## Architecture

```
┌──────────────────────────────────────────────────────┐
│  clone(2)                                            │
│  CLONE_NEWNS | NEWCGROUP | NEWPID | NEWIPC |         │
│  NEWNET | NEWUTS                                     │
├──────────────────────────────────────────────────────┤
│  Capabilities    bounding + inheritable sets dropped │
│                  via prctl / libcap                   │
├──────────────────────────────────────────────────────┤
│  Seccomp         allowlist default,                  │
│                  SCMP_ACT_ERRNO(EPERM) for           │
│                  dangerous syscalls                   │
├──────────────────────────────────────────────────────┤
│  Cgroups v1      memory / cpu / pids / blkio         │
│                  under /sys/fs/cgroup/               │
├──────────────────────────────────────────────────────┤
│  Mounts          MS_PRIVATE → bind mount →           │
│                  pivot_root(2) → umount old root     │
├──────────────────────────────────────────────────────┤
│  rlimit          RLIMIT_NOFILE hard-capped after     │
│                  CAP_SYS_RESOURCE is dropped         │
└──────────────────────────────────────────────────────┘
```

## Build

Requires `gcc`, `libcap-dev`, and `libseccomp-dev`:

```bash
gcc -Wall -Werror -lcap -lseccomp contained.c -o contained
```

Tested on Linux 4.x–6.x, x86\_64.

## Usage

```bash
sudo ./contained -u 0 -m /path/to/rootfs -c /bin/sh
```

| Flag | Description |
|------|-------------|
| `-u <uid>` | UID to map inside the container |
| `-m <dir>` | Root filesystem to pivot into |
| `-c <cmd> [args...]` | Command to execute (must be last) |

### Preparing a rootfs

Any minimal Linux root filesystem works. For example, with Alpine:

```bash
mkdir -p rootfs
curl -sL https://dl-cdn.alpinelinux.org/alpine/v3.19/releases/x86_64/alpine-minirootfs-3.19.1-x86_64.tar.gz \
  | tar xz -C rootfs
```

## Security Model

The container is hardened against known escape vectors:

| Capability / Syscall | Action | Rationale |
|---|---|---|
| `CAP_DAC_READ_SEARCH` | Dropped | Prevents `open_by_handle_at` (shocker escape) |
| `CAP_MKNOD` | Dropped | Prevents block device recreation → host disk access |
| `CAP_FSETID` | Dropped | Prevents setuid bit surviving file writes |
| `chmod` with `S_ISUID`/`S_ISGID` | Blocked (seccomp) | Prevents setuid/setgid bit injection |
| `TIOCSTI` ioctl | Blocked (seccomp) | Prevents terminal command injection |
| `CLONE_NEWUSER` via unshare/clone | Blocked (seccomp) | Prevents nested user namespace escalation |
| `keyctl` / `add_key` / `request_key` | Blocked (seccomp) | Kernel keyring is not namespaced |
| `ptrace` | Blocked (seccomp, kernels < 4.8) | Seccomp bypass on older kernels |
| `userfaultfd` | Blocked (seccomp) | Kernel exploit primitive |
| `perf_event_open` | Blocked (seccomp) | kASLR bypass |

User namespace UID/GID mapping is written by the parent process after the child signals readiness, ensuring the mapping is established before the child proceeds.

## Code Conventions

- **C11** (`_GNU_SOURCE` defined)
- No dynamic allocation after startup (except the clone stack — `malloc` once, `free` at exit)
- Error paths: `fprintf(stderr, …%m)`, `goto cleanup` / `goto error`
- Struct literals with designated initializers for cgroup config
- All fd variables zero-initialized; close-and-zero pattern on cleanup
- No global mutable state except the `cgrp_control` array
- Explicit casts over implicit integer promotions

## License

[GPLv3](https://www.gnu.org/licenses/gpl-3.0.en.html)
