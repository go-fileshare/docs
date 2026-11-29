---
title: "SMB — NTLMv2"
linkTitle: "SMB: NTLMv2"
weight: 10
description: "NTLMv2를 쓰는 SMB: 디렉터리가 보유해야 하는 것, 격리 상태에서의 권한이 필요한 포트, 디렉터리 다시 불러오기가 열린 연결에 미치는 영향."
tags: [프로토콜, smb]
---

```hcl
serve "smb" { addr = "0.0.0.0:445" }
```

비밀번호는 **네트워크를 건너지 않습니다**. 클라이언트는 비밀번호로 계산한 증명을
보냅니다. 공유는 읽는 사람에게 나중에 쓰기가 실패하는 방식이 아니라, 시도하기
전에 접근 마스크로 읽기 전용임을 알려 줍니다.

## 디렉터리가 보유해야 하는 것 {#what-a-directory-must-hold}

NTLMv2에는 비밀번호 자체 또는 그 MD4(`sambaNTPassword`, `nt_hash` 열)가
필요합니다. **다른 것으로는 안 됩니다.**

비밀번호를 *확인*하기만 하는 디렉터리(LDAP 바인드, bcrypt 열)는 확인이 아무리
훌륭해도 SMB에 응답할 수 없습니다. 서버가 클라이언트가 계산한 것과 같은 증명을
계산해야 하기 때문입니다. 이는 이 프로그램의 한계가 아니라 프로토콜의 속성입니다.

[`check`]({{< relref "/configuration/check.md" >}})는 이런 사용자에 대해 구성 시점에
SMB 열에 `-`를 출력하며, 마운트할 때 비로소 알게 되도록 두지 않습니다.

## Kerberos: 비밀번호 대신 티켓 {#kerberos}

```hcl
kerberos {
  realm  = "EXAMPLE.ORG"
  keytab = "/etc/fileshare/krb5.keytab"   # nfs/fs.example.org 및 cifs/fs.example.org
}

serve "smb" {
  addr = "0.0.0.0:445"
  ntlm = false          # Kerberos 전용: 비밀번호를 전혀 검증하지 않음
}
```

NFS가 사람을 구분하는 데 쓰는 `kerberos` 블록은 SMB도 티켓을 받을 수 있게 합니다.
**keytab 하나**가 두 서비스를 모두 담고, 각 프로토콜은 자기 서비스에만 응답합니다. SMB는
블록의 렐름에 속한 `cifs/<호스트>` 프린시펄만 읽으므로 `nfs/`용으로 발급된 티켓은 여기서
거부됩니다. `cifs/` 프린시펄이 없는 keytab이면 SMB는 이전과 같이 NTLM만 쓰며, 서버가 시작할
때 그렇게 알립니다.

프린시펄은 NFS와 같은 규칙을 거치고(다른 렐름의 `alice`는 아무도 아닙니다), 그다음
**이 설정이 아는 사람**이어야 합니다. 티켓은 KDC가 그 사람을 안다는 것을 증명할 뿐, 이 서버가
안다는 것을 증명하지 않습니다. 공유의 `allow`와 `writers` 목록은 비밀번호일 때와 같이
적용됩니다. 세션은 티켓과 함께 끝나며, Windows 클라이언트는 스스로 다시 인증합니다.

fileshare v0.50.0부터 **keytab**은 일반 파일이어야 하고, root 또는 fileshare를 실행하는
계정이 소유해야 하며, 다른 사용자가 읽거나 쓸 수 없고 그룹이 쓸 수도 없어야 합니다.
`root:fileshare` `0640`과 `fileshare:fileshare` `0600`은 허용되고
`krb5:fileshare` `0640`은 거부됩니다. SMB와 NFS 모두에 적용됩니다. 클라이언트의
이름과 렐름은 **티켓**에서 가져오며, 클라이언트가 함께 보내는 오센티케이터에서는
절대 가져오지 않습니다(jcmturner/gokrb5#577, RFC 4120 3.2.3절). NFS에는
go-authn/krb5 v0.3.4 이상이 필요하며 v0.50.0에 포함되어 있습니다.

`ntlm = false`는 `kerberos` 블록이 없으면 로드 시 거부되고, keytab에 해당 렐름의 `cifs/` 키가
없으면 서버가 시작을 거부합니다. 아무도 로그인할 수 없는 서버는 서버가 아니기 때문입니다.
블록이 있으면 디렉터리에 NT 해시가 없는 사람도 SMB를 쓸 수 있으며,
[`check`]({{< relref "/configuration/check.md" >}})가 이를 알려 줍니다.

**도메인에 가입하지 않은** Windows 컴퓨터는 이 렐름의 티켓으로 접속합니다. `ksetup /addkdc`와
`ksetup /addhosttorealmmap`을 한 번 실행하고, 로그온 세션에 TGT를 넣은 뒤
`net use \\fs.example.org\photos`를 실행합니다. 주소로는 Windows가 NTLM으로 대체하므로 이름으로
지정합니다. Windows 11 25H2(미가입)에서 측정한 결과: 클라이언트는 MS-KRB5, Kerberos, NEGOEX,
NTLMSSP를 제시하고 Kerberos AP-REQ를 보내며, 서명을 요구한 채 마운트·목록·읽기·쓰기가
되고, NTLM 메시지는 전혀 보내지 않습니다.

## QUIC 위의 SMB {#quic}

```hcl
tls {
  cert_file = "/var/lib/caddy/certificates/acme-v02.api.letsencrypt.org-directory/files.example.org/files.example.org.crt"
  key_file  = "/var/lib/caddy/certificates/acme-v02.api.letsencrypt.org-directory/files.example.org/files.example.org.key"
}

serve "smb" {
  addr      = ":443"          # UDP: TCP 443의 HTTPS 프록시와 충돌하지 않음
  transport = "quic"
  tls       = true
  # client_cert    = "required"
  # client_ca_file = "/etc/fileshare/client-ca.pem"
}
```

QUIC 위의 SMB 3.1.1은 UDP 443의 TLS 1.3(ALPN `smb`) 안에서 동작하는 같은
프로토콜입니다. Windows 11에서 TCP 445를 닫은 채
`net use \\files.example.org\share /TRANSPORT:QUIC`을 실행합니다. 인증서는
`tls` 블록의 것이며 파일이 바뀌면 다시 읽으므로, 리버스 프록시의 ACME
저장소를 가리키면 갱신을 따라갑니다. Windows 클라이언트는 서버 이름을
인증서의 DNS 이름과 대조하므로 주소가 아닌 이름으로 접속하십시오(주소는 NTLM도
강제합니다). 같은 호스트의 프록시는 해당 UDP 포트에서 HTTP/3을 제공하면 안
됩니다(Caddy: `protocols h1 h2`).

기본적으로 Kerberos만 사람을 구분하며, 키탭에 `cifs/files.example.org`
principal이 있어야 합니다. `client_cert = "required"`는 `client_ca_file`로
이어지는 클라이언트 인증서를 추가로 요구하며, SMB의 첫 바이트보다 앞선 TLS
핸드셰이크에서 검증됩니다. 어느 머신이 접속할 수 있는지를 나타내고, 사람은
여전히 Kerberos principal입니다. CA 파일은 시작할 때 읽습니다. QUIC에서
서버는 요청당 크레딧 1개를 부여하고 large MTU를 알리지 않으므로
([MS-SMB2] 3.3.5.4) 읽기와 쓰기는 한 번에 최대 64 KiB입니다.
`identity = "system"`과 격리된 자식 프로세스는 아직 QUIC을 제공하지 않으며
서버가 시작을 거부합니다. `serve "smb"` 블록 하나는 전송 방식 하나만 담당하므로
TCP에는 두 번째 인스턴스를 실행하십시오.

## 모든 클라이언트에 서명과 암호화를 요구 {#signing-and-encryption}

```hcl
serve "smb" {
  addr               = ":445"
  require_signing    = true   # 루프백이 아닐 때의 기본값
  require_encryption = true   # 루프백이 아닐 때의 기본값
}
```

`require_signing`은 NEGOTIATE 응답에 SIGNING_REQUIRED를 설정하여([MS-SMB2]
3.3.5.4) 클라이언트가 모든 메시지에 서명하도록 합니다. `require_encryption`은 모든
세션을 암호화합니다. 암호화할 수 없는 클라이언트(SMB 2.1 또는 암호화 없는 3.x)는
`STATUS_ACCESS_DENIED`로 거부됩니다([MS-SMB2] 3.3.5.5.3). 서명은 SMB 라이브러리의
서버 설정이므로 두 키 모두 `serve "smb"` 블록 단위입니다. 기본값은 루프백이 아닌
주소(`:445`, `0.0.0.0`, LAN 주소)에서는 true, 루프백에서는 false이며, 명시한 값이
항상 우선합니다. 루프백이 아닌 기존 설정에는 변경 사항입니다. 서명도 암호화도 못 하는
오래된 클라이언트에는 이제 명시적인 `false`가 필요합니다. `fileshare check`는 정책을
출력하며, 다른 프로토콜 블록의 키는 거부됩니다. macOS에서 `mount_smbfs`와
`smbutil statshares -m`으로 측정: `:445` 유형 블록에서 서명 필수와 AES-128-GCM 암호화,
서명만 사용하면 암호화 `OFF`, 루프백에서는 둘 다 없음.

## 권한 있는 서버 없이 권한이 필요한 포트 {#a-privileged-port-without-a-privileged-server}

Unix에서 [`--isolate`]({{< relref "/operations/isolation.md" >}}) 아래에서는 부모가
445를 바인딩하고 리스너를 자식에게 넘기므로, 실제로 SMB를 처리하는 프로세스는
권한이 전혀 필요 없습니다. Windows에는 `ExtraFiles`가 없으므로 자식이 직접 주소를
바인딩합니다. 격리는 같지만, 권한이 필요한 포트에 관한 절반은 해당하지 않습니다.

## 이 프로젝트가 작성하지 않은 클라이언트로 검증 {#verified-against-a-client-this-project-did-not-write}

[go-smb2](https://github.com/cloudsoda/go-smb2)가 CI에서 `-race`로 SMB를 통한
동시 읽기 스무 건과 WebDAV를 통한 스무 건을 함께 구동합니다. macOS는 공유를
SMB로 마운트하고 `curl`은 같은 이미지에 WebDAV로 쓴 다음, WebDAV가 쓴 내용을
다시 읽어 옵니다.

## 사용자가 바뀔 때 {#when-the-people-change}

SMB는 **공유가 추가될 때** 누가 그 공유에 연결할 수 있는지를 확정하고, 트리
연결마다 한 번 검사합니다. 따라서 [디렉터리 다시 불러오기]({{< relref "/administration/reload.md" >}})가
찾아낸 새 사용자는 SMB의 실행 중인 서버를 포함해 제자리에서 추가되며 어떤 연결도
건드리지 않습니다. 그러나 사용자, 자격 증명, 공유의 확장된 목록 등 무엇이든
제거되는 것은 새 세대이며 SMB의 열린 연결은 닫히므로, 폐기가 이미 열린 세션에도
미칩니다. `allow` 그룹이 비어 버린 공유는 **SMB로 아예 제공되지 않습니다**. 빈
`AllowUsers`는 모든 사람으로 해석되기 때문입니다.

## 처리 중인 요청 {#requests-in-flight}

go-filesystems/smb v0.8.1부터 하나의 연결은 최대 32개의 요청을 동시에 처리하며, 서버 전체로는 모든 연결을 합쳐 최대 128개입니다. 응답은 `MessageId`로 짝지어집니다. 일반 파일의 `READ` 하나를 담은 프레임은 다른 요청과 나란히 실행됩니다. 복합 체인(전체를 순서대로 한꺼번에 응답), 비동기 요청, `WRITE`는 단독으로 실행됩니다. 프레임은 시작된 뒤 30초 안에 도착해야 합니다. 이 메커니즘은 공유 모듈 go-filesystems/inflight이며 SFTP와 NFS도 사용합니다.
