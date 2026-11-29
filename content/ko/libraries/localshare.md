---
title: "localshare"
weight: 20
description: "디스크 이미지나 잠금 해제된 컨테이너를 루프백 SMB로 제공하고, 공유마다 새 계정을 쓰며, 대화 상자 없이 마운트합니다."
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
는 디스크 이미지나 잠금 해제된 암호화 컨테이너를 파일 관리자에 보여 줍니다.
루프백 인터페이스에서 SMB로 제공하고, 공유마다 새 계정을 쓰며,
[automount]({{< relref "/libraries/automount.md" >}})로 대화 상자 없이
마운트합니다. theca의 `share` 패키지에서 범용 부분만 뽑은 것입니다. 이
페이지는 [README](https://github.com/go-fileshare/localshare/blob/main/README.md)
를 바탕으로 쓰였으며, 차이가 있으면 저장소가 우선합니다.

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

- **소유권.** `ServeDevice`는 장치를 닫지 않으며(`volume.Borrowed`에는
  `Close`가 없음) exFAT이 아니면 `ErrNoFilesystem`으로 거부합니다. `Serve`는
  받은 파일 시스템을 소유합니다.
- **순서 있는 중지.** `Stop`은 먼저 언마운트(30초), 다음 SMB 서버, 마지막으로
  파일 시스템을 닫습니다.
- **자격 증명.** 공유마다 무작위 계정과 24바이트 비밀번호. 비밀번호는
  `[]byte`이며 `Credential` 싱크로만 나가고, 서버에는 NT 해시로만 전달되며,
  `Serve`가 반환될 때 지워집니다. 비밀번호 접근자는 없습니다.
- **정책.** 서명은 항상 필수, `Network`에서는 암호화도 필수. `Network`가
  없으면 루프백 주소만 제공(`CheckAddr`).
- **표시.** `s.Reveal()`은 마운트를 파일 관리자에서 엽니다(마운트되지
  않았거나 `Stop` 이후에는 `ErrNotMounted`).
  `s.RevealPassword(func(pw []byte) { ... })`는 "비밀번호 표시" 버튼을 위해
  비밀번호 사본을 콜백에 전달하고 반환 즉시 지웁니다. 공유 자신의 사본은
  `Stop`에서 지워지며 그 뒤에는 콜백이 호출되지 않습니다.

Mac에서 exFAT 이미지 3개를 동시에 제공·마운트했을 때 각각 약 0.8초 만에
`/Volumes`에 나타났습니다(부하가 있는 기계에서의 값이며 벤치마크가 아닙니다).
