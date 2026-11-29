---
title: "automount"
weight: 10
description: "Eine SMB-Freigabe ohne Passwortdialog im Dateimanager des Betriebssystems einhängen und wieder aushängen."
---

[go-fileshare/automount](https://github.com/go-fileshare/automount) v0.2.0
hängt eine SMB-Freigabe **ohne jeden Passwortdialog** im Dateimanager des
Betriebssystems ein und wieder aus. Es ist eine kleine Fassade in reinem Go
(ohne cgo) über drei vorhandenen Backends. Diese Seite ist aus seiner
[README](https://github.com/go-fileshare/automount/blob/main/README.md)
geschrieben; wo sie vom Repository abweicht, gilt das Repository.

| System | Backend | Was erscheint |
|---|---|---|
| macOS | [go-macos/netfs](https://github.com/go-macos/netfs) (NetFS, `NoUI`) | ein Volume unter `/Volumes`, in der Finder-Seitenleiste |
| Linux (GNOME) | [go-freedesktop/gvfs](https://github.com/go-freedesktop/gvfs) (beantwortet GVfs' eigenes `AskPassword`) | ein gvfs-Ort, in Dateien |
| Windows | [go-mswin/win32](https://github.com/go-mswin/win32) (`MSFT_SmbMapping.Create`, jeder TCP-Port, Standardbenutzer) | ein Laufwerksbuchstabe, in „Dieser PC“ |

Jedes andere GOOS lässt sich kompilieren und antwortet `automount.ErrUnsupported`.

```go
u, _ := url.Parse("smb://127.0.0.1:4455/theca")
m, err := automount.Mount(ctx, automount.Share{URL: u, User: "alice", Password: pw}, automount.Options{})
if err != nil { /* errors.Is(err, netfs.ErrAuth) etc. */ }
fmt.Println(m.Path())   // /Volumes/theca, Z:\, /run/user/1000/gvfs/...
defer m.Unmount(ctx)
```

`Mount` lehnt vor dem Zugriff auf das Betriebssystem ab: eine leere oder
nicht-`smb`-URL, einen fehlenden Host oder eine fehlende Freigabe, eine Freigabe
mit Unterpfad, einen ungültigen Port, Benutzerangaben in der URL, ein ungültiges
oder belegtes Windows-Laufwerk und `ReadOnly`, wo es sich nicht einhalten lässt
(nur macOS). Das Passwort gelangt nie in einen Argumentvektor, die Umgebung, eine
URL, eine Fehlermeldung oder ein Protokoll.

## Im Dateimanager anzeigen {#reveal}

`m.Reveal()` öffnet `Path()` im Dateimanager: `open -- Pfad` (Finder) unter
macOS, `xdg-open` (oder `gio open`) unter Linux, `explorer.exe` unter Windows.
Es startet das Hilfsprogramm und kehrt zurück, ohne auf das Fenster zu warten.
Der Befehl ist ein Argumentvektor, nie eine Shell-Zeile: Ein Pfad mit
Leerzeichen oder Anführungszeichen ist ein einziges Argument, und ein
führendes `-` kann keine Option werden (`--` unter macOS, `./` unter Linux;
Windows weist einen Pfad ab, der mit `/` oder `-` beginnt). Fehlt das
Hilfsprogramm, ist das ein Fehler, und `Reveal` nach `Unmount` liefert
`automount.ErrNotMounted`.

Nur unter macOS 27 gemessen (ein Finder-Fenster auf einem Verzeichnis namens
`a b'c-d`); die Argumentvektoren für Linux und Windows sind per Test geprüft,
nicht ausgeführt.

Der Volume-Name ist keine Option von `Mount`: macOS benennt das Volume nach
der Freigabe in der URL (`smb://host/theca` ergibt `/Volumes/theca`, und ein
numerisches Suffix wie `theca-1`, wenn der Name belegt ist); den Namen wählt
also der Aufrufer mit dem Freigabenamen.

## Gemessen, und wo {#measured}

- **macOS 27.2.1 (arm64): gemessen.** Der SMB-Server von
  [go-filesystems/smb](https://github.com/go-filesystems/smb) läuft im
  Testprozess auf `127.0.0.1:<zufälliger Port>`; die Fassade hängt ihn ein, eine
  Datei wird über `Path()` gelesen und geschrieben, `Unmount` entfernt das Volume.
  Ein falsches Passwort scheitert mit `netfs.ErrAuth`.
- **Linux (Ubuntu 24.04, gvfs 1.54.4): gemessen** in einer Sitzung ohne Bildschirm
  (`dbus-run-session`, gvfsd, gvfsd-smb und gvfsd-fuse): dieselbe Abfolge wie unter
  macOS, ein falsches Passwort führt zu `gvfs.ErrAuthFailed`. Nicht gemessen: eine
  echte GNOME-Desktop-Sitzung. Der Lauf fand einen Fehler in
  go-freedesktop/gvfs v0.1.0 (`/` als Pfad, wenn gvfs-fuse die Sitzung nicht
  bedient), behoben in v0.1.1; dann ist `Path()` die `smb://`-URI, die GIO öffnen
  kann, `os`-Aufrufe nicht.
- **Windows 11 25H2 (arm64, QEMU): gemessen als Standardbenutzer und als
  Administrator** (v0.1.2 ergänzt den Lauf als Standardbenutzer): ein falsches
  Passwort führt zu `*win32.SMBPortError`, `Z:` wird zugeordnet, Lesen und
  Schreiben darüber, Aushängen, `Z:` ist weg. Nicht gemessen: das Erscheinen des
  Buchstabens unter „Dieser PC“ im Explorer (eine ssh-Anmeldung hat ihre eigene
  Anmeldesitzung, die Prüfung läuft über `os`-Aufrufe).

Es wird von [theca](https://github.com/go-theca/theca) `serve --mount` verwendet.
