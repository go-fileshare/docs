---
title: "Exécution dans LXC"
weight: 40
description: "Partager un dataset ZFS en NFS depuis fileshare dans un conteneur LXC : ce qui fonctionne, le montage NFS côté client, la propriété et idmap, et les limites."
tags: [exploitation, lxc, nfs, zfs]
---

{{< callout type="warning" >}}
**Écrit d'après une revue de code, pas d'après une exécution**

Rien de tout cela n'a été exécuté dans un conteneur, et la CI ne teste pas
fileshare dans LXC. Cela vient de la lecture du code de fileshare et de
[go-filesystems/nfs](https://github.com/go-filesystems/nfs) en regard des pages de
manuel `lxc.container.conf(5)`, `user_namespaces(7)` et `zfs-zone(8)`. Les éléments
marqués **attendu** sont des déductions, pas des observations.
{{< /callout >}}

## Ce qui fonctionne {#what-works}

| Configuration | Verdict |
|---|---|
| Conteneur non privilégié, dataset ZFS **monté par bind** depuis l'hôte, un partage `directory` simple | Fonctionne. |
| Conteneur privilégié, le même montage bind | Fonctionne. Pas de décalage d'uid, et un isolement plus faible. |
| Dataset **délégué** au conteneur, avec le [provisionneur zfs]({{< relref "/administration/volumes.md" >}}) exécuté à l'intérieur | Non testé, et probablement bloqué dans un conteneur non privilégié. Exécutez plutôt le provisionneur sur l'hôte (voir plus bas). |

## Pourquoi un répertoire monté par bind n'exige rien de spécial {#why-a-bind-mounted-directory-needs-nothing-special}

- NFS est servi en espace utilisateur par go-filesystems/nfs, sur le port 2049.
  C'est au-dessus de 1024 : aucune capacité n'est nécessaire.
- MOUNT et NFS partagent le port 2049. Il n'y a **ni rpcbind ni port 111**, et pas
  de NLM (gestionnaire de verrous réseau).
- Servir un simple répertoire n'utilise ni xattrs, ni ACL, ni inotify, ni `mknod`,
  ni `O_DIRECT`. fileshare lui-même n'utilise ni seccomp, ni `unshare`, ni `chroot`.
- Les descripteurs de fichier NFS sont dérivés du chemin, pas de l'inode : un montage
  bind convient.
- [`--isolate`]({{< relref "/operations/isolation.md" >}}) est un simple fork et exec
  qui transmet le port d'écoute à l'enfant.

## Le montage côté client {#the-client-mount}

Il n'y a ni portmapper ni gestionnaire de verrous : le client nomme le port et
désactive les verrous :

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock \
  container.example:/share /mnt/share
```

## Propriété : la seule exigence {#ownership-the-one-requirement}

Chaque opération NFS s'exécute sous l'**unique uid** de `fileshare serve` : l'uid
qu'un client envoie dans ses identifiants AUTH_SYS est ignoré. L'identité par
personne n'existe que sur SFTP et WebDAV.

Dans un conteneur non privilégié, les fichiers appartenant à un uid de l'hôte que le
conteneur ne mappe pas apparaissent comme `65534`, et les écritures échouent avec
`EACCES`. Deux corrections :

- sur l'hôte, `chown -R` du dataset vers `100000 + <uid du service dans le
  conteneur>` ; ou
- transmettre directement l'uid propriétaire avec `lxc.idmap`.

Un exemple qui transmet l'uid et le gid 1000 et décale tout le reste de 100000, dans
la configuration du conteneur :

```
lxc.mount.entry = /tank/share srv/share none bind,create=dir 0 0
lxc.idmap = u 0 100000 1000
lxc.idmap = g 0 100000 1000
lxc.idmap = u 1000 1000 1
lxc.idmap = g 1000 1000 1
lxc.idmap = u 1001 101001 64535
lxc.idmap = g 1001 101001 64535
```

L'hôte a aussi besoin de `root:1000:1` dans `/etc/subuid` et dans `/etc/subgid`.
Exécutez `fileshare serve` dans le conteneur sous un utilisateur non root qui possède
l'arborescence. Le refus de tourner en root ne s'applique qu'aux
[volumes provisionnés]({{< relref "/administration/volumes.md" >}}), pas à un partage
de répertoire.

## Provisionneur : gardez-le sur l'hôte {#provisioner-keep-it-on-the-host}

Le provisionneur ouvre `/dev/zfs`, crée des datasets avec un `refquota` et appelle
`mount(2)` directement. Dans un espace de noms utilisateur, cela exige que le dataset
soit délégué (`zoned=on` et `zfs zone`, voir `zfs-zone(8)`), et le manuel indique
qu'une propriété de quota ne peut pas être modifiée depuis un espace de noms
utilisateur.

La recommandation est donc d'exécuter `fileshare provisioner` sur l'hôte et
seulement `fileshare serve` dans le conteneur, avec les volumes montés par bind. Le
`client_uid` du provisionneur est alors l'uid **côté hôte** de l'utilisateur du
service du conteneur (pour l'exemple ci-dessus, avec un décalage de 100000, `101000`).
C'est **attendu**, car `SO_PEERCRED` traduit les uid d'un espace de noms à l'autre ;
cela n'a pas été vérifié.

## Performances NFS : parallélisme {#nfs-performance-parallelism}

Cela vaut pour NFS dans tout déploiement, pas seulement dans LXC.

**Côté client.** Sous Linux, demandez plusieurs connexions TCP et des transferts de
1 Mio :

```sh
mount -t nfs -o vers=3,tcp,port=2049,mountport=2049,nolock,nconnect=8,rsize=1048576,wsize=1048576 \
  container.example:/share /mnt/share
```

`nconnect=N` ouvre N connexions TCP vers le serveur (Linux en autorise au plus 16).
1 Mio est la taille maximale de READ du serveur, et aussi le `rsize` et le `wsize`
par défaut de Linux. Le banc d'essai de fileshare compare `nconnect=1`, `4` et `8` ;
lancez-le avec :

```sh
FILESHARE_THROUGHPUT_MIB=256 go test -run TestThroughputAgainstTheHost -v
```

**Côté serveur.** Les valeurs par défaut de la bibliothèque NFS sont : jusqu'à 32
appels en vol par connexion, 128 sur l'ensemble du serveur, et 1024 connexions.
128 / 32 = 4 : quatre connexions remplissent déjà le budget de tout le serveur.
`nconnect` au-delà de 4 n'aide que tant que d'autres clients sont inactifs, et
plusieurs clients montés avec `nconnect=8` se partagent les mêmes 128 appels.

**Quels partages exécutent des appels en parallèle.** Les partages de répertoire de
l'hôte sont exportés avec des opérations de chemin concurrentes : les READ et les
WRITE se chevauchent. Les partages d'image disque (pilotes ext4, btrfs et autres)
sont sérialisés par un verrou, voir
[une image, un verrou]({{< relref "/operations/locking.md" >}}) : le parallélisme ne
les aide pas.

**Non configurable aujourd'hui.** fileshare n'expose aucun réglage pour ces limites
du serveur.

## Limites actuelles {#current-limits}

- Les clients NFS voient chaque fichier comme appartenant à l'uid et au gid 0, quel
  qu'en soit le propriétaire.
- Un `chown` depuis un client échoue avec `EPERM`.
- Le provisionneur dans un espace de noms utilisateur n'est pas testé.
