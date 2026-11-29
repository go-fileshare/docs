---
title: "localshare"
weight: 20
description: "ディスクイメージやアンロック済みコンテナをループバックの SMB で提供し、共有ごとに新しいアカウントを使い、ダイアログなしでマウントします。"
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
は、ディスクイメージやアンロック済みの暗号化コンテナをファイルマネージャに
表示します。ループバックインターフェース上で SMB として提供し、共有ごとに
新しいアカウントを使い、[automount]({{< relref "/libraries/automount.md" >}})
でダイアログなしにマウントします。theca の `share` パッケージの汎用部分です。
このページは
[README](https://github.com/go-fileshare/localshare/blob/main/README.md)
から書かれています。相違がある場合はリポジトリが優先されます。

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

- **所有権。** `ServeDevice` はデバイスを閉じません（`volume.Borrowed` に
  `Close` はありません）。exFAT 以外は `ErrNoFilesystem` で拒否します。
  `Serve` は渡されたファイルシステムを所有します。
- **順序付き停止。** `Stop` はまずアンマウント（30 秒）、次に SMB サーバー、
  最後にファイルシステムを閉じます。
- **資格情報。** 共有ごとにランダムなアカウントと 24 バイトのパスワード。
  パスワードは `[]byte` で、`Credential` シンクからのみ出て、サーバーには
  NT ハッシュとしてのみ渡され、`Serve` が戻るときに消去されます。
  パスワードのアクセサはありません。
- **ポリシー。** 署名は常に必須。`Network` では暗号化も必須。`Network` なしでは
  ループバックアドレスのみ（`CheckAddr`）。
- **コミット。** `Commit` は `Every` ごとに実行され、失敗すると共有は終了します。
- **表示。** `s.Reveal()` はマウントをファイルマネージャーで開きます
  （マウントされていない場合や `Stop` 後は `ErrNotMounted`）。
  `s.RevealPassword(func(pw []byte) { ... })` は「パスワードを表示」ボタン用に
  パスワードのコピーをコールバックに渡し、戻ると同時に消去します。共有自身の
  コピーは `Stop` で消去され、その後コールバックは呼ばれません。

Mac で 3 つの exFAT イメージを同時に提供・マウントしたところ、それぞれ約
0.8 秒で `/Volumes` に現れました（負荷のある環境での値で、ベンチマークでは
ありません）。
