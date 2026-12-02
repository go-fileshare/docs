---
title: "Ejecución en LXC"
weight: 40
description: "Compartir un dataset ZFS por NFS desde fileshare dentro de un contenedor LXC: qué funciona, el montaje NFS del cliente, propiedad e idmap, y los límites."
tags: [operación, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**Escrito a partir de una revisión de código, no de una ejecución**

Nada de esto se ha ejecutado en un contenedor, y la CI no prueba fileshare en LXC.
Procede de leer el código de fileshare y de
[go-filesystems/nfs](https://github.com/go-filesystems/nfs) frente a las páginas de
manual `lxc.container.conf(5)`, `user_namespaces(7)` y `zfs-zone(8)`. Los elementos
marcados como **esperado** son inferencias, no observaciones.
{{< /callout >}}

## Qué funciona {#what-works}

| Configuración | Veredicto |
|---|---|
| Contenedor sin privilegios, dataset ZFS **montado con bind** desde el host, un recurso `directory` simple | Funciona. |
| Contenedor privilegiado, el mismo montaje bind | Funciona. Sin desplazamiento de uid, y con menos aislamiento. |
| Dataset **delegado** al contenedor, con el [aprovisionador zfs]({{< relref "/administration/volumes.md" >}}) ejecutándose dentro | Sin probar, y probablemente bloqueado en un contenedor sin privilegios. Ejecute el aprovisionador en el host (véase más abajo). |

## Por qué un directorio montado con bind no necesita nada especial {#why-a-bind-mounted-directory-needs-nothing-special}

- NFS se sirve en espacio de usuario con go-filesystems/nfs, en el puerto 2049. Está
  por encima de 1024, así que no hace falta ninguna capacidad.
- MOUNT y NFS comparten el puerto 2049. **No hay rpcbind ni puerto 111**, ni NLM
  (gestor de bloqueos de red).
- Servir un directorio simple no usa xattrs, ACL, inotify, `mknod` ni `O_DIRECT`.
  El propio fileshare no usa seccomp, `unshare` ni `chroot`.
- Los manejadores de archivo NFS se derivan de la ruta, no del inodo, así que un
  montaje bind es válido.
- [`--isolate`]({{< relref "/operations/isolation.md" >}}) es un simple fork y exec
  que pasa el listener al hijo.

## El montaje del cliente {#the-client-mount}

No hay portmapper ni gestor de bloqueos, así que el cliente indica el puerto y
desactiva los bloqueos:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## Propiedad: el único requisito {#ownership-the-one-requirement}

Cada operación NFS se ejecuta con el **único uid** de `fileshare serve`: el uid que
un cliente envía en sus credenciales AUTH_SYS se ignora. La identidad por persona
existe solo en SFTP y WebDAV.

En un contenedor sin privilegios, los archivos de un uid del host que el contenedor
no mapea aparecen como `65534`, y las escrituras fallan con `EACCES`. Hay dos
soluciones:

- en el host, `chown -R` del dataset a `100000 + <uid del servicio en el
  contenedor>`; o
- pasar el uid propietario directamente con `lxc.idmap`.

Un ejemplo que pasa el uid y el gid 1000 y desplaza todo lo demás en 100000, en la
configuración del contenedor:

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

El host necesita además `root:1000:1` en `/etc/subuid` y en `/etc/subgid`. Ejecute
`fileshare serve` en el contenedor como un usuario que no sea root y sea propietario
del árbol. La negativa a ejecutarse como root solo se aplica a los
[volúmenes aprovisionados]({{< relref "/administration/volumes.md" >}}), no a un
recurso de directorio.

## Aprovisionador: manténgalo en el host {#provisioner-keep-it-on-the-host}

El aprovisionador abre `/dev/zfs`, crea datasets con un `refquota` y llama a
`mount(2)` directamente. Dentro de un espacio de nombres de usuario eso exige que el
dataset esté delegado (`zoned=on` y `zfs zone`, véase `zfs-zone(8)`), y el manual
dice que una propiedad de cuota no se puede cambiar desde un espacio de nombres de
usuario.

Por tanto, se recomienda ejecutar `fileshare provisioner` en el host y solo
`fileshare serve` en el contenedor, con los volúmenes montados con bind. El
`client_uid` del aprovisionador es entonces el uid **del lado del host** del usuario
del servicio del contenedor (en el ejemplo anterior, con un desplazamiento de
100000, `101000`). Eso es **esperado**, porque `SO_PEERCRED` traduce los uid entre
espacios de nombres; no se ha comprobado.

## Rendimiento NFS: paralelismo {#nfs-performance-parallelism}

Esto vale para NFS en cualquier despliegue, no solo en LXC.

**Lado del cliente.** En Linux, pida varias conexiones TCP y transferencias de
1 MiB:

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N` abre N conexiones TCP con el servidor (Linux permite como máximo 16).
1 MiB es el tamaño máximo de READ del servidor y también el `rsize` y `wsize`
predeterminados de Linux. El banco de pruebas propio de fileshare compara
`nconnect=1`, `4` y `8`; ejecútelo con:

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**Lado del servidor.** Los valores predeterminados de la biblioteca NFS son: hasta
32 llamadas en curso por conexión, 128 en todo el servidor y 1024 conexiones.
128 / 32 = 4, así que cuatro conexiones ya llenan el presupuesto de todo el
servidor. `nconnect` por encima de 4 solo ayuda mientras otros clientes estén
inactivos, y varios clientes con `nconnect=8` comparten las mismas 128 llamadas.

**Qué recursos ejecutan llamadas en paralelo.** Los recursos de directorio del host
se exportan con operaciones de ruta concurrentes, de modo que los READ y los WRITE
se solapan. Los recursos de imagen de disco (los controladores ext4, btrfs y otros)
se serializan con un bloqueo, véase
[una imagen, un bloqueo]({{< relref "/operations/locking.md" >}}); el paralelismo no
los ayuda.

**No configurable hoy.** fileshare no expone ningún ajuste para estos límites del
servidor.

## Límites actuales {#current-limits}

- Los clientes NFS ven todos los archivos como propiedad del uid y gid 0, sea quien
  sea el propietario.
- Un `chown` desde un cliente falla con `EPERM`.
- El aprovisionador dentro de un espacio de nombres de usuario no se ha probado.
