---
title: "localshare"
weight: 20
description: "通过环回 SMB 提供磁盘映像或已解锁的容器，每个共享使用全新账户，并无对话框地挂载。"
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
在文件管理器中显示磁盘映像或已解锁的加密容器：它在环回接口上通过 SMB
提供，每个共享使用全新账户，并通过
[automount]({{< relref "/libraries/automount.md" >}}) 无对话框地挂载。它是
theca 的 `share` 包中的通用部分。本页依据其
[README](https://github.com/go-fileshare/localshare/blob/main/README.md)
编写；若有出入，以仓库为准。

```go
s, err := localshare.ServeDevice(ctx, dev, localshare.Options{ // dev is a volume.Borrowed
    Mount:      true,
    Every:      time.Second, // commit tick; no Commit = dev.Sync
    Credential: func(c localshare.Credential) error { return nil },
})
if err != nil { /* nothing is left running */ }
defer s.Stop()
fmt.Println(s.URL(), s.MountPath())
```

- **所有权。** `ServeDevice` 从不关闭设备（`volume.Borrowed` 没有
  `Close`），非 exFAT 会以 `ErrNoFilesystem` 拒绝。`Serve` 拥有传入的文件系统。
- **有序停止。** `Stop` 先卸载（30 秒），再关闭 SMB 服务器，最后关闭文件系统。
- **凭据。** 每个共享一个随机账户和 24 字节随机密码。密码是 `[]byte`，只通过
  `Credential` 接收器传出，仅以 NT 哈希交给服务器，并在 `Serve` 返回时清零。
  没有密码访问器。
- **策略。** 始终要求签名；使用 `Network` 时还要求加密。没有 `Network`
  时只服务环回地址（`CheckAddr`）。
- **显示。** `s.Reveal()` 在文件管理器中打开挂载点（未挂载或 `Stop` 之后返回
  `ErrNotMounted`）。`s.RevealPassword(func(pw []byte) { ... })` 为“显示密码”
  按钮把密码的副本交给回调，回调返回时立即清零；共享自身的副本在 `Stop` 时清零，
  此后不再调用回调。

在 Mac 上同时提供并挂载三个 exFAT 映像，每个约 0.8 秒出现在 `/Volumes`
（负载较高的机器上的数值，不是基准测试）。
