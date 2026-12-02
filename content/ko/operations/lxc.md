---
title: "LXC에서 실행하기"
weight: 40
description: "LXC 컨테이너 안의 fileshare에서 ZFS 데이터셋을 NFS로 공유하기: 동작하는 구성, NFS 클라이언트 마운트, 소유권과 idmap, 제한 사항."
tags: [운영, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**실행이 아니라 코드 리뷰를 바탕으로 작성했습니다**

여기 적힌 내용은 컨테이너에서 실행해 본 것이 아니며, CI도 LXC에서 fileshare를
테스트하지 않습니다. fileshare와
[go-filesystems/nfs](https://github.com/go-filesystems/nfs)의 코드를 매뉴얼 페이지
`lxc.container.conf(5)`, `user_namespaces(7)`, `zfs-zone(8)`과 대조해 읽은 결과입니다.
**예상**으로 표시한 항목은 추론이며 관찰이 아닙니다.
{{< /callout >}}

## 동작하는 구성 {#what-works}

| 구성 | 판정 |
|---|---|
| 권한 없는 컨테이너, 호스트의 ZFS 데이터셋을 **바인드 마운트**, 단순한 `directory` 공유 | 동작합니다. |
| 권한 있는 컨테이너, 같은 바인드 마운트 | 동작합니다. uid 이동이 없고 격리는 약합니다. |
| 데이터셋을 컨테이너에 **위임**하고 안에서 [zfs 프로비저너]({{< relref "/administration/volumes.md" >}}) 실행 | 테스트되지 않았고, 권한 없는 컨테이너에서는 아마 막힐 것입니다. 프로비저너는 호스트에서 실행하세요(아래 참조). |

## 바인드 마운트한 디렉터리에 특별한 설정이 필요 없는 이유 {#why-a-bind-mounted-directory-needs-nothing-special}

- NFS는 go-filesystems/nfs가 사용자 공간에서 포트 2049로 제공합니다. 1024보다
  크므로 케이퍼빌리티가 필요 없습니다.
- MOUNT와 NFS는 포트 2049를 함께 씁니다. **rpcbind도 포트 111도 없고**, NLM(네트워크
  잠금 관리자)도 없습니다.
- 단순한 디렉터리를 제공할 때는 xattr, ACL, inotify, `mknod`, `O_DIRECT`를 쓰지
  않습니다. fileshare 자체도 seccomp, `unshare`, `chroot`를 쓰지 않습니다.
- NFS 파일 핸들은 inode가 아니라 경로에서 만들어지므로 바인드 마운트로 충분합니다.
- [`--isolate`]({{< relref "/operations/isolation.md" >}})는 리스너를 자식 프로세스에
  넘기는 단순한 fork와 exec입니다.

## 클라이언트 마운트 {#the-client-mount}

portmapper도 잠금 관리자도 없으므로, 클라이언트가 포트를 지정하고 잠금을 끕니다.

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## 소유권: 유일한 요구 사항 {#ownership-the-one-requirement}

모든 NFS 작업은 `fileshare serve`의 **단일 uid**로 실행됩니다. 클라이언트가
AUTH_SYS 자격 증명으로 보내는 uid는 무시됩니다. 사람별 ID는 SFTP와 WebDAV에만
있습니다.

권한 없는 컨테이너에서는, 컨테이너가 매핑하지 않은 호스트 uid가 소유한 파일이
`65534`로 보이고 쓰기는 `EACCES`로 실패합니다. 해결 방법은 두 가지입니다.

- 호스트에서 데이터셋을 `100000 + <컨테이너 안 서비스의 uid>`로 `chown -R` 합니다.
- `lxc.idmap`으로 소유자 uid를 그대로 통과시킵니다.

uid와 gid 1000을 통과시키고 나머지는 100000만큼 이동하는 예입니다(컨테이너 설정).

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

호스트의 `/etc/subuid`와 `/etc/subgid`에도 `root:1000:1`이 필요합니다.
`fileshare serve`는 트리를 소유한 root가 아닌 사용자로 컨테이너 안에서 실행하세요.
root로 실행을 거부하는 규칙은
[프로비저닝된 볼륨]({{< relref "/administration/volumes.md" >}})에만 적용되며,
디렉터리 공유에는 적용되지 않습니다.

## 프로비저너: 호스트에 두세요 {#provisioner-keep-it-on-the-host}

프로비저너는 `/dev/zfs`를 열고, `refquota`가 있는 데이터셋을 만들고, `mount(2)`를
직접 호출합니다. 사용자 네임스페이스 안에서는 데이터셋이 위임되어 있어야 하며
(`zoned=on`과 `zfs zone`, `zfs-zone(8)` 참조), 매뉴얼에 따르면 쿼터 속성은 사용자
네임스페이스 안에서 바꿀 수 없습니다.

그래서 `fileshare provisioner`는 호스트에서, `fileshare serve`만 컨테이너에서 실행하고
볼륨은 바인드 마운트로 넘기는 것을 권장합니다. 이때 프로비저너의 `client_uid`는
컨테이너 서비스 사용자의 **호스트 쪽** uid입니다(위 예에서 100000 이동이면
`101000`). 이는 **예상**입니다. `SO_PEERCRED`가 네임스페이스 사이에서 uid를
변환하기 때문인데, 확인하지는 않았습니다.

## NFS 성능: 병렬성 {#nfs-performance-parallelism}

LXC뿐 아니라 모든 배포의 NFS에 해당합니다.

**클라이언트 쪽.** Linux에서는 여러 TCP 연결과 1 MiB 전송을 요청하세요.

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N`은 서버로 N개의 TCP 연결을 엽니다(Linux는 최대 16). 1 MiB는 서버의
READ 최대 크기이자 Linux의 기본 `rsize`와 `wsize`입니다. fileshare의 테스트 하니스는
`nconnect=1`, `4`, `8`을 비교하며, 다음과 같이 실행합니다.

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**서버 쪽.** NFS 라이브러리의 기본값은 연결당 최대 32개의 진행 중 호출, 서버 전체
128개, 연결 1024개입니다. 128 / 32 = 4이므로 연결 4개로 이미 서버 전체 한도가
찹니다. 4를 넘는 `nconnect`는 다른 클라이언트가 놀고 있을 때만 도움이 되며,
`nconnect=8`인 클라이언트가 여럿이면 같은 128개를 나눠 씁니다.

**호출을 병렬로 실행하는 공유.** 호스트 디렉터리 공유는 동시 경로 작업과 함께
내보내지므로 READ와 WRITE가 겹칩니다. 디스크 이미지 공유(ext4, btrfs 등의 드라이버)는
잠금으로 직렬화됩니다.
[하나의 이미지, 하나의 잠금]({{< relref "/operations/locking.md" >}})을 참고하세요.
병렬성은 도움이 되지 않습니다.

**현재는 설정할 수 없습니다.** fileshare에는 이 서버 쪽 한도를 바꾸는 설정이 없습니다.

## 현재의 제한 {#current-limits}

- NFS 클라이언트에는 소유자와 관계없이 모든 파일이 uid와 gid 0 소유로 보입니다.
- 클라이언트에서의 `chown`은 `EPERM`으로 실패합니다.
- 사용자 네임스페이스 안의 프로비저너는 테스트되지 않았습니다.
