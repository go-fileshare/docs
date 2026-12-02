---
title: "Betrieb in LXC"
weight: 40
description: "Ein ZFS-Dataset per NFS aus fileshare in einem LXC-Container freigeben: was funktioniert, der NFS-Client-Mount, Besitzer und idmap sowie die Grenzen."
tags: [betrieb, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**Aus einem Code-Review abgeleitet, nicht aus einem Lauf**

Nichts davon wurde in einem Container ausgeführt, und die CI testet fileshare nicht
in LXC. Es stammt aus dem Lesen des Codes von fileshare und von
[go-filesystems/nfs](https://github.com/go-filesystems/nfs) im Vergleich mit den
Handbuchseiten `lxc.container.conf(5)`, `user_namespaces(7)` und `zfs-zone(8)`.
Mit **erwartet** markierte Punkte sind Schlussfolgerungen, keine Beobachtungen.
{{< /callout >}}

## Was funktioniert {#what-works}

| Konfiguration | Urteil |
|---|---|
| Unprivilegierter Container, ZFS-Dataset vom Host per **Bind-Mount**, eine einfache `directory`-Freigabe | Funktioniert. |
| Privilegierter Container, derselbe Bind-Mount | Funktioniert. Keine uid-Verschiebung, schwächere Isolation. |
| Dataset in den Container **delegiert**, mit dem [zfs-Provisioner]({{< relref "/administration/volumes.md" >}}) darin | Nicht getestet und in einem unprivilegierten Container wahrscheinlich blockiert. Betreiben Sie den Provisioner stattdessen auf dem Host (siehe unten). |

## Warum ein per Bind-Mount eingehängtes Verzeichnis nichts Besonderes braucht {#why-a-bind-mounted-directory-needs-nothing-special}

- NFS wird im Userspace von go-filesystems/nfs auf Port 2049 bedient. Das liegt über
  1024, also ist keine Capability nötig.
- MOUNT und NFS teilen sich Port 2049. Es gibt **kein rpcbind und keinen Port 111**
  und keinen NLM (Network Lock Manager).
- Ein einfaches Verzeichnis zu bedienen braucht keine xattrs, ACLs, inotify,
  `mknod` oder `O_DIRECT`. fileshare selbst verwendet weder seccomp noch `unshare`
  oder `chroot`.
- NFS-Dateihandles werden aus dem Pfad abgeleitet, nicht aus dem Inode, daher ist
  ein Bind-Mount unproblematisch.
- [`--isolate`]({{< relref "/operations/isolation.md" >}}) ist ein einfaches Fork
  und Exec, das den Listener an das Kind weiterreicht.

## Der Client-Mount {#the-client-mount}

Es gibt weder Portmapper noch Lock-Manager, daher nennt der Client den Port und
schaltet das Locking ab:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## Besitzer: die eine Voraussetzung {#ownership-the-one-requirement}

Jede NFS-Operation läuft unter der **einen uid** von `fileshare serve`: die uid, die
ein Client in seinen AUTH_SYS-Anmeldedaten sendet, wird ignoriert. Identität pro
Person gibt es nur bei SFTP und WebDAV.

In einem unprivilegierten Container erscheinen Dateien, die einer Host-uid gehören,
die der Container nicht abbildet, als `65534`, und Schreibzugriffe schlagen mit
`EACCES` fehl. Es gibt zwei Abhilfen:

- auf dem Host das Dataset mit `chown -R` auf `100000 + <uid des Dienstes im
  Container>` setzen; oder
- die besitzende uid mit `lxc.idmap` direkt durchreichen.

Ein Beispiel, das uid und gid 1000 durchreicht und alles andere um 100000
verschiebt, in der Konfiguration des Containers:

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

Der Host braucht außerdem `root:1000:1` in `/etc/subuid` und in `/etc/subgid`.
Starten Sie `fileshare serve` im Container als Nicht-root-Benutzer, dem der Baum
gehört. Die Weigerung, als root zu laufen, gilt nur für
[bereitgestellte Volumes]({{< relref "/administration/volumes.md" >}}), nicht für
eine Verzeichnisfreigabe.

## Provisioner: auf dem Host lassen {#provisioner-keep-it-on-the-host}

Der Provisioner öffnet `/dev/zfs`, legt Datasets mit einem `refquota` an und ruft
`mount(2)` direkt auf. In einem User-Namespace setzt das ein delegiertes Dataset
voraus (`zoned=on` und `zfs zone`, siehe `zfs-zone(8)`), und laut Handbuch kann eine
Quota-Eigenschaft nicht aus einem User-Namespace heraus geändert werden.

Die Empfehlung lautet daher, `fileshare provisioner` auf dem Host und nur
`fileshare serve` im Container zu betreiben, mit den per Bind-Mount eingehängten
Volumes. Die `client_uid` des Provisioners ist dann die **hostseitige** uid des
Dienstbenutzers des Containers (im obigen Beispiel mit einer Verschiebung um 100000
`101000`). Das ist **erwartet**, weil `SO_PEERCRED` uids über Namespaces hinweg
übersetzt; geprüft wurde es nicht.

## NFS-Leistung: Parallelität {#nfs-performance-parallelism}

Das gilt für NFS in jeder Umgebung, nicht nur in LXC.

**Clientseitig.** Fordern Sie unter Linux mehrere TCP-Verbindungen und
Übertragungen von 1 MiB an:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N` öffnet N TCP-Verbindungen zum Server (Linux erlaubt höchstens 16).
1 MiB ist die maximale READ-Größe des Servers und zugleich der Linux-Standard für
`rsize` und `wsize`. Das Test-Harness von fileshare vergleicht `nconnect=1`, `4` und
`8`; starten Sie es mit:

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**Serverseitig.** Die Standardwerte der NFS-Bibliothek: bis zu 32 gleichzeitige
Aufrufe pro Verbindung, 128 im gesamten Server und 1024 Verbindungen. 128 / 32 = 4,
also füllen vier Verbindungen das serverweite Budget bereits aus. `nconnect` über 4
hilft nur, solange andere Clients untätig sind, und mehrere Clients mit
`nconnect=8` teilen sich dieselben 128 Aufrufe.

**Welche Freigaben Aufrufe parallel ausführen.** Verzeichnisfreigaben des Hosts
werden mit nebenläufigen Pfadoperationen exportiert, sodass sich READs und WRITEs
überlappen. Freigaben von Datenträger-Images (die Treiber für ext4, btrfs und
andere) werden durch eine Sperre serialisiert, siehe
[ein Image, eine Sperre]({{< relref "/operations/locking.md" >}}); Parallelität
hilft ihnen nicht.

**Heute nicht konfigurierbar.** fileshare bietet keine Einstellung für diese
Server-Grenzen.

## Aktuelle Grenzen {#current-limits}

- NFS-Clients sehen jede Datei als im Besitz von uid und gid 0, egal wem sie gehört.
- Ein `chown` von einem Client schlägt mit `EPERM` fehl.
- Der Provisioner in einem User-Namespace ist nicht getestet.
