---
title: "localshare"
weight: 20
description: "Servir une image disque ou un conteneur déverrouillé en SMB sur la boucle locale, avec un compte neuf par partage, et le monter sans dialogue."
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
montre une image disque, ou un conteneur chiffré déverrouillé, dans le
gestionnaire de fichiers : il la sert en SMB sur l'interface de bouclage avec
un compte neuf par partage, et la monte via
[automount]({{< relref "/libraries/automount.md" >}}) sans dialogue. C'est la
moitié générique du paquet `share` de theca. Cette page est écrite à partir de
son [README](https://github.com/go-fileshare/localshare/blob/main/README.md) ;
en cas de différence, le dépôt fait foi.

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

- **Propriété.** `ServeDevice` ne ferme jamais le périphérique (un
  `volume.Borrowed` n'a pas de `Close`) et refuse ce qui n'est pas exFAT avec
  `ErrNoFilesystem`. `Serve` possède le système de fichiers reçu.
- **Arrêt ordonné.** `Stop` démonte d'abord (30 s), puis ferme le serveur SMB,
  puis le système de fichiers.
- **Identifiants.** Un compte et un mot de passe aléatoire de 24 octets par
  partage. Le mot de passe est un `[]byte`, ne sort que par le puits
  `Credential`, n'est donné au serveur que sous forme de hachage NT, et est
  effacé au retour de `Serve`. Il n'y a pas d'accesseur de mot de passe.
- **Politique.** Signature toujours exigée ; avec `Network`, chiffrement
  aussi. Sans `Network`, seules les adresses de bouclage sont servies
  (`CheckAddr`).
- **Commit.** `Commit` s'exécute tous les `Every` ; un échec termine le partage.
- **Révéler.** `s.Reveal()` ouvre le point de montage dans le gestionnaire de
  fichiers (`ErrNotMounted` si le partage n'était pas monté ou après `Stop`).
  `s.RevealPassword(func(pw []byte) { ... })` remet à une fonction une copie du
  mot de passe, pour un bouton « afficher le mot de passe », et l'efface au
  retour ; la copie propre du partage est effacée à `Stop`, et la fonction
  n'est plus appelée ensuite.

Sur un Mac, trois images exFAT servies et montées en même temps sont
apparues dans `/Volumes` en environ 0,8 s chacune (machine chargée, ce n'est
pas un benchmark).
