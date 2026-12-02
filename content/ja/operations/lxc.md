---
title: "LXC での実行"
weight: 40
description: "LXC コンテナー内の fileshare から ZFS データセットを NFS で共有する方法:動作する構成、NFS クライアントのマウント、所有者と idmap、制限事項。"
tags: [運用, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**実行ではなく、コードレビューに基づいて書かれています**

ここに書かれたことは、コンテナー内で実行されたものではなく、CI も LXC での
fileshare をテストしていません。fileshare と
[go-filesystems/nfs](https://github.com/go-filesystems/nfs) のコードを、
マニュアルページ `lxc.container.conf(5)`、`user_namespaces(7)`、`zfs-zone(8)` と
照らして読んだ結果です。**想定**と記した項目は推論であり、観測ではありません。
{{< /callout >}}

## 動作する構成 {#what-works}

| 構成 | 判定 |
|---|---|
| 特権なしコンテナー、ホストの ZFS データセットを**バインドマウント**、単純な `directory` 共有 | 動作します。 |
| 特権コンテナー、同じバインドマウント | 動作します。uid のシフトはなく、分離は弱くなります。 |
| データセットをコンテナーへ**委譲**し、内部で [zfs プロビジョナー]({{< relref "/administration/volumes.md" >}})を実行 | 未テストで、特権なしコンテナーではおそらくブロックされます。プロビジョナーはホストで実行してください(後述)。 |

## バインドマウントしたディレクトリに特別な設定が要らない理由 {#why-a-bind-mounted-directory-needs-nothing-special}

- NFS は go-filesystems/nfs によってユーザー空間でポート 2049 で提供されます。
  1024 より上なので、ケイパビリティは不要です。
- MOUNT と NFS はポート 2049 を共有します。**rpcbind もポート 111 もなく**、
  NLM(ネットワークロックマネージャー)もありません。
- 単純なディレクトリの提供には、xattr、ACL、inotify、`mknod`、`O_DIRECT` を
  使いません。fileshare 自身も seccomp、`unshare`、`chroot` を使いません。
- NFS のファイルハンドルは inode ではなくパスから導かれるので、バインドマウントで
  問題ありません。
- [`--isolate`]({{< relref "/operations/isolation.md" >}}) は単なる fork と exec で、
  リスナーを子プロセスに渡します。

## クライアントのマウント {#the-client-mount}

portmapper もロックマネージャーもないため、クライアントはポートを指定し、
ロックを無効にします。

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## 所有者:唯一の要件 {#ownership-the-one-requirement}

すべての NFS 操作は `fileshare serve` の**単一の uid** で実行されます。クライアントが
AUTH_SYS 資格情報で送る uid は無視されます。個人単位の ID は SFTP と WebDAV にしか
ありません。

特権なしコンテナーでは、コンテナーがマップしていないホストの uid が所有するファイルは
`65534` と表示され、書き込みは `EACCES` で失敗します。対処は二つあります。

- ホストで、データセットを `100000 + <コンテナー内のサービスの uid>` に `chown -R`
  する。
- `lxc.idmap` で所有者の uid をそのまま通す。

uid と gid の 1000 を通し、残りを 100000 だけシフトする例です(コンテナーの設定内)。

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

ホストの `/etc/subuid` と `/etc/subgid` にも `root:1000:1` が必要です。
`fileshare serve` は、ツリーを所有する root 以外のユーザーとしてコンテナー内で
実行してください。root での実行を拒否する仕組みは、
[プロビジョニングされたボリューム]({{< relref "/administration/volumes.md" >}})にのみ
適用され、ディレクトリ共有には適用されません。

## プロビジョナー:ホストに置く {#provisioner-keep-it-on-the-host}

プロビジョナーは `/dev/zfs` を開き、`refquota` 付きでデータセットを作成し、
`mount(2)` を直接呼びます。ユーザー名前空間の内側では、データセットが委譲されている
必要があり(`zoned=on` と `zfs zone`、`zfs-zone(8)` を参照)、クォータのプロパティは
ユーザー名前空間の内側からは変更できないとマニュアルにあります。

そのため、`fileshare provisioner` はホストで、`fileshare serve` だけをコンテナーで実行し、
ボリュームをバインドマウントで渡すことを推奨します。このときプロビジョナーの
`client_uid` は、コンテナーのサービスユーザーの**ホスト側**の uid になります
(上の例で 100000 のシフトなら `101000`)。これは**想定**です。`SO_PEERCRED` が名前空間を
またいで uid を変換するためですが、確認はしていません。

## NFS の性能:並列性 {#nfs-performance-parallelism}

これは LXC に限らず、あらゆる環境の NFS に当てはまります。

**クライアント側。** Linux では、複数の TCP 接続と 1 MiB 単位の転送を指定します。

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N` はサーバーへ N 本の TCP 接続を開きます(Linux は最大 16)。1 MiB は
サーバーの READ の最大サイズであり、Linux の `rsize` と `wsize` の既定値でもあります。
fileshare 自身のテストハーネスは `nconnect=1`、`4`、`8` を比較します。次のように
実行します。

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**サーバー側。** NFS ライブラリの既定値は、接続ごとに最大 32 件の処理中の呼び出し、
サーバー全体で 128 件、接続数 1024 です。128 / 32 = 4 なので、4 本の接続でサーバー
全体の枠はすでに埋まります。4 を超える `nconnect` は、ほかのクライアントが
遊んでいる間しか効果がなく、`nconnect=8` のクライアントが複数あれば同じ 128 件を
分け合います。

**呼び出しを並列に実行する共有。** ホストのディレクトリ共有は並行パス操作付きで
エクスポートされるため、READ と WRITE が重なります。ディスクイメージの共有(ext4、
btrfs などのドライバー)はロックで直列化されます。
[1 つのイメージ、1 つのロック]({{< relref "/operations/locking.md" >}})を参照してください。
並列性は役に立ちません。

**現時点では設定できません。** fileshare にはこれらのサーバー側の上限を変える設定が
ありません。

## 現在の制限 {#current-limits}

- NFS クライアントには、所有者が誰であっても、すべてのファイルが uid と gid 0 の
  所有として見えます。
- クライアントからの `chown` は `EPERM` で失敗します。
- ユーザー名前空間内のプロビジョナーは未テストです。
