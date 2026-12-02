---
title: "在 LXC 中运行"
weight: 40
description: "在 LXC 容器内通过 fileshare 以 NFS 共享 ZFS 数据集:哪些配置可行、NFS 客户端挂载、属主与 idmap,以及当前限制。"
tags: [运维, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**依据代码审查撰写,而非实际运行**

以下内容均未在容器中运行过,CI 也不在 LXC 中测试 fileshare。它来自对 fileshare 与
[go-filesystems/nfs](https://github.com/go-filesystems/nfs) 代码的阅读,并对照了手册页
`lxc.container.conf(5)`、`user_namespaces(7)` 和 `zfs-zone(8)`。标为**预期**的条目是推断,
不是观察结果。
{{< /callout >}}

## 哪些配置可行 {#what-works}

| 配置 | 结论 |
|---|---|
| 非特权容器,从宿主机**绑定挂载** ZFS 数据集,普通的 `directory` 共享 | 可行。 |
| 特权容器,同样的绑定挂载 | 可行。没有 uid 偏移,隔离较弱。 |
| 将数据集**委派**给容器,并在其中运行 [zfs 配置器]({{< relref "/administration/volumes.md" >}}) | 未测试,在非特权容器中很可能被阻止。请改在宿主机上运行配置器(见下文)。 |

## 为什么绑定挂载的目录不需要特殊处理 {#why-a-bind-mounted-directory-needs-nothing-special}

- NFS 由 go-filesystems/nfs 在用户空间的 2049 端口提供服务。该端口高于 1024,因此不需要
  任何 capability。
- MOUNT 与 NFS 共用 2049 端口。**没有 rpcbind,也没有 111 端口**,也没有 NLM(网络锁管理器)。
- 提供普通目录不使用 xattr、ACL、inotify、`mknod` 或 `O_DIRECT`。fileshare 本身也不使用
  seccomp、`unshare` 或 `chroot`。
- NFS 文件句柄由路径而不是 inode 派生,因此绑定挂载没有问题。
- [`--isolate`]({{< relref "/operations/isolation.md" >}}) 只是一次普通的 fork 与 exec,
  把监听套接字传给子进程。

## 客户端挂载 {#the-client-mount}

没有 portmapper,也没有锁管理器,因此客户端要指明端口并关闭锁:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## 属主:唯一的要求 {#ownership-the-one-requirement}

每个 NFS 操作都以 `fileshare serve` 的**唯一 uid** 运行:客户端在 AUTH_SYS 凭据中发送的
uid 会被忽略。按人区分的身份只存在于 SFTP 和 WebDAV。

在非特权容器中,属于容器未映射的宿主机 uid 的文件会显示为 `65534`,写入会以 `EACCES`
失败。有两种解决办法:

- 在宿主机上把数据集 `chown -R` 为 `100000 + <服务在容器内的 uid>`;或
- 用 `lxc.idmap` 把属主 uid 直接穿透过去。

下面的示例穿透 uid 和 gid 1000,其余全部偏移 100000,写在容器的配置中:

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

宿主机还需要在 `/etc/subuid` 和 `/etc/subgid` 中加入 `root:1000:1`。请在容器内以拥有该目录树的
非 root 用户运行 `fileshare serve`。拒绝以 root 运行的规则只适用于
[已配置的卷]({{< relref "/administration/volumes.md" >}}),不适用于目录共享。

## 配置器:放在宿主机上 {#provisioner-keep-it-on-the-host}

配置器会打开 `/dev/zfs`,创建带 `refquota` 的数据集,并直接调用 `mount(2)`。在用户命名空间内,
这要求数据集已被委派(`zoned=on` 和 `zfs zone`,见 `zfs-zone(8)`),而手册指出配额属性不能在
用户命名空间内修改。

因此建议在宿主机上运行 `fileshare provisioner`,只在容器内运行 `fileshare serve`,并把卷以绑定
挂载的方式放进去。此时配置器的 `client_uid` 是容器服务用户在**宿主机侧**的 uid(上例偏移
100000 时为 `101000`)。这是**预期**行为,因为 `SO_PEERCRED` 会跨命名空间转换 uid;但尚未验证。

## NFS 性能:并行 {#nfs-performance-parallelism}

这适用于任何部署中的 NFS,不限于 LXC。

**客户端。** 在 Linux 上,请求多个 TCP 连接和 1 MiB 的传输块:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N` 会向服务器打开 N 个 TCP 连接(Linux 最多允许 16 个)。1 MiB 是服务器的 READ
最大值,也是 Linux 默认的 `rsize` 和 `wsize`。fileshare 自带的测试工具会比较 `nconnect=1`、
`4` 和 `8`,运行方式如下:

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**服务器端。** NFS 库的默认值是:每个连接最多 32 个在途调用,整个服务器 128 个,连接数 1024。
128 / 32 = 4,所以四个连接就已用满全服务器的额度。超过 4 的 `nconnect` 只在其他客户端空闲时
才有帮助,多个使用 `nconnect=8` 的客户端会共享同样的 128 个调用。

**哪些共享会并行执行调用。** 宿主机的目录共享以并发路径操作方式导出,因此 READ 和 WRITE
可以重叠。磁盘映像共享(ext4、btrfs 等驱动)由一把锁串行化,见
[一个映像,一把锁]({{< relref "/operations/locking.md" >}});并行对它们没有帮助。

**目前不可配置。** fileshare 没有为这些服务器端上限提供任何设置。

## 当前限制 {#current-limits}

- NFS 客户端看到的每个文件都属于 uid 和 gid 0,无论实际属主是谁。
- 客户端发起的 `chown` 会以 `EPERM` 失败。
- 用户命名空间内的配置器未经测试。
