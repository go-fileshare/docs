---
title: "状态"
weight: 60
description: "本文档描述的是哪个 fileshare 版本，每个版本新增了什么，哪些已经用真实客户端验证，以及哪些尚未实现。"
tags: [状态, 发布]
---

本文档描述的是 **fileshare v0.37.0**。

{{< callout type="info" >}}
**用 `govulncheck -mode binary` 检查发布二进制文件**

从 v0.31.2 起，发布二进制文件使用 `-ldflags "-w"` 而不是 `-s -w` 构建：DWARF 调试信息被去掉，符号表予以保留。`govulncheck` 会读取这张表，因此对下载的二进制文件，它只报告实际链接进来的包的漏洞：

```sh
govulncheck -mode binary ./fileshare
```

对于去掉符号的二进制文件，`govulncheck` 会退回到模块级别，并且还会报告未链接的包的漏洞（例如 GO-2026-5932，`golang.org/x/crypto/openpgp`）。二进制文件会大 7% 到 10%；功能没有变化。
{{< /callout >}}

{{< callout type="warning" >}}
**安全：请使用 v0.31.1，而不是 v0.31.0**

在 Go 1.27.2 下，`govulncheck` 报告 GO-2026-6809 在 fileshare 中可被触及：`crypto/x509` 的 `Certificate.Verify` 未拒绝已知被攻破的中间证书。该问题已在 Go 1.26.10 和 1.27.3 中修复。**v0.31.0 的发布二进制文件用较旧版本的 Go 构建，受到影响。** v0.31.1 使用 Go 1.27.3 构建，其 `go` 指令为 1.27.3，因此 `go install` 会自行切换到已修复的工具链；它的发布二进制文件在 `go version -m` 中显示 `go1.27.3`。三个界面以同样方式重新构建（portal v0.3.2、console v0.3.5、explorer v0.3.2）：只有工具链改变，行为没有变化。
{{< /callout >}}

## 每个版本新增了什么 {#what-each-release-added}

| | |
|---|---|
| v0.7.0 | 通过 NFS 提供受限共享，使用 [`kerberos` 块]({{< relref "/protocols/nfs.md#the-refusal-that-used-to-be-permanent" >}}) |
| v0.8.0 | 基于 gRPC 的[管理 API]({{< relref "/administration/_index.md" >}})；[目录共享]({{< relref "/configuration/shares.md#a-directory-not-only-an-image" >}})；[`/healthz`、`/readyz`、`/metrics`]({{< relref "/administration/health.md" >}}) |
| v0.9.0 | 用于 WebDAV、S3 和 NFS 的 [TLS]({{< relref "/security/tls.md" >}})，证书来自文件或 ACME；**拒绝明文下带密码的 WebDAV** |
| v0.10.0 | [重新读取目录服务]({{< relref "/administration/reload.md" >}})：`reload = "5m"`、`SIGHUP`、`ReloadDirectory` |
| v0.11.0 | [针对身份提供方所担保人员的 SFTP]({{< relref "/protocols/sftp.md#people-the-identity-provider-vouches-for" >}})：其 SSH CA，以及 opkssh |
| v0.12.0 | 撤销：针对提供方 SSH 证书的 [KRL]({{< relref "/security/revocation-lists.md" >}})，针对[基于证书的 NFS 身份]({{< relref "/security/nfs-certificates.md" >}})的 CRL |
| v0.13.0 | [共享信号]({{< relref "/security/shared-signals.md" >}})：CAEP `session-revoked` 会使提供方此前签发的一切在所有协议上失效 |
| v0.14.0 | 安全审查的修复：[协议能够承载的共享名称]({{< relref "/administration/_index.md#what-it-will-and-will-not-touch" >}})、任何共享都不得包含配置或其机密、启动时再次检查 `source_roots`、SSF 的 `max_age` ≥ 1m 且 `retain` ≥ 169h |
| v0.15.0 | [来自 `ssh_krl_url` 的 KRL 必须带有签名和日期]({{< relref "/security/revocation-lists.md#signed-and-dated-from-ssh_krl_url" >}}) |
| v0.16.0 | 撤销列表[绝不倒退]({{< relref "/security/revocation-lists.md#never-backwards-across-a-restart-too" >}})，重启之后也一样，借助 `ssh_krl_state_file` / `crl_state_file`；信任锚和列表文件不得位于共享之内 |
| v0.16.1 | 要求 Go 1.26.6：1.26.4 中有九个可触及的标准库安全公告 |
| v0.16.2 | [NFS CRL 的签名在解析之前检查]({{< relref "/security/nfs-certificates.md#revocation-the-crl" >}}) |
| v0.16.3 | [不再用未经验证的电子邮件来命名任何人]({{< relref "/protocols/webdav.md#a-token-over-the-one-protocol-that-can-carry-one" >}}) |
| v0.16.4 | 仅测试 |
| v0.16.5 | 仅测试（[#36](https://github.com/go-fileshare/fileshare/issues/36)：某个测试把传输错误当成了成功） |
| v0.16.6 | NFS 的拒绝信息指出两条出路：`kerberos` 块，或 [`identity = "certificate"`]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.16.7 | go-authn/oidc v0.2.2：RSA 密钥的大小按位数计算。此前，用零字节填充的 1024 位密钥可以通过 WebDAV 令牌或 opkssh PK Token 的验证 |
| v0.17.0 | 一次安全审计的修复：一个共享不得包含另一个共享；访问文件（`authorized_keys_file`、`dsn_file` 等）不得位于共享之内；WebDAV 绝不会因为目录读取返回空而变成匿名；S3 遵守 `protocols`；30 秒内未通过身份验证的连接会被关闭；opkssh 会话在 `opkssh_max_age` 时结束；被撤销的会话保持被撤销并被关闭 |
| v0.17.1 | go-authn/oidc v0.2.4（重定向到 http 后不再接受密钥集）、servercert v0.3.0（ACME 缓存路径按 sshd 的 StrictModes 方式检查）、krl v0.5.0、revocation v0.3.0 |
| v0.17.2 | go-filesystems/s3 v0.3.0：S3 不再向未通过身份验证的调用方透露哪些访问密钥存在；预签名 URL 可用，最长有效一周，并在其自身日期之前被拒绝 |
| v0.18.0 | CI 固定使用 Go 1.27.1，而不是 `stable` |
| v0.18.1 | 当 `oidc` 块没有 `domains` 时，`fileshare check` 会发出警告：[提供方的裸名称会触及同名的本地账户]({{< relref "/configuration/identity.md" >}}) |
| v0.19.0 | go-authn/directory v0.11.0：`users "ldap"` 块会拒绝[向另一台机器发起的明文绑定]({{< relref "/configuration/identity.md" >}})；密码以摘要形式比较，且耗时恒定 |
| v0.20.0 | [`local_names`]({{< relref "/configuration/identity.md" >}})：只有 `oidc` 块明确说明时，提供方的名称才是本地名称（安全审计 F4） |
| v0.21.0 | [卷]({{< relref "/administration/volumes.md" >}})：特权的 `fileshare provisioner` 创建 ZFS 数据集、btrfs 子卷和 XFS/ext4 项目配额目录，管理 API 由它们提供共享；已满的目录共享在所有协议上给出同一个答案；管理套接字的 `allowed_uids` |
| v0.21.1 | [已满的共享]({{< relref "/administration/volumes.md#a-full-share" >}})在 SMB（`STATUS_DISK_FULL`）和 NFS（`NFS3ERR_NOSPC` / `NFS3ERR_DQUOT`）上会如实说明 |
| v0.22.0 | [`ssh_domains`]({{< relref "/protocols/sftp.md#certificates-meant-for-this-host-the-domain-grant" >}})：只有当 SSH 证书的域授权（`ssh-domain-grant@core.aai.geant.org`，EuroHPC SSH CA 配置）指明本主机时才会被接受，并以拒绝为默认；`ssh_accept_ungranted` 可放行没有授权的证书 |
| v0.22.1 | go-filesystems/sftp v0.5.1：[绑定到某个地址]({{< relref "/protocols/sftp.md#a-certificate-pinned-to-an-address" >}})的证书（`source-address`）在 `ssh_domains` 下，以及对提供方和 OpenPubkey 证书，都可从该地址被接受；此前它会在所有地址被拒绝 |
| v0.22.2 | 仅测试和文档：`source-address` 在 `ssh_domains` 下、对 OpenPubkey 证书，分别从 `::1` 和第二个 IPv4 地址（`127.0.0.2`）进行了测试；在 Linux 上，设置 `FILESHARE_REQUIRE_JUDGE` 时，缺少裁判会导致失败而不是跳过 |
| v0.23.0 | 通过 NFS、SMB 和 WebDAV，[btrfs 卷]({{< relref "/administration/volumes.md#the-size-a-client-sees" >}})显示其配额的大小（go-filesystems/nfs v0.7.0、smb v0.5.0、webdav v0.3.0 在每次查询时报告大小）；此前 btrfs 显示整个文件系统。共享来自管理 API 的服务器，在提供 NFS 且尚无共享时，启动时不再停止 |
| v0.24.0 | 更快的读取：目录或卷共享的 WebDAV GET 在纯 HTTP（不含 TLS）下通过 `sendfile(2)` 发送，NFS 以 1 MiB 读写（rtmax/wtmax），SMB 客户端每次请求可读取超过 64 KiB（`CAP_LARGE_MTU`）。在 CI 运行器上，256 MiB 的文件：WebDAV 6.6 GB/s，SMB 0.84，NFS 1.47（单个客户端） |
| v0.24.1 | 安全：空闲的 NFS 连接不再保留其最大调用所需的 3 MiB（24 个空闲连接曾占用 59 MiB）；SMB 帧头不再使服务器在字节到达之前就分配其声明的 8 MiB；SMB 请求不能再用一个信用额度换取 4 GiB（go-filesystems/nfs v0.8.1、smb v0.6.1 和 v0.6.2） |
| v0.25.0 | SFTP 应答 `limits@openssh.com`，因此 OpenSSH 的 `sftp` 每次最多读取 255 KiB（+25%）；一个会话最多持有 1024 个打开的句柄（go-filesystems/sftp v0.6.0） |
| v0.26.0 | 在每个具备此能力的协议上实现服务器端复制：WebDAV 的 `COPY`、SFTP 的 `copy-data`（OpenSSH 的 `sftp cp`）和 SMB 的 COPYCHUNK（资源管理器、Linux 的 `copy_file_range`）都在服务器上完成，通过主机文件之间的 `copy_file_range(2)`：在 btrfs 和 XFS 上是 reflink，在 CI 中实测 8 MiB 的复制占用 0 字节。安全：WebDAV 的 `COPY` 和每个 S3 `GET`/`HEAD` 不再把整个文件读入内存；S3 可流式传输任意大小的对象。更正：v0.24.0 的 WebDAV `GET` sendfile 仅发生在只读共享上，在可写共享上被一层包装隐藏了；自 v0.26.0 起两者都会发生 |
| v0.27.0 | ACME：证书**在启动时**申请，而不是在第一次连接时，失败后 1 分钟重试，间隔加倍直至 1 小时，同时服务器继续提供服务；**不发送 SNI** 的客户端（通过 IP 地址连接）会得到第一个域名的证书，而不是握手失败（go-authn/servercert v0.5.0）。[HARICA]({{< relref "/security/tls.md#harica-gant-tcs-which-account-and-caa" >}})：只有 Enterprise **Admin**（OV）账户可以无需质询签发，并且 CAA 必须允许 `harica.gr` |
| v0.28.0 | 管理 API 也[通过 HTTPS 为 OIDC 令牌]({{< relref "/administration/_index.md#over-https-for-oidc-tokens" >}})提供服务：Connect、gRPC-Web 和 gRPC 共用一个监听器，每个服务器一个受众，调用方按颁发者的主体或组指明，这是通向 Web 和原生界面的第一步 |
| v0.28.1 | 安全：使用 Go 1.27.2 和 golang.org/x/net v0.60.0 构建，修复了 GO-2026-6617（可能使服务器崩溃的 HTTP/2 HPACK 竞争）、GO-2026-6613、-6612、-6611、-6610 和 -6603。基于 HTTPS 的管理 API 使用 HTTP/2。`go install` 现在要求 Go 1.27.2，并会自动切换到它 |
| v0.29.1 | [重新加载]({{< relref "/administration/reload.md" >}})把目录服务中被清空的组视同被删除的组：它不授予任何权限，重新加载的说明会写明 `group @x has no members: it grants nothing`（go-authn/directory v0.12.0，它能区分空组与不存在的组） |
| v0.29.2 | **NetBSD（amd64）和 arm64 上 OpenBSD 的二进制文件**：fileshare 无法在 NetBSD 上构建，因为它经由 memguard 和 OpenPubkey 获得的 awnumar/memcall v0.1.2 使用了 `MADV_DONTDUMP`，而 NetBSD 没有这个标志。memguard v0.23.0 和 memcall v0.4.0 已在上游修复。现在每个发布平台都会在每个拉取请求上交叉构建。自 v0.29.1 起，每个发布版本都在其[发布页面](https://github.com/go-fileshare/fileshare/releases)提供各平台的静态二进制文件，附带 `SHA256SUMS` 和来源证明 |
| v0.29.0 | WebDAV：[对根目录的 `PROPFIND` 会列出各共享]({{< relref "/protocols/webdav.md#the-root-and-uploads-in-pieces" >}})（207；Depth infinity 为 403，写入为 405），因此文件管理器可以挂载整个服务器；上传可以分块进行，每个 `Content-Range` 追加到上一块结束的位置（go-filesystems/webdav v0.6.0），这正是[文件资源管理器]({{< relref "/administration/_index.md" >}})所需要的 |
| v0.30.0 | go-authn/directory v0.14.0：[`users "ldap"` 块]({{< relref "/configuration/identity.md" >}})默认读取 go-authn/authnd v0.11.0 所发布的内容：人员 `(\|(objectClass=posixAccount)(objectClass=account)(objectClass=uidObject))`，组 `(\|(objectClass=posixGroup)(objectClass=groupOfNames))`，`member` 的 DN 仅当它是人员搜索所返回的某人的 DN 时才计入。⛔ 面对机构自己的目录服务，默认会读取更多条目；显式设置的 `user_filter` 或 `group_filter` 不变 |
| v0.31.0 | [以每个人的身份提供目录服务]({{< relref "/configuration/as-each-person.md" >}})：`identity = "system"` 和 `identity` 块；以 root 启动的 `fileshare serve` 为每个人和每个共享启动一个工作进程，以其 uid、gid 和组运行，并以 `service_user` 提供各协议服务。仅限 SFTP 和 WebDAV；uid 0、低于 `min_uid` 的 uid 以及 `deny_uids` 会被拒绝 |
| v0.31.1 | 安全：使用 Go 1.27.3 构建，修复了 GO-2026-6809（`crypto/x509`：`Certificate.Verify` 未拒绝已知被攻破的中间证书），`govulncheck` 报告其可被触及。`go install` 现在要求 Go 1.27.3，并会自行切换。依赖更新 |
| v0.31.2 | 发布二进制文件使用 `-w` 而不是 `-s -w` 构建：保留符号表，因此对下载的二进制文件运行 `govulncheck -mode binary` 的结果是精确的。二进制文件会大 7% 到 10%。功能没有变化 |
| v0.32.0 | [可在 `GOOS=wasip1 GOARCH=wasm` 上构建并提供服务](../operations/build-tags/#as-a-webassembly-container-wasip1)，作为 go-wasmcontainers 引擎中的 WebAssembly 容器：WebDAV 通过 WasmEdge 套接字扩展 (`stealthrocket/net/wasip1`) 监听。构建标签为 `nosql,noopenpubkey`（完整，gzip 后 11.5 MB）或仅 WebDAV 的标签集（gzip 后 6.5 MB）；CI 同时构建两者。wasip1 上不处理信号：由宿主结束该模块 |
| v0.34.0 | 安全，来自一次审计：通过 SFTP 打开无随机访问驱动（hfsplus、ntfs、xfs、apfs、btrfs、zfs、ufs）上的文件不再读取任何内容；同一文件的句柄共享一份在最后一个关闭时释放的快照；超过 64 MiB（或快照总量超过 512 MiB）的文件会被拒绝，而此前每个句柄都持有整份副本（8 MiB 文件上 64 个句柄：原先分配 537 MB，现为 8.4 MB）；go-filesystems/nfs v0.10.0（对此类文件超过 64 MiB 的 READ 返回 `NFS3ERR_IO`，部分 `SETATTR` 所有者不再把另一个 id 置为 0）。门户 v0.4.0 在登出时对其 Cookie 的所有副本结束会话（“管理”页的“登出”） |
| v0.36.0 | 此前没有随机访问的 7 个驱动（hfsplus、ntfs、xfs、apfs、btrfs、zfs、ufs）现在按范围读取：SFTP 打开或 NFS READ 只读取其窗口所涉及的区段（空洞为零），因此 v0.34.0 拒绝的超过 64 MiB 的文件现在可以读取（在 72 MiB 文件的 66 MiB 处做 READ，分配量由 75 至 538 MB 降为 0 至 5.5 MB）；go-filesystems/nfs v0.11.1。64 MiB 的限制仍作为没有范围读取的驱动的安全网 |
| v0.37.0 | go-filesystems/ntfs v0.4.1：真实 NTFS 卷的压缩（LZNT1）流也按单元读取，而不是首次读取时整体解码；一次读取的分配量以其窗口为界 |
| v0.38.0 | NFS runs path operations concurrently for directory shares; go-filesystems/sftp v0.11.0, go-filesystems/nfs v0.12.0 |
| v0.39.0 | each file's real times are served (go-filesystems/interface v0.6.0 `TimesReader`) |
| v0.40.0 | tests for the SSH bridge, the KRL by id, key and authority, and certificate validity; dependency updates |
| v0.41.0 | go-filesystems/smb v0.10.0: an SMB client's set-times are applied |
| v0.42.0 | smb's `UnstorableTimes` is exposed as `unstorable_times` on a share |
| v0.43.0 | FAT and exFAT image shares store a client's set-times; go-filesystems/fat32 v0.13.0, exfat v0.6.0, hfsplus v0.8.0 |
| v0.44.0 | writable HFS+ image shares are opened for writing (go-filesystems/hfsplus v0.9.0) |
| v0.45.0 | an image the OS has mounted is served read-only |
| v0.45.1 | HFS+ images are not written unless a share opts in: `hfsplus_writable_max` defaults to `0` |
| v0.46.0 | go-filesystems/hfsplus v0.11.0: HFS+ is written in place through the share's own descriptor, and the opt-in stays; a reload reopens an HFS+ image when its opt-in changes whether it is written |
| v0.47.0 | go-filesystems/hfsplus v0.12.0 and the per-share option `hfsplus_durability` (`strict`, the default, `mounted` or `lazy`), which applies only to writable HFS+ image shares; an unknown value is refused at config load; a reload applies a changed level once the new share list is served |
| v0.48.0 | a client's flush reaches the medium: SMB FLUSH (go-filesystems/smb v0.11.0), NFS COMMIT and WRITEs asking for DATA_SYNC or FILE_SYNC (go-filesystems/nfs v0.14.0), and SFTP `fsync@openssh.com` (go-filesystems/sftp v0.13.0) sync the volume behind the share. A sync that failed keeps failing until the image is reopened. WebDAV and S3 have no flush request |
| v0.48.1 | a failed Sync on a positional file handle (fat32, exfat, ext4) is latched on the image: every later Sync on that image returns the error until the share is reopened, so a client is never told its data is durable after an error |
| v0.49.0 | an SFTP `fsync@openssh.com` syncs only the share that holds the handle's file (go-filesystems/sftp v0.15.0), where it used to sync every share the user may write; a failed volume fails only fsyncs of its own files. The `go` directive is now 1.27.4 (GO-2026-6859 in `net/http`) |
| v0.49.1 | the `hfsplus_durability` level is set before a reload is served, and a refused reload leaves the level as it was; a failed level change is logged with its consequence (the share accepts no write until reopened) |
| v0.49.2 | the reasons given for HFS+ writing staying opt-in now match what was measured: a durable small write is about 2.5 times slower than macOS's own driver at the default level and 1.6 times at `hfsplus_durability = "mounted"` (go-filesystems/hfsplus v0.12.2) |
| v0.50.0 | SMB is served with Kerberos from the `kerberos` block, and `ntlm = false` is accepted; the keytab must be a regular file with the owner and mode the README states, and the identity comes from the ticket; S3: STS `AssumeRoleWithWebIdentity` and temporary credentials |
| v0.50.1 | kerberos: a user needs no credential here, and a name may hold an `@` |
| v0.51.0 | SMB 3.1.1 is served over QUIC; a nightly workflow fuzzes every target; the tests that import pkg/sftp stay out of the wasip1 test build |
| v0.52.0 | SMB signing and encryption can be required of every client (`require_signing`, `require_encryption`) |
| v0.52.1 | the peer is read through go-authn/peercred |
| v0.52.2 | the image lock wrapper comes from go-filesystems/lockedfs |
| v0.52.3 | go-filesystems/exfat v0.9.0 |
| v0.53.0 | LXC containers and NFS parallelism are documented; the isolated child keeps its serve block; WebDAV Basic guesses are throttled; the admin OIDC requires `at+jwt` tokens |
| v0.53.1 | the README states the throttle trade-offs exactly; no-place waiters are bounded per name and the pad cap is stated exactly; the CI tools are read from `tools/` side modules |
| v0.54.0 | NFS moves to go-filesystems/nfs v0.19.0: one HandleState per process, and an export identity per share |
| v0.54.1 | nfs refuses to export a share whose export identity was never drawn; `cli_test` never hands cobra a nil argument list |

{{< callout type="warning" >}}
**升级到 v0.21.0**

**已满的目录共享**的应答方式不同。`EDQUOT`（配额）和
`ENOSPC` 现在是同一个错误，即“no space left on device (the share is full)”，
适用于每个目录共享，而不仅仅是卷：原先对 WebDAV 是
`500`、对 NFS 是 `NFS3ERR_IO` 的 `EDQUOT`，现在是 `507` 和 `NFS3ERR_NOSPC`，而 SFTP 的文本
就是那句话，不带路径。SMB 仍然应答拒绝访问。参见
[已满的共享]({{< relref "/administration/volumes.md#a-full-share" >}})。
{{< /callout >}}

{{< callout type="warning" >}}
**升级到 v0.20.0**

提供方的 `alice` 不再获得本地 `alice` 的共享。提供方的名称
就是其本地名称的站点，需要在 `oidc` 块中添加 `local_names = true`
（并设置 `domains`）；服务器会为每个因缺少它而被拒绝的名称记录
相应的日志行。
{{< /callout >}}

{{< callout type="warning" >}}
**升级到 v0.19.0**

指向另一台机器上 `ldap://` 且没有
`start_tls = true` 的 `users "ldap"` 块**不再能够启动**：请使用 `ldaps://`，或 StartTLS。
{{< /callout >}}

{{< callout type="warning" >}}
**升级到 v0.17.0**

一个共享位于另一个共享之内、两个共享使用同一来源，
或者访问文件（`authorized_keys_file`、`dsn_file`、`bind_password_file`、
`ssf` 的 `ca_file`）位于共享之内的配置**不再能够启动**；错误信息会指明
共享和路径。
{{< /callout >}}

{{< callout type="warning" >}}
**升级到 v0.9.0 之后的版本**

在其他机器可以访问的地址上，不使用 TLS 提供 WebDAV 且有人需要身份验证的配置
**不再能够启动**。请添加 `tls = true`
和 `tls` 块，或在终结 TLS 的代理之后使用 `plaintext = true`。参见
[TLS]({{< relref "/security/tls.md#webdav-is-not-served-in-the-clear" >}})。
{{< /callout >}}

## 已验证 {#verified}

以下是让本项目未编写的客户端实际做到的事情，而不是
关于代码的断言。

- **macOS** 通过 SMB 挂载共享，同时 `curl` 通过 WebDAV 向同一个映像写入，
  并读回 WebDAV 所写的内容。Bob 通过 WebDAV 向其只能读取的共享写入会得到
  `403`；错误的密码得到 `401`。
- **go-smb2**（本项目未编写的客户端）在 CI 的 `-race` 下，
  通过 SMB 驱动二十个并发读取，同时有二十个通过 WebDAV 进行。
- 访问规则是**通过每个协议**检查的，而不仅仅是在
  配置中：alice 可以写入而 bob 不能，SMB 和 WebDAV 都是如此，
  而 NFS 根本不提供该共享。
- SFTP 证书已对照 **OpenSSH 自己的客户端**验证，当其证书被移开后，
  该客户端同样会拒绝这把密钥。
- 基于证书的 NFS 身份已在 go-filesystems/nfs 的 CI 中用**真实 Linux 客户端**
  （内核 6.17，ktls-utils 0.9）实测，[明文的 `MNT` 和 `tlshd` 的陷阱]({{< relref "/security/nfs-certificates.md#measured-with-a-real-linux-client" >}})
  就是这样发现的。
- KRL 未签名形式是一项实测：OpenSSH 9.6 和 10.3 读取已签名的
  KRL 时会跳过签名（go-authn/krl，对两者均已测试）。
- **go-authn/bridge 的互操作通道**（[#12](https://github.com/go-authn/bridge/pull/12)、
  [#17](https://github.com/go-authn/bridge/pull/17)）针对真实的 bridge 评判 fileshare v0.13.0：
  KRL、基于 NFS 的 CRL、通过共享信号撤销的 WebDAV 令牌、按作用域停用的 IdP，
  以及基于共享信号的 opkssh。

## 尚未实现 {#not-yet}

**通过 S3 写入。** `PUT` 和 `DELETE` 返回 403。库可以写入，但
某人只能读取的共享必须在与 SFTP 相同的位置拒绝，而这一点
尚未接入。拒绝胜过写了一半的对象。

**带 `admin` 或 `metrics` 块的 `--isolate`。** 会被拒绝：没有任何单一
进程可供 API 变更应用。参见
[每个协议一个进程]({{< relref "/operations/isolation.md#not-with-an-admin-or-a-metrics-block-yet" >}})。

**在共享的 Linux NFS 客户端上，凭证书区分每个用户。** Linux
客户端把证书附加到挂载上，因此该挂载的每个用户都是
证书所指明的那个人。这是客户端的属性，那里的答案是
`sec=krb5`。参见[它无法承诺什么]({{< relref "/security/nfs-certificates.md#what-it-cannot-promise" >}})。

[S3 本身]({{< relref "/protocols/s3.md" >}})已经发布：共享就是存储桶，通过
SFTP 使用的同一棵每用户目录树提供。

## 实测，并如实陈述为实测 {#measured-and-stated-as-measured}

这些文档中属于保险或测量、而不是对缺陷的复现的说法，
在源码中也是这样写的：

- 在 `-race` 下，八个 goroutine 通过未包装的 fat32 驱动写入，
  目前不会产生竞争。[共享锁]({{< relref "/operations/locking.md" >}})是对契约的保险，
  `go-filesystems/interface` 对并发的基于路径的调用不作任何保证，而不是
  对已观察到的故障的修复。
- [构建标签的大小]({{< relref "/operations/build-tags.md" >}})是经过测量的，包括
  `hashicorp/go-plugin` 自身带来的 13.2 MB，这正是决定不采用
  插件框架的依据，也包括管理 API 引入 gRPC 之后的 11.7 MB，
  这正是 `nogrpc` 存在的原因。
- 曾经设计过自己的组标签证书扩展，并对照 Go 的 X.509 解析器进行了**测量**，
  该解析器拒绝了整个证书；因此组改为以
  [tag URI]({{< relref "/security/nfs-certificates.md#what-the-certificate-carries" >}})
  传递。
