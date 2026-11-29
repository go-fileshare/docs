---
title: "localshare"
weight: 20
description: "Serve a disk image or an unlocked container over SMB on loopback, with a fresh account per share, and mount it with no dialog."
---

[go-fileshare/localshare](https://github.com/go-fileshare/localshare) v0.2.0
shows a disk image, or an unlocked encrypted container, in the file manager:
it serves it over SMB on the loopback interface with a fresh account per
share, and mounts it through [automount]({{< relref "/libraries/automount.md" >}})
with no dialog. It is the generic half of theca's `share` package. This page
is written from its
[README](https://github.com/go-fileshare/localshare/blob/main/README.md);
where it differs from the repository, the repository wins.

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

- **Ownership.** `ServeDevice` never closes the device (a `volume.Borrowed`
  has no `Close`) and refuses a device that is not exFAT with
  `ErrNoFilesystem`. `Serve` owns the filesystem it is given.
- **Ordered stop.** `Stop` unmounts first (30 s budget), then closes the SMB
  server, then the filesystem.
- **Credentials.** A random account and a random 24-byte password per share.
  The password is `[]byte`, reaches you only through the `Credential` sink,
  is given to the server only as an NT hash, and is wiped when `Serve`
  returns. There is no string accessor.
- **Reveal.** `s.Reveal()` opens the mount in the file manager (through
  automount's `Reveal`; `ErrNotMounted` when the share was not mounted or has
  been stopped). `s.RevealPassword(func(pw []byte) { ... })` hands a copy of
  the password to a callback for a "show password" button and wipes it when
  the callback returns; the share's own copy is wiped at `Stop`, which waits
  for a running callback, and the callback is not called after `Stop`.
- **Policy.** Signing is always required; with `Network`, encryption too.
  Without `Network` only loopback addresses are served (`CheckAddr`).
- **Commit.** `Commit` runs every `Every`; a failure ends the share.

On a Mac, three exFAT images served and mounted at once took about 0.8 s each
to appear in `/Volumes` (measured on a loaded machine, not a benchmark).
