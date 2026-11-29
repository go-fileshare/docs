---
title: "localshare"
weight: 20
description: "Servir una imagen de disco o un contenedor desbloqueado por SMB en loopback, con una cuenta nueva por recurso, y montarlo sin diálogo."
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
muestra una imagen de disco, o un contenedor cifrado desbloqueado, en el
gestor de archivos: la sirve por SMB en la interfaz de loopback con una cuenta
nueva por recurso, y la monta con
[automount]({{< relref "/libraries/automount.md" >}}) sin diálogo. Es la mitad
genérica del paquete `share` de theca. Esta página está escrita a partir de su
[README](https://github.com/go-fileshare/localshare/blob/main/README.md); si
difiere del repositorio, manda el repositorio.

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

- **Propiedad.** `ServeDevice` nunca cierra el dispositivo (un
  `volume.Borrowed` no tiene `Close`) y rechaza lo que no es exFAT con
  `ErrNoFilesystem`. `Serve` es dueño del sistema de archivos recibido.
- **Parada ordenada.** `Stop` desmonta primero (30 s), luego cierra el
  servidor SMB y después el sistema de archivos.
- **Credenciales.** Una cuenta y una contraseña aleatoria de 24 bytes por
  recurso. La contraseña es un `[]byte`, solo sale por el sumidero
  `Credential`, el servidor solo recibe su hash NT, y se borra cuando `Serve`
  vuelve. No hay acceso a la contraseña.
- **Política.** Firma siempre; con `Network`, también cifrado. Sin `Network`
  solo se sirven direcciones de loopback (`CheckAddr`).
- **Commit.** `Commit` se ejecuta cada `Every`; un fallo termina el recurso.
- **Mostrar.** `s.Reveal()` abre el montaje en el gestor de archivos
  (`ErrNotMounted` si no estaba montado o tras `Stop`).
  `s.RevealPassword(func(pw []byte) { ... })` entrega a una función una copia
  de la contraseña para un botón «mostrar contraseña» y la borra al volver; la
  copia propia del recurso se borra en `Stop`, y después la función ya no se
  llama.

En un Mac, tres imágenes exFAT servidas y montadas a la vez aparecieron en
`/Volumes` en unos 0,8 s cada una (máquina cargada, no es un benchmark).
