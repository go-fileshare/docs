---
title: "Running in LXC"
weight: 40
description: "Sharing a ZFS dataset over NFS from fileshare inside an LXC container: what works, the NFS client mount, ownership and idmap, and the limits."
tags: [operations, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**Written from a code review, not from a run**

None of this has been run in a container, and CI does not test fileshare in
LXC. It comes from reading the code of fileshare and of
[go-filesystems/nfs](https://github.com/go-filesystems/nfs) against the manual
pages `lxc.container.conf(5)`, `user_namespaces(7)` and `zfs-zone(8)`. Items
marked **expected** are inferences, not observations.
{{< /callout >}}

## What works

| Configuration | Verdict |
|---|---|
| Unprivileged container, ZFS dataset **bind-mounted** from the host, a plain `directory` share | Works. |
| Privileged container, the same bind mount | Works. There is no uid shifting, and the isolation is weaker. |
| Dataset **delegated** into the container, with the [zfs provisioner]({{< relref "/administration/volumes.md" >}}) running inside | Not tested, and probably blocked in an unprivileged container. Run the provisioner on the host instead (below). |

## Why a bind-mounted directory needs nothing special

- NFS is served in userspace by go-filesystems/nfs, on port 2049. That is above
  1024, so no capability is needed.
- MOUNT and NFS share port 2049. There is **no rpcbind and no port 111**, and
  no NLM (network lock manager).
- Serving a plain directory uses no xattrs, ACLs, inotify, `mknod` or
  `O_DIRECT`. fileshare itself uses no seccomp, `unshare` or `chroot`.
- NFS file handles are derived from the path, not from the inode, so a bind
  mount is fine.
- [`--isolate`]({{< relref "/operations/isolation.md" >}}) is a plain fork and
  exec that passes the listener to the child.

## The client mount

There is no portmapper and no lock manager, so the client names the port and
turns locking off:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## Ownership: the one requirement

Every NFS operation runs as the **single uid** of `fileshare serve`: the uid a
client sends in its AUTH_SYS credential is ignored. Per-person identity exists
over SFTP and WebDAV only.

In an unprivileged container, files owned by a host uid that the container does
not map appear as `65534`, and writes fail with `EACCES`. There are two fixes:

- on the host, `chown -R` the dataset to `100000 + <the service's uid in the
  container>`; or
- pass the owning uid straight through with `lxc.idmap`.

An example that passes uid and gid 1000 through and shifts everything else by
100000, in the container's configuration:

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

The host also needs `root:1000:1` in `/etc/subuid` and in `/etc/subgid`. Run
`fileshare serve` in the container as a non-root user that owns the tree. The
refusal to run as root applies to [provisioned volumes]({{< relref "/administration/volumes.md" >}})
only, not to a directory share.

## Provisioner: keep it on the host

The provisioner opens `/dev/zfs`, creates datasets with a `refquota`, and calls
`mount(2)` directly. Inside a user namespace that needs the dataset to be
delegated (`zoned=on` and `zfs zone`, see `zfs-zone(8)`), and the manual says a
quota property cannot be changed from within a user namespace.

The recommendation is therefore to run `fileshare provisioner` on the host and
only `fileshare serve` in the container, with the volumes bind-mounted in. The
`client_uid` of the provisioner is then the **host-side** uid of the container's
service user (for the example above with a shift of 100000, `101000`). That is
**expected**, because `SO_PEERCRED` translates uids across namespaces; it has not
been checked.

## NFS performance: parallelism

This applies to NFS in any deployment, not only in LXC.

**Client side.** On Linux, ask for several TCP connections and 1 MiB transfers:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N` opens N TCP connections to the server (Linux allows at most 16).
1 MiB is the server's maximum READ size and also the Linux default `rsize` and
`wsize`. fileshare's own test harness compares `nconnect=1`, `4` and `8`; run it
with:

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**Server side.** The NFS library's defaults are: up to 32 calls in flight per
connection, 128 across the whole server, and 1024 connections. 128 / 32 = 4, so
four connections already fill the server-wide budget. `nconnect` beyond 4 helps
only while other clients are idle, and several clients each mounting with
`nconnect=8` share the same 128 calls.

**Which shares run calls in parallel.** Host directory shares are exported with
concurrent path operations, so READs and WRITEs overlap. Disk-image shares (the
ext4, btrfs and other drivers) are serialised by a lock, see
[one image, one lock]({{< relref "/operations/locking.md" >}}), so parallelism does
not help them.

**Not configurable today.** fileshare exposes no setting for these server limits.

## Current limits

- NFS clients see every file as owned by uid and gid 0, whoever owns it.
- A `chown` from a client fails with `EPERM`.
- The provisioner inside a user namespace is untested.
