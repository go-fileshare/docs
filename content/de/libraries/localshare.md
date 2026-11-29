---
title: "localshare"
weight: 20
description: "Ein Disk-Image oder einen entsperrten Container per SMB auf Loopback bereitstellen, mit frischem Konto je Freigabe, und ohne Dialog einhängen."
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
zeigt ein Disk-Image oder einen entsperrten verschlüsselten Container im
Dateimanager: Es stellt es per SMB auf der Loopback-Schnittstelle mit einem
frischen Konto je Freigabe bereit und hängt es über
[automount]({{< relref "/libraries/automount.md" >}}) ohne Dialog ein. Es ist
die generische Hälfte des Pakets `share` von theca. Diese Seite entstand aus
dem [README](https://github.com/go-fileshare/localshare/blob/main/README.md);
bei Abweichungen gilt das Repository.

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

- **Besitz.** `ServeDevice` schließt das Gerät nie (ein `volume.Borrowed` hat
  kein `Close`) und weist Nicht-exFAT mit `ErrNoFilesystem` ab. `Serve`
  besitzt das übergebene Dateisystem.
- **Geordnetes Stoppen.** `Stop` hängt zuerst aus (30 s), schließt dann den
  SMB-Server, dann das Dateisystem.
- **Zugangsdaten.** Je Freigabe ein zufälliges Konto und ein zufälliges
  24-Byte-Passwort. Das Passwort ist ein `[]byte`, gelangt nur über die
  `Credential`-Senke nach außen, geht nur als NT-Hash an den Server und wird
  beim Rückkehr von `Serve` gelöscht. Es gibt keinen Passwort-Zugriff.
- **Richtlinie.** Signierung immer; mit `Network` auch Verschlüsselung. Ohne
  `Network` nur Loopback-Adressen (`CheckAddr`).
- **Commit.** `Commit` läuft alle `Every`; ein Fehler beendet die Freigabe.
- **Anzeigen.** `s.Reveal()` öffnet den Mount im Dateimanager
  (`ErrNotMounted`, wenn nicht eingehängt oder nach `Stop`).
  `s.RevealPassword(func(pw []byte) { ... })` übergibt einem Callback eine
  Kopie des Passworts für eine Schaltfläche „Passwort anzeigen“ und löscht sie
  nach der Rückkehr; die eigene Kopie der Freigabe wird bei `Stop` gelöscht,
  danach wird der Callback nicht mehr aufgerufen.

Auf einem Mac erschienen drei gleichzeitig bereitgestellte exFAT-Images in
etwa 0,8 s je Image in `/Volumes` (belastete Maschine, kein Benchmark).
