---
title: "État"
weight: 60
description: "La version de fileshare que décrivent ces pages, ce que chaque version a ajouté, ce qui a été vérifié avec de vrais clients, et ce qui n'est pas encore implémenté."
tags: [état, versions]
---

Ces pages décrivent **fileshare v0.54.4**.

{{< callout type="info" >}}
**Vérifier un binaire de version avec `govulncheck -mode binary`**

Depuis la v0.31.2, les binaires de version sont construits avec `-ldflags "-w"` au lieu de `-s -w` : les informations de débogage DWARF sont retirées, la table des symboles est conservée. `govulncheck` lit cette table ; sur un binaire téléchargé, il ne signale donc que les vulnérabilités des paquets réellement liés :

```sh
govulncheck -mode binary ./fileshare
```

Sur un binaire dépouillé de ses symboles, `govulncheck` se rabat sur le niveau du module et signale aussi des vulnérabilités de paquets qui ne sont pas liés (par exemple GO-2026-5932, `golang.org/x/crypto/openpgp`). Les binaires sont de 7 à 10 % plus gros ; aucun changement fonctionnel.
{{< /callout >}}

{{< callout type="warning" >}}
**Sécurité : prenez la v0.31.1, pas la v0.31.0**

Sous Go 1.27.2, `govulncheck` signale GO-2026-6809 comme atteignable dans fileshare : `Certificate.Verify` de `crypto/x509` ne rejetait pas des certificats intermédiaires compromis connus. Le correctif est dans Go 1.26.10 et 1.27.3. **Les binaires de version de la v0.31.0, construits avec un Go plus ancien, sont concernés.** La v0.31.1 est construite avec Go 1.27.3 et sa directive `go` vaut 1.27.3 ; `go install` bascule donc de lui-même vers la chaîne d'outils corrigée, et ses binaires de version affichent `go1.27.3` dans `go version -m`. Les trois interfaces sont reconstruites de la même façon (portal v0.3.2, console v0.3.5, explorer v0.3.2) : seule la chaîne d'outils change, pas leur comportement.
{{< /callout >}}

## Ce que chaque version a ajouté {#what-each-release-added}

| | |
|---|---|
| v0.7.0 | un partage restreint en NFS, avec un [bloc `kerberos`]({{< relref "/protocols/nfs.md#the-refusal-that-used-to-be-permanent" >}}) |
| v0.8.0 | l'[API d'administration]({{< relref "/administration/_index.md" >}}) en gRPC ; les [partages de répertoires]({{< relref "/configuration/shares.md#a-directory-not-only-an-image" >}}) ; [`/healthz`, `/readyz`, `/metrics`]({{< relref "/administration/health.md" >}}) |
| v0.9.0 | [TLS]({{< relref "/security/tls.md" >}}) pour WebDAV, S3 et NFS, depuis des fichiers ou par ACME ; **WebDAV avec mots de passe refusé en clair** |
| v0.10.0 | [relire l'annuaire]({{< relref "/administration/reload.md" >}}) : `reload = "5m"`, `SIGHUP`, `ReloadDirectory` |
| v0.11.0 | [SFTP pour les personnes dont le fournisseur d'identité se porte garant]({{< relref "/protocols/sftp.md#people-the-identity-provider-vouches-for" >}}) : son AC SSH, et opkssh |
| v0.12.0 | révocation : une [KRL]({{< relref "/security/revocation-lists.md" >}}) pour les certificats SSH du fournisseur, une CRL pour les [identités NFS issues de certificats]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.13.0 | [signaux partagés]({{< relref "/security/shared-signals.md" >}}) : un `session-revoked` CAEP annule tout ce que le fournisseur a émis auparavant, sur tous les protocoles |
| v0.14.0 | les correctifs de la revue de sécurité : [des noms de partage qu'un protocole peut transporter]({{< relref "/administration/_index.md#what-it-will-and-will-not-touch" >}}), aucun partage contenant la configuration ou ses secrets, `source_roots` revérifié au démarrage, SSF `max_age` ≥ 1m et `retain` ≥ 169h |
| v0.15.0 | une [KRL obtenue par `ssh_krl_url` doit être signée et datée]({{< relref "/security/revocation-lists.md#signed-and-dated-from-ssh_krl_url" >}}) |
| v0.16.0 | les listes de révocation [ne reculent jamais]({{< relref "/security/revocation-lists.md#never-backwards-across-a-restart-too" >}}), même après un redémarrage, avec `ssh_krl_state_file` / `crl_state_file` ; les ancres de confiance et les fichiers de listes ne peuvent pas se trouver dans un partage |
| v0.16.1 | exige Go 1.26.6 : neuf avis de sécurité atteignables dans la bibliothèque standard de 1.26.4 |
| v0.16.2 | la [signature d'une CRL NFS est vérifiée avant son analyse]({{< relref "/security/nfs-certificates.md#revocation-the-crl" >}}) |
| v0.16.3 | [personne n'est désigné par une adresse électronique non vérifiée]({{< relref "/protocols/webdav.md#a-token-over-the-one-protocol-that-can-carry-one" >}}) |
| v0.16.4 | tests uniquement |
| v0.16.5 | tests uniquement ([#36](https://github.com/go-fileshare/fileshare/issues/36) : un test lisait une erreur de transport comme un succès) |
| v0.16.6 | le refus NFS nomme les deux issues : un bloc `kerberos`, ou [`identity = "certificate"`]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.16.7 | go-authn/oidc v0.2.2 : la taille d'une clé RSA est comptée en bits. Auparavant, une clé de 1024 bits complétée par des octets nuls validait un jeton WebDAV ou un PK Token opkssh |
| v0.17.0 | les correctifs d'un audit de sécurité : un partage ne peut pas en contenir un autre ; les fichiers d'accès (`authorized_keys_file`, `dsn_file`, …) ne peuvent pas se trouver dans un partage ; WebDAV ne devient jamais anonyme parce que la lecture d'un annuaire est revenue vide ; S3 respecte `protocols` ; une connexion qui ne s'est pas authentifiée en 30 s est fermée ; une session opkssh se termine à `opkssh_max_age` ; une session révoquée reste révoquée et est fermée |
| v0.17.1 | go-authn/oidc v0.2.4 (pas de jeu de clés derrière une redirection vers http), servercert v0.3.0 (le chemin du cache ACME vérifié comme le fait StrictModes de sshd), krl v0.5.0, revocation v0.3.0 |
| v0.17.2 | go-filesystems/s3 v0.3.0 : S3 ne dit plus à un appelant non authentifié quelles clés d'accès existent ; les URL présignées fonctionnent, durent une semaine au plus, et sont refusées avant leur propre date |
| v0.18.0 | la CI épingle Go 1.27.1 au lieu de `stable` |
| v0.18.1 | `fileshare check` avertit quand un bloc `oidc` n'a pas de `domains` : [le nom nu d'un fournisseur atteint le compte local de même nom]({{< relref "/configuration/identity.md" >}}) |
| v0.19.0 | go-authn/directory v0.11.0 : un bloc `users "ldap"` refuse une [liaison en clair vers une autre machine]({{< relref "/configuration/identity.md" >}}) ; les mots de passe sont comparés sous forme d'empreintes, en temps constant |
| v0.20.0 | [`local_names`]({{< relref "/configuration/identity.md" >}}) : les noms du fournisseur ne sont des noms locaux que lorsque le bloc `oidc` le dit (audit de sécurité F4) |
| v0.21.0 | [volumes]({{< relref "/administration/volumes.md" >}}) : un `fileshare provisioner` privilégié crée des jeux de données ZFS, des sous-volumes btrfs et des répertoires à quota de projet XFS/ext4, et l'API d'administration sert des partages à partir d'eux ; un partage de répertoire plein donne une même réponse sur tous les protocoles ; les `allowed_uids` du socket d'administration |
| v0.21.1 | un [partage plein]({{< relref "/administration/volumes.md#a-full-share" >}}) le dit en SMB (`STATUS_DISK_FULL`) et en NFS (`NFS3ERR_NOSPC` / `NFS3ERR_DQUOT`) |
| v0.22.0 | [`ssh_domains`]({{< relref "/protocols/sftp.md#certificates-meant-for-this-host-the-domain-grant" >}}) : un certificat SSH n'est accepté que là où sa délégation de domaine (`ssh-domain-grant@core.aai.geant.org`, le profil de l'AC SSH EuroHPC) nomme cet hôte, en refusant en cas de doute ; `ssh_accept_ungranted` laisse entrer les certificats sans délégation |
| v0.22.1 | go-filesystems/sftp v0.5.1 : un certificat [épinglé à une adresse]({{< relref "/protocols/sftp.md#a-certificate-pinned-to-an-address" >}}) (`source-address`) est accepté depuis cette adresse sous `ssh_domains`, ainsi que sur les certificats du fournisseur et ceux d'OpenPubkey ; auparavant, il était refusé depuis toutes les adresses |
| v0.22.2 | tests et documentation uniquement : `source-address` est testé depuis `::1` et depuis une seconde adresse IPv4 (`127.0.0.2`), sous `ssh_domains`, et sur un certificat OpenPubkey ; sous Linux, avec `FILESHARE_REQUIRE_JUDGE`, un juge absent échoue au lieu d'être ignoré |
| v0.23.0 | un [volume btrfs]({{< relref "/administration/volumes.md#the-size-a-client-sees" >}}) a la taille de son quota sur NFS, SMB et WebDAV (go-filesystems/nfs v0.7.0, smb v0.5.0, webdav v0.3.0 donnent la taille à chaque requête) ; auparavant, btrfs affichait le système de fichiers entier. Un serveur dont les partages viennent de l'API d'administration ne s'arrête plus au démarrage quand il sert NFS sans avoir encore de partage |
| v0.24.0 | lectures plus rapides : un GET WebDAV d'un partage de répertoire ou de volume part en `sendfile(2)` en HTTP clair (pas sous TLS), NFS lit et écrit par 1 Mio (rtmax/wtmax), et les clients SMB lisent plus de 64 Kio par requête (`CAP_LARGE_MTU`). Sur le runner de CI, un fichier de 256 Mio : WebDAV 6,6 Go/s, SMB 0,84, NFS 1,47 (un client) |
| v0.24.1 | sécurité : une connexion NFS inactive ne garde plus les 3 Mio de son plus gros appel (24 connexions inactives retenaient 59 Mio) ; un en-tête de trame SMB ne fait plus allouer au serveur les 8 Mio qu'il annonce avant l'arrivée des octets ; une requête SMB ne peut plus payer un crédit pour 4 Gio (go-filesystems/nfs v0.8.1, smb v0.6.1 et v0.6.2) |
| v0.25.0 | SFTP répond à `limits@openssh.com` : le `sftp` d'OpenSSH lit jusqu'à 255 Kio (+25 %) ; une session tient au plus 1024 handles ouverts (go-filesystems/sftp v0.6.0) |
| v0.26.0 | copie côté serveur sur chaque protocole qui en a une : un `COPY` WebDAV, un `copy-data` SFTP (`sftp cp` d'OpenSSH) et un COPYCHUNK SMB (Explorateur, `copy_file_range` sous Linux) sont faits sur le serveur, par `copy_file_range(2)` entre fichiers de l'hôte — un reflink sur btrfs et XFS, mesuré en CI : 0 octet consommé pour une copie de 8 Mio. Sécurité : un `COPY` WebDAV et chaque `GET`/`HEAD` S3 ne lisent plus tout le fichier en mémoire ; S3 diffuse des objets de toute taille. Correction : le sendfile des `GET` WebDAV de la v0.24.0 n'avait lieu que sur les partages en lecture seule — une enveloppe le masquait sur ceux en écriture ; il a lieu sur les deux depuis la v0.26.0 |
| v0.27.0 | ACME : le certificat est demandé **au démarrage**, et non à la première connexion — nouvel essai après 1 min, puis doublé jusqu'à 1 h, pendant que le serveur continue de servir ; un client qui n'envoie **pas de SNI** (connexion par adresse IP) reçoit le certificat du premier domaine au lieu d'une poignée de main échouée (go-authn/servercert v0.5.0). [HARICA]({{< relref "/security/tls.md#harica-gant-tcs-which-account-and-caa" >}}) : seul un compte Enterprise **Admin** (OV) délivre sans défi, et le CAA doit autoriser `harica.gr` |
| v0.28.0 | l'API d'administration est aussi servie [en HTTPS pour des jetons OIDC]({{< relref "/administration/_index.md#over-https-for-oidc-tokens" >}}) — Connect, gRPC-Web et gRPC sur un seul port d'écoute, une audience par serveur, les appelants désignés par sujet ou par groupe pour chaque émetteur — première étape vers les interfaces web et natives |
| v0.28.1 | sécurité : compilé avec Go 1.27.2 et golang.org/x/net v0.60.0, qui corrigent GO-2026-6617 (une concurrence dans l'encodeur HPACK d'HTTP/2 qui pouvait faire tomber un serveur), GO-2026-6613, -6612, -6611, -6610 et -6603. L'API d'administration en HTTPS parle HTTP/2. `go install` exige désormais Go 1.27.2, et y passe de lui-même |
| v0.29.1 | un [rechargement]({{< relref "/administration/reload.md" >}}) traite un groupe vidé dans l'annuaire comme un groupe supprimé : il n'accorde rien, et les remarques du rechargement disent `group @x has no members: it grants nothing` (go-authn/directory v0.12.0, qui distingue un groupe vide d'un groupe absent) |
| v0.29.2 | **binaires pour NetBSD (amd64) et OpenBSD sur arm64** : fileshare ne se compilait pas sous NetBSD, parce qu'awnumar/memcall v0.1.2, qu'il reçoit par memguard et OpenPubkey, utilise `MADV_DONTDUMP`, un drapeau que NetBSD n'a pas. memguard v0.23.0 et memcall v0.4.0 le corrigent en amont. Chaque plateforme de publication est désormais compilée à chaque demande de fusion. Depuis la v0.29.1, chaque version porte un binaire statique par plateforme, avec `SHA256SUMS` et une attestation de provenance, sur sa [page de publication](https://github.com/go-fileshare/fileshare/releases) |
| v0.29.0 | WebDAV : [un `PROPFIND` de la racine liste les partages]({{< relref "/protocols/webdav.md#the-root-and-uploads-in-pieces" >}}) (207 ; profondeur infinity 403, écritures 405), si bien qu'un gestionnaire de fichiers peut monter tout le serveur ; un envoi peut se faire par morceaux, chaque `Content-Range` ajouté là où finissait le précédent (go-filesystems/webdav v0.6.0) — ce dont l'[explorateur de fichiers]({{< relref "/administration/_index.md" >}}) a besoin |
| v0.30.0 | go-authn/directory v0.14.0 : un [bloc `users "ldap"`]({{< relref "/configuration/identity.md" >}}) lit par défaut ce que publie go-authn/authnd v0.11.0 — les personnes `(\|(objectClass=posixAccount)(objectClass=account)(objectClass=uidObject))`, les groupes `(\|(objectClass=posixGroup)(objectClass=groupOfNames))`, un DN `member` ne comptant que s'il est le DN d'une personne renvoyée par la recherche des personnes. ⛔ Face à l'annuaire d'un établissement, davantage d'entrées sont lues par défaut ; un `user_filter` ou un `group_filter` explicite ne change pas |
| v0.31.0 | [des répertoires servis sous l'identité de chacun]({{< relref "/configuration/as-each-person.md" >}}) : `identity = "system"` et un bloc `identity` ; `fileshare serve` lancé en root démarre un worker par personne et par partage, avec son uid, son gid et ses groupes, et sert les protocoles sous `service_user`. SFTP et WebDAV seulement ; l'uid 0, les uid sous `min_uid` et ceux de `deny_uids` sont refusés |
| v0.31.1 | sécurité : construit avec Go 1.27.3, qui corrige GO-2026-6809 (`crypto/x509` : `Certificate.Verify` ne rejetait pas des certificats intermédiaires compromis connus), signalé atteignable par `govulncheck`. `go install` exige désormais Go 1.27.3 et bascule vers lui tout seul. Mises à jour de dépendances |
| v0.31.2 | les binaires de version sont construits avec `-w` au lieu de `-s -w` : la table des symboles est conservée, donc `govulncheck -mode binary` sur un binaire téléchargé est précis. Les binaires sont de 7 à 10 % plus gros. Aucun changement fonctionnel |
| v0.32.0 | [se construit et sert sous `GOOS=wasip1 GOARCH=wasm`](../operations/build-tags/#as-a-webassembly-container-wasip1), comme conteneur WebAssembly dans le moteur go-wasmcontainers : WebDAV écoute via l'extension de sockets de WasmEdge (`stealthrocket/net/wasip1`). Étiquettes de construction `nosql,noopenpubkey` (complète, 11,5 Mo gzip) ou l'ensemble WebDAV seul (6,5 Mo gzip) ; la CI construit les deux. Pas de gestion des signaux sous wasip1 : l'hôte met fin au module |
| v0.34.0 | sécurité, à la suite d'un audit : l'ouverture par SFTP d'un fichier d'un pilote sans accès aléatoire (hfsplus, ntfs, xfs, apfs, btrfs, zfs, ufs) ne lit rien ; les handles d'un même fichier partagent un instantané libéré à la fermeture du dernier ; un fichier de plus de 64 Mio (ou au-delà de 512 Mio d'instantanés) est refusé, alors que chaque handle gardait sa propre copie (64 handles sur un fichier de 8 Mio : 537 Mo alloués, désormais 8,4 Mo) ; go-filesystems/nfs v0.10.0 (un READ d'un tel fichier de plus de 64 Mio répond `NFS3ERR_IO`, un `SETATTR` partiel du propriétaire ne met plus l'autre identifiant à 0). Le portail v0.4.0 met fin à la session pour toute copie de son cookie à la déconnexion (page Administration, « Déconnexion ») |
| v0.36.0 | les sept pilotes qui n'avaient pas d'accès aléatoire (hfsplus, ntfs, xfs, apfs, btrfs, zfs, ufs) lisent désormais par plage : une ouverture SFTP ou un READ NFS ne lit que les extents de sa fenêtre (les trous valent zéro), si bien qu'un fichier de plus de 64 Mio est lu, alors que la v0.34.0 le refusait (un READ à 66 Mio d'un fichier de 72 Mio alloue de 0 à 5,5 Mo, contre 75 à 538 Mo) ; go-filesystems/nfs v0.11.1. Les limites de 64 Mio restent le filet de sécurité d'un pilote sans lecture par plage |
| v0.37.0 | go-filesystems/ntfs v0.4.1 : un flux compressé (LZNT1) d'un vrai volume NTFS est lui aussi lu unité par unité, et non entier à la première lecture ; ce qu'une lecture alloue est borné par sa fenêtre |
| v0.38.0 | NFS exécute les opérations de chemin en parallèle pour les partages de répertoires ; go-filesystems/sftp v0.11.0, go-filesystems/nfs v0.12.0 |
| v0.39.0 | les dates réelles de chaque fichier sont servies (go-filesystems/interface v0.6.0 `TimesReader`) |
| v0.40.0 | tests du pont SSH, de la KRL par identifiant, clé et autorité, et de la validité des certificats ; mises à jour de dépendances |
| v0.41.0 | go-filesystems/smb v0.10.0 : les dates fixées par un client SMB sont appliquées |
| v0.42.0 | le `UnstorableTimes` de smb est exposé sous le nom `unstorable_times` sur un partage |
| v0.43.0 | les partages d'images FAT et exFAT enregistrent les dates fixées par un client ; go-filesystems/fat32 v0.13.0, exfat v0.6.0, hfsplus v0.8.0 |
| v0.44.0 | les partages d'images HFS+ accessibles en écriture sont ouverts en écriture (go-filesystems/hfsplus v0.9.0) |
| v0.45.0 | une image que le système a montée est servie en lecture seule |
| v0.45.1 | les images HFS+ ne sont pas écrites tant qu'un partage ne l'a pas demandé : `hfsplus_writable_max` vaut `0` par défaut |
| v0.46.0 | go-filesystems/hfsplus v0.11.0 : HFS+ est écrit sur place par le descripteur propre au partage, et l'adhésion explicite reste exigée ; un rechargement rouvre une image HFS+ quand son adhésion change le fait qu'elle soit écrite |
| v0.47.0 | go-filesystems/hfsplus v0.12.0 et l'option par partage `hfsplus_durability` (`strict`, la valeur par défaut, `mounted` ou `lazy`), qui ne s'applique qu'aux partages d'images HFS+ accessibles en écriture ; une valeur inconnue est refusée au chargement de la configuration ; un rechargement applique un niveau modifié une fois la nouvelle liste de partages servie |
| v0.48.0 | la synchronisation demandée par un client atteint le support : SMB FLUSH (go-filesystems/smb v0.11.0), NFS COMMIT et WRITE demandant DATA_SYNC ou FILE_SYNC (go-filesystems/nfs v0.14.0), et SFTP `fsync@openssh.com` (go-filesystems/sftp v0.13.0) synchronisent le volume derrière le partage. Une synchronisation qui a échoué continue d'échouer jusqu'à la réouverture de l'image. WebDAV et S3 n'ont pas de requête de synchronisation |
| v0.48.1 | un Sync échoué sur un handle de fichier positionnel (fat32, exfat, ext4) est verrouillé sur l'image : tout Sync suivant sur cette image renvoie l'erreur jusqu'à la réouverture du partage, si bien qu'on ne dit jamais à un client que ses données sont durables après une erreur |
| v0.49.0 | un SFTP `fsync@openssh.com` ne synchronise que le partage qui contient le fichier du handle (go-filesystems/sftp v0.15.0), alors qu'il synchronisait auparavant tous les partages que la personne peut écrire ; un volume en échec ne fait échouer que les fsync de ses propres fichiers. La directive `go` vaut désormais 1.27.4 (GO-2026-6859 dans `net/http`) |
| v0.49.1 | le niveau `hfsplus_durability` est fixé avant qu'un rechargement soit servi, et un rechargement refusé laisse le niveau tel qu'il était ; un changement de niveau échoué est journalisé avec sa conséquence (le partage n'accepte plus d'écriture jusqu'à sa réouverture) |
| v0.49.2 | les raisons données pour que l'écriture HFS+ reste sur adhésion explicite correspondent désormais à ce qui a été mesuré : une petite écriture durable est environ 2,5 fois plus lente que le pilote propre à macOS au niveau par défaut, et 1,6 fois avec `hfsplus_durability = "mounted"` (mesuré avec go-filesystems/hfsplus v0.12.2) |
| v0.50.0 | SMB est servi avec Kerberos à partir du bloc `kerberos`, et `ntlm = false` est accepté ; la keytab doit être un fichier ordinaire, avec le propriétaire et le mode que le README indique, et l'identité vient du ticket ; S3 : STS `AssumeRoleWithWebIdentity` et identifiants temporaires |
| v0.50.1 | kerberos : une personne n'a besoin d'aucun identifiant ici, et un nom peut contenir un `@` |
| v0.51.0 | SMB 3.1.1 est servi sur QUIC ; un workflow nocturne fait du fuzzing sur chaque cible ; les tests qui importent pkg/sftp restent hors de la construction de test wasip1 |
| v0.52.0 | la signature et le chiffrement SMB sont exigés par défaut de chaque client, sauf sur une adresse de bouclage ; `require_signing` et `require_encryption` remplacent ce réglage par défaut |
| v0.52.1 | le pair est lu par go-authn/peercred |
| v0.52.2 | l'enveloppe de verrouillage d'image vient de go-filesystems/lockedfs |
| v0.52.3 | go-filesystems/exfat v0.9.0 |
| v0.53.0 | les conteneurs LXC et le parallélisme NFS sont documentés ; l'enfant isolé garde son bloc serve ; les essais de mot de passe WebDAV Basic sont freinés ; l'OIDC d'administration exige des jetons `at+jwt` ; un bloc `oidc` qui sert WebDAV ou STS doit indiquer `client_id`, sinon la configuration est refusée |
| v0.53.1 | le README énonce exactement les compromis du freinage ; les attentes sans place sont bornées par nom et le plafond du remplissage est énoncé exactement ; les outils de CI sont lus depuis des modules annexes `tools/` |
| v0.54.0 | NFS passe à go-filesystems/nfs v0.19.0 : un HandleState par processus, et une identité d'export par partage |
| v0.54.1 | nfs refuse d'exporter un partage dont l'identité d'export n'a jamais été tirée ; `cli_test` ne donne jamais à cobra une liste d'arguments nulle |
| v0.54.2 | go-filesystems/nfs v0.19.3 |
| v0.54.3 | go-filesystems/nfs v0.20.0 |
| v0.54.4 | le lanceur garde ouvert le descripteur d'un worker jusqu'à ce que le front en accuse réception ; un front qui n'a pas pu recevoir le worker le dit, et le lanceur passe à la demande suivante ; une réception refusée n'est retentée que sous macOS |

{{< callout type="warning" >}}
**Si vous servez du NFS, passez à la v0.54.2 ou à une version ultérieure**

Les versions antérieures qui servent du NFS exigent une version de go-filesystems/nfs concernée par des avis de sécurité publiés :

- v0.53.1 et antérieures : [GHSA-rrww-jg3c-wrr2](https://github.com/go-filesystems/nfs/security/advisories/GHSA-rrww-jg3c-wrr2) (gravité haute, corrigé dans nfs v0.17.0)
- v0.54.1 et antérieures : [GHSA-x7r7-xfm5-hhgr](https://github.com/go-filesystems/nfs/security/advisories/GHSA-x7r7-xfm5-hhgr) (gravité moyenne, corrigé dans nfs v0.19.3)
- v0.54.0 et v0.54.1 seulement : [GHSA-pg28-mjwc-p666](https://github.com/go-filesystems/nfs/security/advisories/GHSA-pg28-mjwc-p666) (gravité basse, corrigé dans nfs v0.19.1)

fileshare v0.54.2 exige nfs v0.19.3 et contient les trois correctifs ; la v0.54.3 passe à nfs v0.20.0.
{{< /callout >}}

{{< callout type="warning" >}}
**Passer à la v0.21.0**

Un **partage de répertoire plein** répond différemment. `EDQUOT` (un quota) et
`ENOSPC` sont désormais une seule erreur, « no space left on device (the share is full) »,
sur tous les partages de répertoires, pas seulement les volumes : un `EDQUOT` qui donnait
`500` en WebDAV et `NFS3ERR_IO` en NFS donne maintenant `507` et `NFS3ERR_NOSPC`, et le texte de SFTP
est cette phrase, sans le chemin. SMB répond toujours « accès refusé ». Voir
[un partage plein]({{< relref "/administration/volumes.md#a-full-share" >}}).
{{< /callout >}}

{{< callout type="warning" >}}
**Passer à la v0.20.0**

L'`alice` du fournisseur n'obtient plus les partages de l'`alice` locale. Un site
dont les noms du fournisseur sont ses noms locaux ajoute `local_names = true` au
bloc `oidc` (et définit `domains`) ; le serveur journalise cette ligne pour chaque nom
qu'il refuse faute de ce réglage.
{{< /callout >}}

{{< callout type="warning" >}}
**Passer à la v0.19.0**

Un bloc `users "ldap"` qui pointe vers `ldap://` sur une autre machine sans
`start_tls = true` **ne démarre plus** : utilisez `ldaps://`, ou StartTLS.
{{< /callout >}}

{{< callout type="warning" >}}
**Passer à la v0.17.0**

Une configuration avec un partage dans un autre, deux partages sur une même source,
ou un fichier d'accès (`authorized_keys_file`, `dsn_file`, `bind_password_file`,
le `ca_file` de `ssf`) dans un partage **ne démarre plus** ; l'erreur nomme
le partage et le chemin.
{{< /callout >}}

{{< callout type="warning" >}}
**Passer au-delà de la v0.9.0**

Une configuration qui sert WebDAV sans TLS sur une adresse que d'autres machines peuvent
atteindre, avec quelqu'un à authentifier, **ne démarre plus**. Ajoutez `tls = true`
et un bloc `tls`, ou `plaintext = true` derrière un proxy qui termine TLS. Voir
[TLS]({{< relref "/security/tls.md#webdav-is-not-served-in-the-clear" >}}).
{{< /callout >}}

## Vérifié {#verified}

Ce sont des choses qu'on a fait faire à un client que ce projet n'a pas écrit, et non
des affirmations sur le code.

- **macOS** monte un partage en SMB pendant que `curl` écrit dans la même image
  en WebDAV, et relit ce que WebDAV a écrit. L'écriture WebDAV de bob sur un partage
  qu'il ne peut que lire donne `403` ; un mauvais mot de passe donne `401`.
- **go-smb2** — un client que ce projet n'a pas écrit — mène vingt lectures
  concurrentes en SMB pendant que vingt autres passent par WebDAV, sous `-race`, en CI.
- Les règles d'accès sont vérifiées **à travers chaque protocole** plutôt que dans la seule
  configuration : alice écrit et bob non, en SMB comme en WebDAV,
  et le partage n'est même pas proposé à NFS.
- Les certificats SFTP sont vérifiés face au **propre client d'OpenSSH**, qui
  refuse aussi la même clé dès que son certificat est mis de côté.
- Les identités NFS issues de certificats ont été mesurées avec un **vrai client Linux**
  (noyau 6.17, ktls-utils 0.9) dans la CI de go-filesystems/nfs — c'est ainsi que
  [`MNT` en clair et les pièges de `tlshd`]({{< relref "/security/nfs-certificates.md#measured-with-a-real-linux-client" >}})
  ont été découverts.
- La forme non signée de la KRL est une mesure : OpenSSH 9.6 et 10.3 lisent une KRL
  signée et ignorent la signature (go-authn/krl, contre les deux).
- **La voie d'interopérabilité de go-authn/bridge** ([#12](https://github.com/go-authn/bridge/pull/12),
  [#17](https://github.com/go-authn/bridge/pull/17)) juge fileshare v0.13.0
  face au vrai bridge : la KRL, la CRL en NFS, les jetons WebDAV révoqués par
  signaux partagés, un IdP désactivé par portée, et opkssh par signaux partagés.

## Pas encore {#not-yet}

**Les écritures en S3.** `PUT` et `DELETE` répondent 403. La bibliothèque sait écrire, mais
un partage qu'une personne ne peut que lire doit refuser au même endroit que SFTP, et
ce n'est pas câblé. Refuser vaut mieux qu'un objet à moitié écrit.

**`--isolate` avec un bloc `admin` ou `metrics`.** Refusé : il n'y a aucun processus
unique auquel une modification par l'API pourrait s'appliquer. Voir
[un processus par protocole]({{< relref "/operations/isolation.md#not-with-an-admin-or-a-metrics-block-yet" >}}).

**Une personne par utilisateur sur un client NFS Linux partagé, à partir d'un certificat.** Un client
Linux attache le certificat à un montage : chaque utilisateur du montage est donc la
personne qu'il nomme. C'est une propriété du client, et la réponse y est
`sec=krb5`. Voir [ce qu'elle ne peut pas promettre]({{< relref "/security/nfs-certificates.md#what-it-cannot-promise" >}}).

[S3 lui-même]({{< relref "/protocols/s3.md" >}}) est livré : un partage est un bucket, servi sur
la même arborescence par utilisateur que celle de SFTP.

## Mesuré, et énoncé comme mesuré {#measured-and-stated-as-measured}

Les affirmations de ces pages qui relèvent de l'assurance ou de la mesure plutôt que
de la reproduction d'un défaut, et qui sont écrites ainsi dans le source aussi :

- Huit goroutines qui écrivent à travers un pilote fat32 non enveloppé sous `-race`
  ne produisent aucune course aujourd'hui. Le [verrou partagé]({{< relref "/operations/locking.md" >}}) est une assurance
  sur un contrat — `go-filesystems/interface` ne promet rien sur les appels concurrents
  par chemin — et non le correctif d'une panne observée.
- Les [tailles selon les étiquettes de compilation]({{< relref "/operations/build-tags.md" >}}) ont été mesurées, y compris les
  13,2 Mo que coûte à lui seul `hashicorp/go-plugin`, ce qui a tranché
  contre un cadre de greffons — et les 11,7 Mo que coûte gRPC maintenant que l'API d'administration
  l'apporte, ce qui explique l'existence de `nogrpc`.
- Une extension de certificat propre pour les groupes a été conçue et **mesurée**
  face à l'analyseur X.509 de Go, qui a refusé le certificat entier ; les groupes
  voyagent donc sous forme d'[URI tag]({{< relref "/security/nfs-certificates.md#what-the-certificate-carries" >}}).
