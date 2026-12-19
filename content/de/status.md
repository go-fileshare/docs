---
title: "Stand"
weight: 60
description: "Welches fileshare-Release diese Seiten beschreiben, was jedes Release hinzugefügt hat, was mit echten Clients geprüft wurde und was noch nicht implementiert ist."
tags: [stand, releases]
---

Diese Seiten beschreiben **fileshare v0.54.4**.

{{< callout type="info" >}}
**Ein Release-Binary mit `govulncheck -mode binary` prüfen**

Ab v0.31.2 werden die Release-Binaries mit `-ldflags "-w"` statt `-s -w` gebaut: Die DWARF-Debuginformationen entfallen, die Symboltabelle bleibt erhalten. `govulncheck` liest diese Tabelle und meldet für ein heruntergeladenes Binary daher nur die Schwachstellen der Pakete, die tatsächlich eingebunden sind:

```sh
govulncheck -mode binary ./fileshare
```

Bei einem Binary ohne Symbole fällt `govulncheck` auf die Modulebene zurück und meldet auch Schwachstellen von Paketen, die nicht eingebunden sind (zum Beispiel GO-2026-5932, `golang.org/x/crypto/openpgp`). Die Binaries sind 7 bis 10 % größer; funktional ändert sich nichts.
{{< /callout >}}

{{< callout type="warning" >}}
**Sicherheit: nehmen Sie v0.31.1, nicht v0.31.0**

Unter Go 1.27.2 meldet `govulncheck` GO-2026-6809 als erreichbar in fileshare: `Certificate.Verify` aus `crypto/x509` wies bekannte kompromittierte Zwischenzertifikate nicht zurück. Behoben ist es in Go 1.26.10 und 1.27.3. **Die Release-Binaries von v0.31.0, mit einem älteren Go gebaut, sind betroffen.** v0.31.1 ist mit Go 1.27.3 gebaut, und seine `go`-Direktive ist 1.27.3; `go install` wechselt daher von selbst zur korrigierten Toolchain, und die Release-Binaries melden in `go version -m` `go1.27.3`. Die drei Oberflächen sind genauso neu gebaut (portal v0.3.2, console v0.3.5, explorer v0.3.2): Nur die Toolchain hat sich geändert, nicht ihr Verhalten.
{{< /callout >}}

## Was jedes Release hinzugefügt hat {#what-each-release-added}

| | |
|---|---|
| v0.7.0 | eine eingeschränkte Freigabe über NFS, mit einem [`kerberos`-Block]({{< relref "/protocols/nfs.md#the-refusal-that-used-to-be-permanent" >}}) |
| v0.8.0 | die [Admin-API]({{< relref "/administration/_index.md" >}}) über gRPC; [Verzeichnisfreigaben]({{< relref "/configuration/shares.md#a-directory-not-only-an-image" >}}); [`/healthz`, `/readyz`, `/metrics`]({{< relref "/administration/health.md" >}}) |
| v0.9.0 | [TLS]({{< relref "/security/tls.md" >}}) für WebDAV, S3 und NFS, aus Dateien oder per ACME; **WebDAV mit Passwörtern wird unverschlüsselt abgelehnt** |
| v0.10.0 | [das Verzeichnis erneut einlesen]({{< relref "/administration/reload.md" >}}): `reload = "5m"`, `SIGHUP`, `ReloadDirectory` |
| v0.11.0 | [SFTP für Personen, für die der Identitätsanbieter bürgt]({{< relref "/protocols/sftp.md#people-the-identity-provider-vouches-for" >}}): seine SSH-CA und opkssh |
| v0.12.0 | Widerruf: eine [KRL]({{< relref "/security/revocation-lists.md" >}}) für die SSH-Zertifikate des Anbieters, eine CRL für [NFS-Identitäten aus Zertifikaten]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.13.0 | [Shared Signals]({{< relref "/security/shared-signals.md" >}}): ein CAEP-`session-revoked` macht alles ungültig, was der Anbieter zuvor ausgestellt hat, auf jedem Protokoll |
| v0.14.0 | die Korrekturen aus dem Sicherheitsreview: [Freigabenamen, die ein Protokoll transportieren kann]({{< relref "/administration/_index.md#what-it-will-and-will-not-touch" >}}), keine Freigabe, die die Konfiguration oder ihre Geheimnisse enthält, `source_roots` beim Start erneut geprüft, SSF `max_age` ≥ 1m und `retain` ≥ 169h |
| v0.15.0 | eine [KRL aus `ssh_krl_url` muss signiert und datiert sein]({{< relref "/security/revocation-lists.md#signed-and-dated-from-ssh_krl_url" >}}) |
| v0.16.0 | Sperrlisten [gehen nie zurück]({{< relref "/security/revocation-lists.md#never-backwards-across-a-restart-too" >}}), auch über einen Neustart hinweg, mit `ssh_krl_state_file` / `crl_state_file`; Vertrauensanker und Listendateien dürfen nicht in einer Freigabe liegen |
| v0.16.1 | erfordert Go 1.26.6: neun erreichbare Sicherheitshinweise der Standardbibliothek in 1.26.4 |
| v0.16.2 | die [Signatur einer NFS-CRL wird geprüft, bevor sie geparst wird]({{< relref "/security/nfs-certificates.md#revocation-the-crl" >}}) |
| v0.16.3 | [niemand wird über eine unbestätigte E-Mail-Adresse benannt]({{< relref "/protocols/webdav.md#a-token-over-the-one-protocol-that-can-carry-one" >}}) |
| v0.16.4 | nur Tests |
| v0.16.5 | nur Tests ([#36](https://github.com/go-fileshare/fileshare/issues/36): ein Test las einen Transportfehler als Erfolg) |
| v0.16.6 | die NFS-Ablehnung nennt beide Auswege: einen `kerberos`-Block oder [`identity = "certificate"`]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.16.7 | go-authn/oidc v0.2.2: die Größe eines RSA-Schlüssels wird in Bits gezählt. Zuvor verifizierte ein mit Null-Oktetten aufgefüllter 1024-Bit-Schlüssel ein WebDAV-Token oder ein opkssh-PK-Token |
| v0.17.0 | die Korrekturen eines Sicherheitsaudits: Eine Freigabe darf keine andere enthalten; Zugangsdateien (`authorized_keys_file`, `dsn_file`, …) dürfen nicht in einer Freigabe liegen; WebDAV wird nie anonym, weil das Lesen eines Verzeichnisses leer zurückkam; S3 beachtet `protocols`; eine Verbindung, die sich nicht innerhalb von 30 s authentifiziert hat, wird geschlossen; eine opkssh-Sitzung endet bei `opkssh_max_age`; eine widerrufene Sitzung bleibt widerrufen und wird geschlossen |
| v0.17.1 | go-authn/oidc v0.2.4 (kein Schlüsselsatz hinter einer Umleitung auf http), servercert v0.3.0 (der ACME-Cache-Pfad wird wie bei sshds StrictModes geprüft), krl v0.5.0, revocation v0.3.0 |
| v0.17.2 | go-filesystems/s3 v0.3.0: S3 verrät einem nicht authentifizierten Aufrufer nicht mehr, welche Access Keys existieren; vorsignierte URLs funktionieren, gelten höchstens eine Woche und werden vor ihrem eigenen Datum abgelehnt |
| v0.18.0 | die CI pinnt Go 1.27.1 statt `stable` |
| v0.18.1 | `fileshare check` warnt, wenn ein `oidc`-Block keine `domains` hat: [Der bloße Name beim Anbieter erreicht das lokale Konto gleichen Namens]({{< relref "/configuration/identity.md" >}}) |
| v0.19.0 | go-authn/directory v0.11.0: Ein `users "ldap"`-Block lehnt einen [unverschlüsselten Bind an eine andere Maschine]({{< relref "/configuration/identity.md" >}}) ab; Passwörter werden als Digests verglichen, in konstanter Zeit |
| v0.20.0 | [`local_names`]({{< relref "/configuration/identity.md" >}}): Die Namen des Anbieters sind nur dann lokale Namen, wenn der `oidc`-Block das sagt (Sicherheitsaudit F4) |
| v0.21.0 | [Volumes]({{< relref "/administration/volumes.md" >}}): Ein privilegierter `fileshare provisioner` legt ZFS-Datasets, btrfs-Subvolumes und XFS/ext4-Projekt-Quota-Verzeichnisse an, und die Admin-API stellt Freigaben daraus bereit; eine volle Verzeichnisfreigabe gibt auf jedem Protokoll dieselbe Antwort; `allowed_uids` des Admin-Sockets |
| v0.21.1 | eine [volle Freigabe]({{< relref "/administration/volumes.md#a-full-share" >}}) meldet das auch über SMB (`STATUS_DISK_FULL`) und NFS (`NFS3ERR_NOSPC` / `NFS3ERR_DQUOT`) |
| v0.22.0 | [`ssh_domains`]({{< relref "/protocols/sftp.md#certificates-meant-for-this-host-the-domain-grant" >}}): Ein SSH-Zertifikat wird nur dort akzeptiert, wo sein Domain-Grant (`ssh-domain-grant@core.aai.geant.org`, das SSH-CA-Profil von EuroHPC) diesen Host nennt, fail-closed; `ssh_accept_ungranted` lässt Zertifikate ohne Grant zu |
| v0.22.1 | go-filesystems/sftp v0.5.1: Ein [an eine Adresse gebundenes]({{< relref "/protocols/sftp.md#a-certificate-pinned-to-an-address" >}}) Zertifikat (`source-address`) wird von dieser Adresse aus unter `ssh_domains` akzeptiert, ebenso bei den Zertifikaten des Anbieters und von OpenPubkey; zuvor wurde es von jeder Adresse abgelehnt |
| v0.22.2 | nur Tests und Dokumentation: `source-address` wird von `::1` und von einer zweiten IPv4-Adresse (`127.0.0.2`) aus getestet, unter `ssh_domains` und mit einem OpenPubkey-Zertifikat; unter Linux schlägt mit `FILESHARE_REQUIRE_JUDGE` ein fehlender Judge fehl, statt übersprungen zu werden |
| v0.23.0 | ein [btrfs-Volume]({{< relref "/administration/volumes.md#the-size-a-client-sees" >}}) hat über NFS, SMB und WebDAV die Größe seiner Quota (go-filesystems/nfs v0.7.0, smb v0.5.0, webdav v0.3.0 melden die Größe bei jeder Abfrage); zuvor zeigte btrfs das ganze Dateisystem. Ein Server, dessen Freigaben aus der Admin-API kommen, hält beim Start nicht mehr an, wenn er NFS anbietet und noch keine Freigabe hat |
| v0.24.0 | schnelleres Lesen: Ein WebDAV-GET einer Verzeichnis- oder Volume-Freigabe geht über einfaches HTTP (nicht über TLS) mit `sendfile(2)` hinaus, NFS liest und schreibt in 1 MiB (rtmax/wtmax), und SMB-Clients lesen mehr als 64 KiB pro Anfrage (`CAP_LARGE_MTU`). Auf dem CI-Runner, eine 256-MiB-Datei: WebDAV 6,6 GB/s, SMB 0,84, NFS 1,47 (ein Client) |
| v0.24.1 | Sicherheit: Eine untätige NFS-Verbindung behält nicht mehr die 3 MiB ihres größten Aufrufs (24 untätige Verbindungen hielten 59 MiB); ein SMB-Frame-Header lässt den Server nicht mehr die angekündigten 8 MiB belegen, bevor die Bytes ankommen; eine SMB-Anfrage kann nicht mehr ein Credit für 4 GiB zahlen (go-filesystems/nfs v0.8.1, smb v0.6.1 und v0.6.2) |
| v0.25.0 | SFTP beantwortet `limits@openssh.com`, sodass OpenSSHs `sftp` bis zu 255 KiB liest (+25 %); eine Sitzung hält höchstens 1024 offene Handles (go-filesystems/sftp v0.6.0) |
| v0.26.0 | serverseitiges Kopieren bei jedem Protokoll, das es kennt: Ein WebDAV-`COPY`, ein SFTP-`copy-data` (OpenSSHs `sftp cp`) und ein SMB-COPYCHUNK (Explorer, Linux `copy_file_range`) werden auf dem Server ausgeführt, mit `copy_file_range(2)` zwischen Dateien des Hosts — ein Reflink auf btrfs und XFS, in der CI gemessen: 0 Byte belegt für eine 8-MiB-Kopie. Sicherheit: Ein WebDAV-`COPY` und jedes S3-`GET`/`HEAD` lesen nicht mehr die ganze Datei in den Speicher; S3 streamt Objekte jeder Größe. Korrektur: Der Sendfile-Weg für WebDAV-`GET` aus v0.24.0 griff nur bei schreibgeschützten Freigaben — eine Hülle verbarg ihn bei beschreibbaren; seit v0.26.0 greift er bei beiden |
| v0.27.0 | ACME: Das Zertifikat wird **beim Start** angefordert, nicht bei der ersten Verbindung – neuer Versuch nach 1 min, verdoppelt bis 1 h, während der Server weiter bedient; ein Client, der **kein SNI** sendet (Verbindung per IP-Adresse), erhält das Zertifikat der ersten Domain statt eines gescheiterten Handshakes (go-authn/servercert v0.5.0). [HARICA]({{< relref "/security/tls.md#harica-gant-tcs-which-account-and-caa" >}}): Nur ein Enterprise-**Admin**-Konto (OV) stellt ohne Challenge aus, und CAA muss `harica.gr` erlauben |
| v0.28.0 | die Admin-API wird auch [über HTTPS für OIDC-Tokens]({{< relref "/administration/_index.md#over-https-for-oidc-tokens" >}}) angeboten – Connect, gRPC-Web und gRPC auf einem Listener, eine Audience je Server, Aufrufer je Aussteller per Subject oder Gruppe benannt – der erste Schritt zu den Web- und nativen Oberflächen |
| v0.28.1 | Sicherheit: gebaut mit Go 1.27.2 und golang.org/x/net v0.60.0, die GO-2026-6617 (eine Race im HPACK-Encoder von HTTP/2, die einen Server abstürzen lassen konnte), GO-2026-6613, -6612, -6611, -6610 und -6603 beheben. Die Admin-API über HTTPS spricht HTTP/2. `go install` verlangt nun Go 1.27.2 und wechselt selbst dorthin |
| v0.29.1 | ein [Neuladen]({{< relref "/administration/reload.md" >}}) behandelt eine im Verzeichnis geleerte Gruppe wie eine gelöschte: Sie gewährt nichts, und die Hinweise des Neuladens sagen `group @x has no members: it grants nothing` (go-authn/directory v0.12.0, das eine leere Gruppe von einer fehlenden unterscheidet) |
| v0.29.2 | **Binaries für NetBSD (amd64) und OpenBSD auf arm64**: fileshare ließ sich unter NetBSD nicht bauen, weil awnumar/memcall v0.1.2, das es über memguard und OpenPubkey erhält, `MADV_DONTDUMP` verwendet, ein Flag, das NetBSD nicht hat. memguard v0.23.0 und memcall v0.4.0 beheben es upstream. Jede Release-Plattform wird nun bei jedem Pull-Request gebaut. Seit v0.29.1 enthält jedes Release ein statisches Binary pro Plattform, mit `SHA256SUMS` und einer Herkunftsbestätigung, auf seiner [Release-Seite](https://github.com/go-fileshare/fileshare/releases) |
| v0.29.0 | WebDAV: [ein `PROPFIND` auf die Wurzel listet die Freigaben]({{< relref "/protocols/webdav.md#the-root-and-uploads-in-pieces" >}}) (207; Tiefe infinity 403, Schreiben 405), sodass ein Dateimanager den ganzen Server einbinden kann; ein Upload kann in Stücken erfolgen, jedes `Content-Range` dort angehängt, wo das vorige endete (go-filesystems/webdav v0.6.0) — was der [Datei-Explorer]({{< relref "/administration/_index.md" >}}) braucht |
| v0.30.0 | go-authn/directory v0.14.0: ein [`users "ldap"`-Block]({{< relref "/configuration/identity.md" >}}) liest standardmäßig, was go-authn/authnd v0.11.0 veröffentlicht – Personen `(\|(objectClass=posixAccount)(objectClass=account)(objectClass=uidObject))`, Gruppen `(\|(objectClass=posixGroup)(objectClass=groupOfNames))`, wobei ein `member`-DN nur zählt, wenn er der DN einer Person ist, die die Personensuche geliefert hat. ⛔ Gegenüber dem Verzeichnis einer Einrichtung werden standardmäßig mehr Einträge gelesen; ein ausdrücklicher `user_filter` oder `group_filter` ändert sich nicht |
| v0.31.0 | [Verzeichnisse unter der Identität jeder Person]({{< relref "/configuration/as-each-person.md" >}}): `identity = "system"` und ein `identity`-Block; als root gestartet, startet `fileshare serve` einen Worker pro Person und Freigabe, mit ihrer uid, gid und ihren Gruppen, und bedient die Protokolle als `service_user`. Nur SFTP und WebDAV; uid 0, uids unter `min_uid` und `deny_uids` werden abgelehnt |
| v0.31.1 | Sicherheit: mit Go 1.27.3 gebaut, das GO-2026-6809 behebt (`crypto/x509`: `Certificate.Verify` wies bekannte kompromittierte Zwischenzertifikate nicht zurück); `govulncheck` meldete es als erreichbar. `go install` verlangt jetzt Go 1.27.3 und wechselt von selbst dorthin. Aktualisierte Abhängigkeiten |
| v0.31.2 | Release-Binaries werden mit `-w` statt `-s -w` gebaut: Die Symboltabelle bleibt erhalten, sodass `govulncheck -mode binary` auf einem heruntergeladenen Binary genau ist. Die Binaries sind 7 bis 10 % größer. Keine funktionale Änderung |
| v0.32.0 | [baut und läuft unter `GOOS=wasip1 GOARCH=wasm`](../operations/build-tags/#as-a-webassembly-container-wasip1) als WebAssembly-Container in der go-wasmcontainers-Engine: WebDAV lauscht über die WasmEdge-Sockets-Erweiterung (`stealthrocket/net/wasip1`). Build-Tags `nosql,noopenpubkey` (vollständig, 11,5 MB gzip) oder der reine WebDAV-Satz (6,5 MB gzip); die CI baut beide. Keine Signalbehandlung unter wasip1: Der Host beendet das Modul |
| v0.34.0 | Sicherheit, aus einem Audit: Das Öffnen einer Datei per SFTP auf einem Treiber ohne wahlfreien Zugriff (hfsplus, ntfs, xfs, apfs, btrfs, zfs, ufs) liest nichts; Handles auf dieselbe Datei teilen einen Schnappschuss, der beim letzten Schließen freigegeben wird; eine Datei über 64 MiB (oder jenseits von 512 MiB Schnappschüssen) wird abgelehnt, statt dass jedes Handle eine eigene Kopie hielt (64 Handles auf einer 8-MiB-Datei: 537 MB belegt, jetzt 8,4 MB); go-filesystems/nfs v0.10.0 (ein READ einer solchen Datei über 64 MiB antwortet `NFS3ERR_IO`, ein teilweises `SETATTR` des Besitzers setzt die andere Kennung nicht mehr auf 0). Das Portal v0.4.0 beendet bei der Abmeldung die Sitzung für jede Kopie ihres Cookies (Seite Administration, „Abmeldung“) |
| v0.36.0 | Die sieben Treiber ohne wahlfreien Zugriff (hfsplus, ntfs, xfs, apfs, btrfs, zfs, ufs) lesen jetzt bereichsweise: ein SFTP-Öffnen oder ein NFS-READ liest nur die Extents seines Fensters (Löcher als Nullen), sodass eine Datei über 64 MiB gelesen wird, die v0.34.0 ablehnte (ein READ bei 66 MiB einer 72-MiB-Datei belegt 0 bis 5,5 MB statt 75 bis 538 MB); go-filesystems/nfs v0.11.1. Die 64-MiB-Grenzen bleiben das Sicherheitsnetz für einen Treiber ohne bereichsweises Lesen |
| v0.37.0 | go-filesystems/ntfs v0.4.1: auch ein komprimierter (LZNT1) Strom eines echten NTFS-Volumes wird Einheit für Einheit gelesen, nicht beim ersten Lesen ganz; was ein Lesen belegt, ist durch sein Fenster begrenzt |
| v0.38.0 | NFS führt Pfadoperationen für Verzeichnisfreigaben nebenläufig aus; go-filesystems/sftp v0.11.0, go-filesystems/nfs v0.12.0 |
| v0.39.0 | die tatsächlichen Zeitstempel jeder Datei werden ausgeliefert (go-filesystems/interface v0.6.0 `TimesReader`) |
| v0.40.0 | Tests für die SSH-Brücke, die KRL nach ID, Schlüssel und Autorität sowie die Gültigkeit von Zertifikaten; Abhängigkeits-Updates |
| v0.41.0 | go-filesystems/smb v0.10.0: die von einem SMB-Client gesetzten Zeitstempel werden übernommen |
| v0.42.0 | `UnstorableTimes` von smb ist auf einer Freigabe als `unstorable_times` sichtbar |
| v0.43.0 | FAT- und exFAT-Image-Freigaben speichern die von einem Client gesetzten Zeitstempel; go-filesystems/fat32 v0.13.0, exfat v0.6.0, hfsplus v0.8.0 |
| v0.44.0 | beschreibbare HFS+-Image-Freigaben werden zum Schreiben geöffnet (go-filesystems/hfsplus v0.9.0) |
| v0.45.0 | ein vom Betriebssystem eingehängtes Image wird schreibgeschützt ausgeliefert |
| v0.45.1 | HFS+-Images werden nur beschrieben, wenn eine Freigabe es ausdrücklich verlangt: `hfsplus_writable_max` ist standardmäßig `0` |
| v0.46.0 | go-filesystems/hfsplus v0.11.0: HFS+ wird über den eigenen Deskriptor der Freigabe an Ort und Stelle geschrieben, die ausdrückliche Zustimmung bleibt nötig; ein Reload öffnet ein HFS+-Image neu, wenn die Zustimmung ändert, ob es beschrieben wird |
| v0.47.0 | go-filesystems/hfsplus v0.12.0 und die Option `hfsplus_durability` je Freigabe (`strict`, der Standard, `mounted` oder `lazy`), die nur für beschreibbare HFS+-Image-Freigaben gilt; ein unbekannter Wert wird beim Laden der Konfiguration abgelehnt; ein Reload übernimmt eine geänderte Stufe, sobald die neue Freigabenliste ausgeliefert wird |
| v0.48.0 | der Flush eines Clients erreicht das Medium: SMB FLUSH (go-filesystems/smb v0.11.0), NFS COMMIT und WRITE mit DATA_SYNC oder FILE_SYNC (go-filesystems/nfs v0.14.0) sowie SFTP `fsync@openssh.com` (go-filesystems/sftp v0.13.0) synchronisieren das Volume hinter der Freigabe. Eine fehlgeschlagene Synchronisierung schlägt weiter fehl, bis das Image neu geöffnet wird. WebDAV und S3 kennen keine Flush-Anfrage |
| v0.48.1 | ein fehlgeschlagenes Sync auf einem positionsbasierten Dateihandle (fat32, exfat, ext4) bleibt am Image haften: jedes spätere Sync auf diesem Image liefert den Fehler, bis die Freigabe neu geöffnet wird, sodass einem Client nach einem Fehler nie gemeldet wird, seine Daten seien dauerhaft |
| v0.49.0 | ein SFTP `fsync@openssh.com` synchronisiert nur die Freigabe, die die Datei des Handles enthält (go-filesystems/sftp v0.15.0); früher synchronisierte es jede Freigabe, die die Person beschreiben darf; ein ausgefallenes Volume lässt nur die fsyncs seiner eigenen Dateien fehlschlagen. Die `go`-Direktive ist jetzt 1.27.4 (GO-2026-6859 in `net/http`) |
| v0.49.1 | die Stufe `hfsplus_durability` wird gesetzt, bevor ein Reload ausgeliefert wird, und ein abgelehnter Reload lässt die Stufe unverändert; eine fehlgeschlagene Stufenänderung wird mit ihrer Folge protokolliert (die Freigabe nimmt bis zur Wiedereröffnung keine Schreibzugriffe an) |
| v0.49.2 | die Gründe dafür, dass das Schreiben von HFS+ ausdrücklich freigegeben werden muss, entsprechen jetzt den Messungen: ein dauerhafter kleiner Schreibvorgang ist bei der Standardstufe etwa 2,5-mal langsamer als der eigene Treiber von macOS und 1,6-mal bei `hfsplus_durability = "mounted"` (gemessen mit go-filesystems/hfsplus v0.12.2) |
| v0.50.0 | SMB wird mit Kerberos aus dem Block `kerberos` ausgeliefert, und `ntlm = false` wird akzeptiert; die Keytab muss eine reguläre Datei mit dem Eigentümer und Modus sein, die das README nennt, und die Identität stammt aus dem Ticket; S3: STS `AssumeRoleWithWebIdentity` und temporäre Zugangsdaten |
| v0.50.1 | kerberos: eine Person braucht hier keine Zugangsdaten, und ein Name darf ein `@` enthalten |
| v0.51.0 | SMB 3.1.1 wird über QUIC ausgeliefert; ein nächtlicher Workflow fuzzt jedes Ziel; die Tests, die pkg/sftp importieren, bleiben aus dem wasip1-Testbuild heraus |
| v0.52.0 | SMB-Signierung und -Verschlüsselung werden standardmäßig von jedem Client verlangt, außer auf einer Loopback-Adresse; `require_signing` und `require_encryption` setzen diese Vorgabe außer Kraft |
| v0.52.1 | die Gegenstelle wird über go-authn/peercred gelesen |
| v0.52.2 | der Wrapper für die Image-Sperre stammt aus go-filesystems/lockedfs |
| v0.52.3 | go-filesystems/exfat v0.9.0 |
| v0.53.0 | LXC-Container und NFS-Parallelität sind dokumentiert; das isolierte Kind behält seinen serve-Block; WebDAV-Basic-Rateversuche werden gedrosselt; das Admin-OIDC verlangt `at+jwt`-Token; ein `oidc`-Block, der WebDAV oder STS bedient, muss `client_id` angeben, sonst wird die Konfiguration abgelehnt |
| v0.53.1 | das README nennt die Abwägungen der Drosselung genau; Wartende ohne Platz sind je Name begrenzt, und die Obergrenze der Auffüllung ist genau angegeben; die CI-Werkzeuge werden aus Nebenmodulen unter `tools/` gelesen |
| v0.54.0 | NFS wechselt zu go-filesystems/nfs v0.19.0: ein HandleState je Prozess und eine Export-Identität je Freigabe |
| v0.54.1 | nfs weigert sich, eine Freigabe zu exportieren, deren Export-Identität nie gezogen wurde; `cli_test` übergibt cobra nie eine nil-Argumentliste |
| v0.54.2 | go-filesystems/nfs v0.19.3 |
| v0.54.3 | go-filesystems/nfs v0.20.0 |
| v0.54.4 | der Starter hält den Deskriptor eines Workers offen, bis das Front den Empfang bestätigt; ein Front, das den Worker nicht empfangen konnte, meldet dies, und der Starter fährt mit der nächsten Anfrage fort; ein abgelehnter Empfang wird nur unter macOS wiederholt |

{{< callout type="warning" >}}
**Wenn Sie NFS bereitstellen, aktualisieren Sie auf v0.54.2 oder neuer**

Frühere Versionen, die NFS bereitstellen, benötigen eine Version von go-filesystems/nfs mit veröffentlichten Sicherheitshinweisen:

- v0.53.1 und früher: [GHSA-rrww-jg3c-wrr2](https://github.com/go-filesystems/nfs/security/advisories/GHSA-rrww-jg3c-wrr2) (hoch, behoben in nfs v0.17.0)
- v0.54.1 und früher: [GHSA-x7r7-xfm5-hhgr](https://github.com/go-filesystems/nfs/security/advisories/GHSA-x7r7-xfm5-hhgr) (mittel, behoben in nfs v0.19.3)
- nur v0.54.0 und v0.54.1: [GHSA-pg28-mjwc-p666](https://github.com/go-filesystems/nfs/security/advisories/GHSA-pg28-mjwc-p666) (niedrig, behoben in nfs v0.19.1)

fileshare v0.54.2 benötigt nfs v0.19.3 und enthält alle drei Korrekturen; v0.54.3 wechselt zu nfs v0.20.0.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrade auf v0.21.0**

Eine **volle Verzeichnisfreigabe** antwortet anders. `EDQUOT` (eine Quota) und
`ENOSPC` sind jetzt ein einziger Fehler, „no space left on device (the share is full)",
auf jeder Verzeichnisfreigabe, nicht nur auf Volumes: Ein `EDQUOT`, das bei WebDAV
`500` und bei NFS `NFS3ERR_IO` war, ist jetzt `507` und `NFS3ERR_NOSPC`, und der Text bei SFTP
ist dieser Satz, ohne den Pfad. SMB antwortet weiterhin mit „Zugriff verweigert". Siehe
[eine volle Freigabe]({{< relref "/administration/volumes.md#a-full-share" >}}).
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrade auf v0.20.0**

Die `alice` des Anbieters erhält nicht mehr die Freigaben der lokalen `alice`. Eine Installation,
deren Namen beim Anbieter ihre lokalen Namen sind, ergänzt `local_names = true` im
`oidc`-Block (und setzt `domains`); der Server protokolliert diese Zeile für jeden Namen,
den er mangels dieser Einstellung ablehnt.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrade auf v0.19.0**

Ein `users "ldap"`-Block, der ohne `start_tls = true` auf `ldap://` einer anderen Maschine
zeigt, **startet nicht mehr**: Verwenden Sie `ldaps://` oder StartTLS.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrade auf v0.17.0**

Eine Konfiguration mit einer Freigabe innerhalb einer anderen, zwei Freigaben auf einer Quelle
oder einer Zugangsdatei (`authorized_keys_file`, `dsn_file`, `bind_password_file`,
die `ca_file` von `ssf`) innerhalb einer Freigabe **startet nicht mehr**; der Fehler nennt
die Freigabe und den Pfad.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrade über v0.9.0 hinaus**

Eine Konfiguration, die WebDAV ohne TLS auf einer Adresse bereitstellt, die andere Maschinen
erreichen können, und bei der sich jemand authentifizieren muss, **startet nicht mehr**. Ergänzen Sie `tls = true`
und einen `tls`-Block, oder `plaintext = true` hinter einem Proxy, der TLS terminiert. Siehe
[TLS]({{< relref "/security/tls.md#webdav-is-not-served-in-the-clear" >}}).
{{< /callout >}}

## Geprüft {#verified}

Dies sind Dinge, die ein Client, den dieses Projekt nicht geschrieben hat, tatsächlich tun musste, keine
Behauptungen über den Code.

- **macOS** hängt eine Freigabe über SMB ein, während `curl` über WebDAV in dasselbe Image
  schreibt, und liest zurück, was WebDAV geschrieben hat. Bobs WebDAV-Schreibzugriff auf eine Freigabe,
  die er nur lesen darf, ergibt `403`; ein falsches Passwort ergibt `401`.
- **go-smb2** – ein Client, den dieses Projekt nicht geschrieben hat – führt in der CI unter `-race` zwanzig
  gleichzeitige Lesezugriffe über SMB aus, während zwanzig über WebDAV laufen.
- Die Zugriffsregeln werden **über jedes Protokoll** geprüft statt nur in der
  Konfiguration: alice schreibt und bob nicht, über SMB und über WebDAV,
  und NFS wird die Freigabe gar nicht erst angeboten.
- SFTP-Zertifikate werden gegen den **eigenen Client von OpenSSH** geprüft, der denselben
  Schlüssel auch ablehnt, sobald sein Zertifikat beiseitegelegt wird.
- NFS-Identitäten aus Zertifikaten wurden mit einem **echten Linux-Client**
  (Kernel 6.17, ktls-utils 0.9) in der CI von go-filesystems/nfs gemessen – so wurden
  [`MNT` im Klartext und die Fallstricke von `tlshd`]({{< relref "/security/nfs-certificates.md#measured-with-a-real-linux-client" >}})
  gefunden.
- Die unsignierte Form der KRL ist eine Messung: OpenSSH 9.6 und 10.3 lesen eine signierte
  KRL und überspringen die Signatur (go-authn/krl, gegen beide).
- **Die Interop-Strecke von go-authn/bridge** ([#12](https://github.com/go-authn/bridge/pull/12),
  [#17](https://github.com/go-authn/bridge/pull/17)) prüft fileshare v0.13.0
  gegen die echte Bridge: die KRL, die CRL über NFS, über Shared Signals widerrufene
  WebDAV-Tokens, ein per Scope deaktivierter IdP und opkssh über Shared Signals.

## Noch nicht {#not-yet}

**Schreibzugriffe über S3.** `PUT` und `DELETE` antworten mit 403. Die Bibliothek kann schreiben, aber
eine Freigabe, die eine Person nur lesen darf, muss an derselben Stelle ablehnen wie SFTP, und
das ist nicht verdrahtet. Ablehnen ist besser als ein halb geschriebenes Objekt.

**`--isolate` mit einem `admin`- oder einem `metrics`-Block.** Abgelehnt: Es gibt keinen einzelnen
Prozess, auf den eine Änderung über die API angewendet werden könnte. Siehe
[ein Prozess pro Protokoll]({{< relref "/operations/isolation.md#not-with-an-admin-or-a-metrics-block-yet" >}}).

**Eine Person pro Benutzer auf einem gemeinsam genutzten Linux-NFS-Client, aus einem Zertifikat.** Ein Linux-Client
bindet das Zertifikat an einen Mount, sodass jeder Benutzer des Mounts die Person ist, die es
nennt. Das ist eine Eigenschaft des Clients, und die Antwort dort ist
`sec=krb5`. Siehe [was es nicht zusichern kann]({{< relref "/security/nfs-certificates.md#what-it-cannot-promise" >}}).

[S3 selbst]({{< relref "/protocols/s3.md" >}}) ist ausgeliefert: Eine Freigabe ist ein Bucket, bereitgestellt über
denselben Baum pro Benutzer, den SFTP verwendet.

## Gemessen, und als gemessen ausgewiesen {#measured-and-stated-as-measured}

Aussagen auf diesen Seiten, die Absicherung oder Messung sind statt
Reproduktionen eines Fehlers, und die auch im Quellcode so formuliert sind:

- Acht Goroutinen, die unter `-race` über einen nicht umhüllten fat32-Treiber schreiben,
  erzeugen heute keinen Race. Die [gemeinsame Sperre]({{< relref "/operations/locking.md" >}}) ist eine Absicherung
  eines Vertrags – `go-filesystems/interface` sichert nichts über gleichzeitige
  pfadbasierte Aufrufe zu –, keine Korrektur eines beobachteten Fehlers.
- Die [Größen nach Build-Tag]({{< relref "/operations/build-tags.md" >}}) wurden gemessen, einschließlich der
  13,2 MB, die `hashicorp/go-plugin` allein kostet – das gab den Ausschlag
  gegen ein Plugin-Framework –, und der 11,7 MB, die gRPC kostet, seit die Admin-API
  es mitbringt; deshalb gibt es `nogrpc`.
- Eine eigene Zertifikatserweiterung für Gruppen-Tags wurde entworfen und gegen den X.509-Parser von Go
  **gemessen**, der das ganze Zertifikat ablehnte; die Gruppen
  reisen stattdessen als [Tag-URIs]({{< relref "/security/nfs-certificates.md#what-the-certificate-carries" >}}).
