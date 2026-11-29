---
title: "SMB – NTLMv2"
linkTitle: "SMB: NTLMv2"
weight: 10
description: "SMB mit NTLMv2: was ein Verzeichnis enthalten muss, der privilegierte Port unter Isolierung und was ein Neuladen des Verzeichnisses mit offenen Verbindungen macht."
tags: [protokolle, smb]
---

```hcl
serve "smb" { addr = "0.0.0.0:445" }
```

Das Passwort **geht nie über die Leitung**: Ein Client sendet einen daraus berechneten
Nachweis. Die Freigabe teilt einer lesenden Person mit, dass sie nur liest – in der Zugriffsmaske, bevor sie
es versucht, statt durch einen später fehlschlagenden Schreibvorgang.

## Was ein Verzeichnis enthalten muss {#what-a-directory-must-hold}

NTLMv2 braucht das Passwort selbst oder seinen MD4-Hash (`sambaNTPassword`, eine `nt_hash`-Spalte).
**Nichts anderes genügt.**

Ein Verzeichnis, das Passwörter nur *prüft* – ein LDAP-Bind, eine bcrypt-Spalte –,
kann SMB nicht beantworten, wie gut die Prüfung auch sein mag, weil der Server denselben
Nachweis berechnen muss wie der Client. Das ist eine Eigenschaft des Protokolls, keine
Einschränkung dieses Programms.

[`check`]({{< relref "/configuration/check.md" >}}) gibt für eine solche Person ein `-` in der SMB-Spalte aus,
zum Zeitpunkt der Konfiguration, statt sie es erst beim Einhängen
entdecken zu lassen.

## Kerberos: ein Ticket statt eines Passworts {#kerberos}

```hcl
kerberos {
  realm  = "EXAMPLE.ORG"
  keytab = "/etc/fileshare/krb5.keytab"   # nfs/fs.example.org und cifs/fs.example.org
}

serve "smb" {
  addr = "0.0.0.0:445"
  ntlm = false          # nur Kerberos: es wird nie ein Passwort geprüft
}
```

Der `kerberos`-Block, mit dem NFS Personen unterscheidet, lässt auch SMB ein Ticket
annehmen. **Eine Keytab** enthält beide Dienste, und jedes Protokoll antwortet für
seinen eigenen: SMB liest nur die `cifs/<Host>`-Principals des Realms des Blocks,
ein für `nfs/` ausgestelltes Ticket wird hier also abgelehnt. Eine Keytab ohne
`cifs/`-Principal lässt SMB, wie es war: nur NTLM, und der Server sagt das beim Start.

Der Principal durchläuft dieselbe Regel wie bei NFS (das `alice` eines anderen Realms
ist niemand) und muss dann **jemand sein, den diese Konfiguration kennt**: Ein Ticket
beweist, dass das KDC die Person kennt, nicht dass dieser Server sie kennt. Die Listen
`allow` und `writers` der Freigabe gelten wie bei einem Passwort. Eine Sitzung endet
mit ihrem Ticket, und ein Windows-Client authentifiziert sich von selbst neu.

Seit fileshare v0.50.0 muss die **Keytab** eine reguläre Datei sein, die root oder dem
Konto gehört, unter dem fileshare läuft, und weder für andere les- oder schreibbar
noch für ihre Gruppe schreibbar: `root:fileshare` `0640` und `fileshare:fileshare`
`0600` werden akzeptiert, `krb5:fileshare` `0640` wird abgelehnt. Das gilt für SMB
und NFS. Name und Realm des Clients stammen aus dem **Ticket**, nie aus dem
Authenticator, den der Client ebenfalls sendet (jcmturner/gokrb5#577, RFC 4120
Abschnitt 3.2.3); NFS braucht go-authn/krb5 ab v0.3.4, das v0.50.0 mitbringt.

`ntlm = false` wird beim Laden ohne `kerberos`-Block abgelehnt, und der Server startet
nicht, wenn die Keytab keinen `cifs/`-Schlüssel für den Realm enthält: Ein Server, an
dem sich niemand anmelden kann, ist keiner. Mit dem Block kann auch eine Person, deren
Verzeichnis keinen NT-Hash hält, SMB nutzen, und
[`check`]({{< relref "/configuration/check.md" >}}) sagt das.

Ein Windows-Rechner **ohne Domäne** erreicht es mit einem Ticket dieses Realms:
einmal `ksetup /addkdc` und `ksetup /addhosttorealmmap`, ein Ticket-Granting-Ticket in
der Anmeldesitzung und dann `net use \\fs.example.org\photos` – über den Namen, denn
bei einer Adresse fällt Windows auf NTLM zurück. Gemessen mit Windows 11 25H2 (nicht
beigetreten): Der Client bietet MS-KRB5, Kerberos, NEGOEX und NTLMSSP an, sendet ein
Kerberos-AP-REQ, verbindet, listet, liest und schreibt bei erzwungener Signierung und
sendet keine einzige NTLM-Nachricht.

## SMB über QUIC {#quic}

```hcl
tls {
  cert_file = "/var/lib/caddy/certificates/acme-v02.api.letsencrypt.org-directory/files.example.org/files.example.org.crt"
  key_file  = "/var/lib/caddy/certificates/acme-v02.api.letsencrypt.org-directory/files.example.org/files.example.org.key"
}

serve "smb" {
  addr      = ":443"          # UDP: kollidiert nicht mit einem HTTPS-Proxy auf TCP 443
  transport = "quic"
  tls       = true
  # client_cert    = "required"
  # client_ca_file = "/etc/fileshare/client-ca.pem"
}
```

SMB 3.1.1 über QUIC ist dasselbe Protokoll in TLS 1.3 auf UDP 443 mit dem ALPN
`smb`: `net use \\files.example.org\share /TRANSPORT:QUIC` unter Windows 11, bei
geschlossenem TCP 445. Das Zertifikat ist das des `tls`-Blocks, seine Dateien
werden bei Änderung neu geladen: Zeigen sie auf den ACME-Speicher eines
Reverse-Proxys, folgt der Server dessen Erneuerungen. Ein Windows-Client
vergleicht den Servernamen mit den DNS-Namen des Zertifikats: einen Namen
wählen, nie eine Adresse (eine Adresse erzwingt zudem NTLM). Ein Proxy auf
demselben Rechner darf auf diesem UDP-Port kein HTTP/3 anbieten (Caddy:
`protocols h1 h2`).

Standardmäßig unterscheidet nur Kerberos die Personen, mit einem Principal
`cifs/files.example.org` in der Keytab. `client_cert = "required"` verlangt
zusätzlich ein Client-Zertifikat, das zu `client_ca_file` passt, schon im
TLS-Handshake vor dem ersten SMB-Byte: Es sagt, welche Maschine sich verbinden
darf, der Kerberos-Principal bleibt die Person. Die CA-Datei wird beim Start
gelesen. Über QUIC gewährt der Server einen Credit je Anfrage und kündigt kein
Large MTU an ([MS-SMB2] 3.3.5.4): Lesen und Schreiben umfassen höchstens
64 KiB. `identity = "system"` und isolierte Kindprozesse bedienen QUIC noch
nicht, der Server startet damit nicht. Ein `serve "smb"`-Block trägt einen
Transport: für TCP eine zweite Instanz starten.

## Signierung und Verschlüsselung von jedem Client verlangt {#signing-and-encryption}

```hcl
serve "smb" {
  addr               = ":445"
  require_signing    = true   # Standard außerhalb von Loopback
  require_encryption = true   # Standard außerhalb von Loopback
}
```

`require_signing` setzt SIGNING_REQUIRED in der NEGOTIATE-Antwort ([MS-SMB2]
3.3.5.4): Der Client muss jede Nachricht signieren. `require_encryption`
verschlüsselt jede Sitzung: Ein Client, der das nicht kann (SMB 2.1 oder 3.x
ohne Verschlüsselung), wird mit `STATUS_ACCESS_DENIED` abgewiesen ([MS-SMB2]
3.3.5.5.3). Beide Schlüssel gelten pro `serve "smb"`-Block, weil die Signierung
in der SMB-Bibliothek eine Servereinstellung ist; beide sind auf einer
Nicht-Loopback-Adresse (`:445`, `0.0.0.0`, LAN-Adresse) standardmäßig wahr und
auf Loopback falsch. Ein ausdrücklicher Wert gilt immer. Für bestehende
Konfigurationen außerhalb von Loopback ist das eine Änderung: Ein alter Client,
der weder signieren noch verschlüsseln kann, braucht nun ein ausdrückliches
`false`. `fileshare check` zeigt die Richtlinie an; der Schlüssel in einem Block
eines anderen Protokolls wird abgelehnt. Unter macOS mit `mount_smbfs` und
`smbutil statshares -m` gemessen: Signierung verlangt und AES-128-GCM auf einem
`:445`-artigen Block, Verschlüsselung `OFF` nur mit Signierung, nichts auf
Loopback.

## Ein privilegierter Port ohne privilegierten Server {#a-privileged-port-without-a-privileged-server}

Unter [`--isolate`]({{< relref "/operations/isolation.md" >}}) bindet unter Unix der Elternprozess Port 445
und übergibt den Listener an den Kindprozess, sodass der Prozess, der tatsächlich SMB spricht,
das Privileg nie braucht. Windows hat keine `ExtraFiles`, daher bindet dort der Kindprozess
die Adresse selbst; die Isolierung ist dieselbe, die Hälfte mit dem privilegierten Port
nicht.

## Geprüft mit einem Client, den dieses Projekt nicht geschrieben hat {#verified-against-a-client-this-project-did-not-write}

[go-smb2](https://github.com/cloudsoda/go-smb2) führt in der CI zwanzig gleichzeitige
Lesevorgänge über SMB aus, während zwanzig über WebDAV laufen, unter `-race`. macOS
hängt eine Freigabe über SMB ein, während `curl` über WebDAV in dasselbe Image schreibt, und
liest zurück, was WebDAV geschrieben hat.

## Wenn sich die Personen ändern {#when-the-people-change}

SMB legt fest, wer sich mit einer Freigabe verbinden darf, **wenn die Freigabe hinzugefügt wird**, und prüft das
einmal pro Tree Connect. Wer also neu ist und von einem [Neuladen des Verzeichnisses]({{< relref "/administration/reload.md" >}})
gefunden wird, wird an Ort und Stelle hinzugefügt, einschließlich des laufenden SMB-Servers, ohne dass eine Verbindung
angetastet wird; alles hingegen, was entzogen wird – eine Person, Zugangsdaten, die expandierten Listen einer Freigabe –,
ist eine neue Generation, und die offenen SMB-Verbindungen werden geschlossen, sodass ein
Widerruf die bereits offenen Sitzungen erreicht. Eine Freigabe, deren `allow`-Gruppe sich
geleert hat, wird **überhaupt nicht über SMB angeboten**: Ihr leeres `AllowUsers` würde als
„alle“ gelesen.

## Anfragen in Bearbeitung {#requests-in-flight}

Seit go-filesystems/smb v0.8.1 hält eine Verbindung bis zu 32 Anfragen gleichzeitig in Bearbeitung, der Server insgesamt bis zu 128 über alle Verbindungen. Antworten werden über die `MessageId` zugeordnet. Ein Frame mit einem einzelnen `READ` einer normalen Datei läuft neben anderen; Compound-Ketten (als Ganzes und der Reihe nach beantwortet), asynchrone Anfragen und `WRITE` laufen allein. Ein Frame hat 30 s Zeit, einzutreffen, sobald er begonnen hat. Der Mechanismus ist das gemeinsame Modul go-filesystems/inflight, das auch SFTP und NFS verwenden.
