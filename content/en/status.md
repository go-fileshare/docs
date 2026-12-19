---
title: "Status"
weight: 60
description: "Which fileshare release these pages describe, what each release added, what has been verified with real clients, and what is not implemented yet."
tags: [status, releases]
---

These pages describe **fileshare v0.54.4**.

{{< callout type="info" >}}
**Checking a release binary with `govulncheck -mode binary`**

From v0.31.2 the release binaries are built with `-ldflags "-w"` instead of `-s -w`: the DWARF debug information is dropped, the symbol table is kept. `govulncheck` reads that table, so on a downloaded binary it reports only the vulnerabilities of the packages that are actually linked in:

```sh
govulncheck -mode binary ./fileshare
```

On a binary stripped of its symbols, `govulncheck` falls back to the module level and also reports vulnerabilities of packages that are not linked (for example GO-2026-5932, `golang.org/x/crypto/openpgp`). The binaries are 7 to 10 % larger; there is no functional change.
{{< /callout >}}

{{< callout type="warning" >}}
**Security: take v0.31.1, not v0.31.0**

Under Go 1.27.2, `govulncheck` reports GO-2026-6809 as reachable in fileshare: `crypto/x509`'s `Certificate.Verify` did not reject known compromised intermediate certificates. It is fixed in Go 1.26.10 and 1.27.3. **v0.31.0's release binaries, built with an older Go, are affected.** v0.31.1 is built with Go 1.27.3 and its `go` directive is 1.27.3, so `go install` switches to the fixed toolchain by itself; its release binaries report `go1.27.3` in `go version -m`. The three UIs are rebuilt the same way (portal v0.3.2, console v0.3.5, explorer v0.3.2): only the toolchain changed, not their behaviour.
{{< /callout >}}

## What each release added

| | |
|---|---|
| v0.7.0 | a restricted share over NFS, with a [`kerberos` block]({{< relref "/protocols/nfs.md#the-refusal-that-used-to-be-permanent" >}}) |
| v0.8.0 | the [admin API]({{< relref "/administration/_index.md" >}}) over gRPC; [directory shares]({{< relref "/configuration/shares.md#a-directory-not-only-an-image" >}}); [`/healthz`, `/readyz`, `/metrics`]({{< relref "/administration/health.md" >}}) |
| v0.9.0 | [TLS]({{< relref "/security/tls.md" >}}) for WebDAV, S3 and NFS, from files or ACME; **WebDAV with passwords refused in the clear** |
| v0.10.0 | [reading the directory again]({{< relref "/administration/reload.md" >}}): `reload = "5m"`, `SIGHUP`, `ReloadDirectory` |
| v0.11.0 | [SFTP for people the identity provider vouches for]({{< relref "/protocols/sftp.md#people-the-identity-provider-vouches-for" >}}): its SSH CA, and opkssh |
| v0.12.0 | revocation: a [KRL]({{< relref "/security/revocation-lists.md" >}}) for the provider's SSH certificates, a CRL for [NFS identities from certificates]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.13.0 | [shared signals]({{< relref "/security/shared-signals.md" >}}): a CAEP `session-revoked` voids everything the provider issued before, on every protocol |
| v0.14.0 | the security review's fixes: [share names a protocol can carry]({{< relref "/administration/_index.md#what-it-will-and-will-not-touch" >}}), no share containing the configuration or its secrets, `source_roots` checked again at start, SSF `max_age` ≥ 1m and `retain` ≥ 169h |
| v0.15.0 | a [KRL from `ssh_krl_url` must be signed and dated]({{< relref "/security/revocation-lists.md#signed-and-dated-from-ssh_krl_url" >}}) |
| v0.16.0 | revocation lists [never go backwards]({{< relref "/security/revocation-lists.md#never-backwards-across-a-restart-too" >}}), across a restart with `ssh_krl_state_file` / `crl_state_file`; trust anchors and list files may not lie inside a share |
| v0.16.1 | requires Go 1.26.6: nine reachable standard-library advisories in 1.26.4 |
| v0.16.2 | an [NFS CRL's signature is checked before it is parsed]({{< relref "/security/nfs-certificates.md#revocation-the-crl" >}}) |
| v0.16.3 | [nobody is named by an unverified email]({{< relref "/protocols/webdav.md#a-token-over-the-one-protocol-that-can-carry-one" >}}) |
| v0.16.4 | tests only |
| v0.16.5 | tests only ([#36](https://github.com/go-fileshare/fileshare/issues/36): a test read a transport error as success) |
| v0.16.6 | the NFS refusal names both ways out: a `kerberos` block, or [`identity = "certificate"`]({{< relref "/security/nfs-certificates.md" >}}) |
| v0.16.7 | go-authn/oidc v0.2.2: an RSA key's size is counted in bits. Before, a 1024-bit key padded with zero octets verified a WebDAV token or an opkssh PK Token |
| v0.17.0 | a security audit's fixes: one share may not hold another; access files (`authorized_keys_file`, `dsn_file`, …) may not lie in a share; WebDAV never turns anonymous because a directory read came back empty; S3 honours `protocols`; a connection that has not authenticated within 30 s is closed; an opkssh session ends at `opkssh_max_age`; a revoked session stays revoked and is closed |
| v0.17.1 | go-authn/oidc v0.2.4 (no key set behind a redirect to http), servercert v0.3.0 (the ACME cache path checked like sshd's StrictModes), krl v0.5.0, revocation v0.3.0 |
| v0.17.2 | go-filesystems/s3 v0.3.0: S3 no longer tells an unauthenticated caller which access keys exist; presigned URLs work, last a week at most, and are refused before their own date |
| v0.18.0 | CI pins Go 1.27.1 instead of `stable` |
| v0.18.1 | `fileshare check` warns when an `oidc` block has no `domains`: a [provider's bare name reaches the local account of that name]({{< relref "/configuration/identity.md" >}}) |
| v0.19.0 | go-authn/directory v0.11.0: a `users "ldap"` block refuses a [cleartext bind to another machine]({{< relref "/configuration/identity.md" >}}); passwords are compared as digests, in constant time |
| v0.20.0 | [`local_names`]({{< relref "/configuration/identity.md" >}}): the provider's names are local names only when the `oidc` block says so (security audit F4) |
| v0.21.0 | [volumes]({{< relref "/administration/volumes.md" >}}): a privileged `fileshare provisioner` creates ZFS datasets, btrfs subvolumes and XFS/ext4 project-quota directories, and the admin API serves shares from them; a full directory share is one answer on every protocol; the admin socket's `allowed_uids` |
| v0.21.1 | a [full share]({{< relref "/administration/volumes.md#a-full-share" >}}) says so on SMB (`STATUS_DISK_FULL`) and NFS (`NFS3ERR_NOSPC` / `NFS3ERR_DQUOT`) |
| v0.22.0 | [`ssh_domains`]({{< relref "/protocols/sftp.md#certificates-meant-for-this-host-the-domain-grant" >}}): an SSH certificate is accepted only where its domain grant (`ssh-domain-grant@core.aai.geant.org`, the EuroHPC SSH CA profile) names this host, fail-closed; `ssh_accept_ungranted` lets in certificates with no grant |
| v0.22.1 | go-filesystems/sftp v0.5.1: a certificate [pinned to an address]({{< relref "/protocols/sftp.md#a-certificate-pinned-to-an-address" >}}) (`source-address`) is accepted from that address under `ssh_domains`, and on the provider's and OpenPubkey certificates; before, it was refused from every address |
| v0.22.2 | tests and documentation only: `source-address` is tested from `::1` and from a second IPv4 address (`127.0.0.2`), under `ssh_domains`, and on an OpenPubkey certificate; on Linux, under `FILESHARE_REQUIRE_JUDGE`, a missing judge fails instead of skipping |
| v0.23.0 | a [btrfs volume]({{< relref "/administration/volumes.md#the-size-a-client-sees" >}}) is the size of its quota over NFS, SMB and WebDAV (go-filesystems/nfs v0.7.0, smb v0.5.0, webdav v0.3.0 report the size at each query); before, btrfs showed the whole filesystem. A server whose shares come from the admin API no longer stops at start when it serves NFS and has no share yet |
| v0.24.0 | faster reads: a WebDAV GET of a directory or volume share goes out with `sendfile(2)` over plain HTTP (not over TLS), NFS reads and writes in 1 MiB (rtmax/wtmax), and SMB clients read more than 64 KiB per request (`CAP_LARGE_MTU`). On the CI runner, a 256 MiB file: WebDAV 6.6 GB/s, SMB 0.84, NFS 1.47 (one client) |
| v0.24.1 | security: an idle NFS connection no longer keeps the 3 MiB its largest call needed (24 idle connections held 59 MiB); an SMB frame header no longer makes the server allocate the 8 MiB it announces before the bytes arrive; an SMB request can no longer pay one credit for 4 GiB (go-filesystems/nfs v0.8.1, smb v0.6.1 and v0.6.2) |
| v0.25.0 | SFTP answers `limits@openssh.com`, so OpenSSH's `sftp` reads in up to 255 KiB (+25%); one session holds at most 1024 open handles (go-filesystems/sftp v0.6.0) |
| v0.26.0 | server-side copy on every protocol that has one: a WebDAV `COPY`, an SFTP `copy-data` (OpenSSH's `sftp cp`) and an SMB COPYCHUNK (Explorer, Linux `copy_file_range`) are made on the server, by `copy_file_range(2)` between files of the host — a reflink on btrfs and XFS, measured in CI as 0 bytes used for an 8 MiB copy. Security: a WebDAV `COPY` and every S3 `GET`/`HEAD` no longer read the whole file into memory; S3 streams objects of any size. Correction: v0.24.0's sendfile for WebDAV `GET` only happened on read-only shares — a wrapper hid it on writable ones; it happens on both since v0.26.0 |
| v0.27.0 | ACME: the certificate is asked for **at start**, not at the first connection — retried after 1 min, doubling up to 1 h, while the server keeps serving; a client that sends **no SNI** (connecting by IP address) is given the first domain's certificate instead of a failed handshake (go-authn/servercert v0.5.0). [HARICA]({{< relref "/security/tls.md#harica-gant-tcs-which-account-and-caa" >}}): only an Enterprise **Admin** (OV) account issues without a challenge, and CAA must allow `harica.gr` |
| v0.28.0 | the admin API is also served [over HTTPS for OIDC tokens]({{< relref "/administration/_index.md#over-https-for-oidc-tokens" >}}) — Connect, gRPC-Web and gRPC on one listener, one audience per server, callers named by subject or group per issuer — the first step towards the web and native UIs |
| v0.28.1 | security: built with Go 1.27.2 and golang.org/x/net v0.60.0, which fix GO-2026-6617 (an HTTP/2 HPACK race that could crash a server), GO-2026-6613, -6612, -6611, -6610 and -6603. The admin API over HTTPS speaks HTTP/2. `go install` now requires Go 1.27.2, and switches to it by itself |
| v0.29.1 | a [reload]({{< relref "/administration/reload.md" >}}) treats a group emptied in the directory as it treats a deleted one: it grants nothing, and the reload's notes say `group @x has no members: it grants nothing` (go-authn/directory v0.12.0, which tells an empty group from a missing one) |
| v0.29.2 | **binaries for NetBSD (amd64) and OpenBSD on arm64**: fileshare did not build on NetBSD, because awnumar/memcall v0.1.2, which it gets through memguard and OpenPubkey, uses `MADV_DONTDUMP`, a flag NetBSD lacks. memguard v0.23.0 and memcall v0.4.0 fix it upstream. Every release platform is now cross-built on every pull request. Since v0.29.1, every release carries a static binary per platform, with `SHA256SUMS` and a provenance attestation, on its [release page](https://github.com/go-fileshare/fileshare/releases) |
| v0.29.0 | WebDAV: [a `PROPFIND` of the root lists the shares]({{< relref "/protocols/webdav.md#the-root-and-uploads-in-pieces" >}}) (207; Depth infinity 403, writes 405), so a file manager can mount the whole server; an upload can go in pieces, each `Content-Range` appended where the last ended (go-filesystems/webdav v0.6.0) — what the [file explorer]({{< relref "/administration/_index.md" >}}) needs |
| v0.30.0 | go-authn/directory v0.14.0: a [`users "ldap"` block]({{< relref "/configuration/identity.md" >}}) reads by default what go-authn/authnd v0.11.0 publishes — people `(\|(objectClass=posixAccount)(objectClass=account)(objectClass=uidObject))`, groups `(\|(objectClass=posixGroup)(objectClass=groupOfNames))`, a `member` DN counting only when it is the DN of somebody the people search returned. ⛔ Against an institution's own directory, more entries are read by default; an explicit `user_filter` or `group_filter` is unchanged |
| v0.31.0 | [directories served as each person]({{< relref "/configuration/as-each-person.md" >}}): `identity = "system"` and an `identity` block; `fileshare serve` started as root starts a worker per person and share, running with their uid, gid and groups, and serves the protocols as `service_user`. SFTP and WebDAV only; uid 0, uids below `min_uid` and `deny_uids` are refused |
| v0.31.1 | security: built with Go 1.27.3, which fixes GO-2026-6809 (`crypto/x509`: `Certificate.Verify` did not reject known compromised intermediate certificates), reported reachable by `govulncheck`. `go install` now requires Go 1.27.3, and switches to it by itself. Dependency updates |
| v0.31.2 | release binaries are built with `-w` instead of `-s -w`: the symbol table is kept, so `govulncheck -mode binary` on a downloaded binary is precise. Binaries are 7 to 10 % larger. No functional change |
| v0.32.0 | [builds and serves on `GOOS=wasip1 GOARCH=wasm`](../operations/build-tags/#as-a-webassembly-container-wasip1), as a WebAssembly container in the go-wasmcontainers engine: WebDAV listening through the WasmEdge sockets extension (`stealthrocket/net/wasip1`). Build tags `nosql,noopenpubkey` (full, 11.5 MB gzip) or the WebDAV-only set (6.5 MB gzip); CI builds both. No signal handling on wasip1: the host ends the module |
| v0.34.0 | security, from an audit: an SFTP open of a file on a driver without random access (hfsplus, ntfs, xfs, apfs, btrfs, zfs, ufs) reads nothing, handles on one file share one snapshot freed at the last close, and a file over 64 MiB (or past 512 MiB of snapshots) is refused, where every handle used to hold its own copy of the whole file (64 handles on an 8 MiB file: 537 MB allocated, now 8.4 MB); go-filesystems/nfs v0.10.0 (a READ of such a file over 64 MiB answers `NFS3ERR_IO`, a partial owner `SETATTR` no longer sets the other id to 0). The portal v0.4.0 ends a session for every copy of its cookie at logout (the Administration page, "Logout") |
| v0.36.0 | the seven drivers that had no random access (hfsplus, ntfs, xfs, apfs, btrfs, zfs, ufs) now read by range: an SFTP open or an NFS READ reads only the extents of its window (holes as zeros), so a file over 64 MiB is read, where v0.34.0 refused it (a READ at 66 MiB of a 72 MiB file allocates 0 to 5.5 MB, against 75 to 538 MB). go-filesystems/nfs v0.11.1. The 64 MiB limits stay as the safety net for a driver without range reads |
| v0.37.0 | go-filesystems/ntfs v0.4.1: a compressed (LZNT1) stream of a real NTFS volume is read unit by unit too, instead of whole on the first read; what a read allocates is bounded by its window |
| v0.38.0 | NFS runs path operations concurrently for directory shares; go-filesystems/sftp v0.11.0, go-filesystems/nfs v0.12.0 |
| v0.39.0 | each file's real times are served (go-filesystems/interface v0.6.0 `TimesReader`) |
| v0.40.0 | tests for the SSH bridge, the KRL by id, key and authority, and certificate validity; dependency updates |
| v0.41.0 | go-filesystems/smb v0.10.0: an SMB client's set-times are applied |
| v0.42.0 | smb's `UnstorableTimes` is exposed as `unstorable_times` on a share |
| v0.43.0 | FAT and exFAT image shares store a client's set-times; go-filesystems/fat32 v0.13.0, exfat v0.6.0, hfsplus v0.8.0 |
| v0.44.0 | writable HFS+ image shares are opened for writing (go-filesystems/hfsplus v0.9.0) |
| v0.45.0 | an image the OS has mounted is served read-only |
| v0.45.1 | HFS+ images are not written unless a share opts in: `hfsplus_writable_max` defaults to `0` |
| v0.46.0 | go-filesystems/hfsplus v0.11.0: HFS+ is written in place through the share's own descriptor, and the opt-in stays; a reload reopens an HFS+ image when its opt-in changes whether it is written |
| v0.47.0 | go-filesystems/hfsplus v0.12.0 and the per-share option `hfsplus_durability` (`strict`, the default, `mounted` or `lazy`), which applies only to writable HFS+ image shares; an unknown value is refused at config load; a reload applies a changed level once the new share list is served |
| v0.48.0 | a client's flush reaches the medium: SMB FLUSH (go-filesystems/smb v0.11.0), NFS COMMIT and WRITEs asking for DATA_SYNC or FILE_SYNC (go-filesystems/nfs v0.14.0), and SFTP `fsync@openssh.com` (go-filesystems/sftp v0.13.0) sync the volume behind the share. A sync that failed keeps failing until the image is reopened. WebDAV and S3 have no flush request |
| v0.48.1 | a failed Sync on a positional file handle (fat32, exfat, ext4) is latched on the image: every later Sync on that image returns the error until the share is reopened, so a client is never told its data is durable after an error |
| v0.49.0 | an SFTP `fsync@openssh.com` syncs only the share that holds the handle's file (go-filesystems/sftp v0.15.0), where it used to sync every share the user may write; a failed volume fails only fsyncs of its own files. The `go` directive is now 1.27.4 (GO-2026-6859 in `net/http`) |
| v0.49.1 | the `hfsplus_durability` level is set before a reload is served, and a refused reload leaves the level as it was; a failed level change is logged with its consequence (the share accepts no write until reopened) |
| v0.49.2 | the reasons given for HFS+ writing staying opt-in now match what was measured: a durable small write is about 2.5 times slower than macOS's own driver at the default level and 1.6 times at `hfsplus_durability = "mounted"` (measured with go-filesystems/hfsplus v0.12.2) |
| v0.50.0 | SMB is served with Kerberos from the `kerberos` block, and `ntlm = false` is accepted; the keytab must be a regular file with the owner and mode the README states, and the identity comes from the ticket; S3: STS `AssumeRoleWithWebIdentity` and temporary credentials |
| v0.50.1 | kerberos: a user needs no credential here, and a name may hold an `@` |
| v0.51.0 | SMB 3.1.1 is served over QUIC; a nightly workflow fuzzes every target; the tests that import pkg/sftp stay out of the wasip1 test build |
| v0.52.0 | SMB signing and encryption are required of every client by default, except on a loopback address; `require_signing` and `require_encryption` override the default |
| v0.52.1 | the peer is read through go-authn/peercred |
| v0.52.2 | the image lock wrapper comes from go-filesystems/lockedfs |
| v0.52.3 | go-filesystems/exfat v0.9.0 |
| v0.53.0 | LXC containers and NFS parallelism are documented; the isolated child keeps its serve block; WebDAV Basic guesses are throttled; the admin OIDC requires `at+jwt` tokens; an `oidc` block that serves WebDAV or STS must name `client_id`, or the configuration is refused |
| v0.53.1 | the README states the throttle trade-offs exactly; no-place waiters are bounded per name and the pad cap is stated exactly; the CI tools are read from `tools/` side modules |
| v0.54.0 | NFS moves to go-filesystems/nfs v0.19.0: one HandleState per process, and an export identity per share |
| v0.54.1 | nfs refuses to export a share whose export identity was never drawn; `cli_test` never hands cobra a nil argument list |
| v0.54.2 | go-filesystems/nfs v0.19.3 |
| v0.54.3 | go-filesystems/nfs v0.20.0 |
| v0.54.4 | the launcher keeps a worker's descriptor open until the front acknowledges it; a front that could not receive the worker says so, and the launcher goes on to the next request; a refused receive is retried on macOS only |

{{< callout type="warning" >}}
**If you serve NFS, upgrade to v0.54.2 or later**

Earlier releases that serve NFS require a go-filesystems/nfs version with published security advisories:

- v0.53.1 and earlier: [GHSA-rrww-jg3c-wrr2](https://github.com/go-filesystems/nfs/security/advisories/GHSA-rrww-jg3c-wrr2) (high, fixed in nfs v0.17.0)
- v0.54.1 and earlier: [GHSA-x7r7-xfm5-hhgr](https://github.com/go-filesystems/nfs/security/advisories/GHSA-x7r7-xfm5-hhgr) (medium, fixed in nfs v0.19.3)
- v0.54.0 and v0.54.1 only: [GHSA-pg28-mjwc-p666](https://github.com/go-filesystems/nfs/security/advisories/GHSA-pg28-mjwc-p666) (low, fixed in nfs v0.19.1)

fileshare v0.54.2 requires nfs v0.19.3 and carries all three fixes; v0.54.3 moves to nfs v0.20.0.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrading to v0.21.0**

A **full directory share** answers differently. `EDQUOT` (a quota) and
`ENOSPC` are now one error, "no space left on device (the share is full)",
on every directory share, not only volumes: an `EDQUOT` that was WebDAV
`500` and NFS `NFS3ERR_IO` is now `507` and `NFS3ERR_NOSPC`, and SFTP's text
is that sentence, without the path. SMB still answers access denied. See
[a full share]({{< relref "/administration/volumes.md#a-full-share" >}}).
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrading to v0.20.0**

The provider's `alice` no longer gets the local `alice`'s shares. A site
whose provider's names are its local names adds `local_names = true` to the
`oidc` block (and sets `domains`); the server logs that line for each name
it refuses for want of it.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrading to v0.19.0**

A `users "ldap"` block pointing at `ldap://` on another machine without
`start_tls = true` **no longer starts**: use `ldaps://`, or StartTLS.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrading to v0.17.0**

A configuration with one share inside another, two shares on one source,
or an access file (`authorized_keys_file`, `dsn_file`, `bind_password_file`,
the `ssf` `ca_file`) inside a share **no longer starts**; the error names
the share and the path.
{{< /callout >}}

{{< callout type="warning" >}}
**Upgrading past v0.9.0**

A configuration serving WebDAV without TLS on an address other machines can
reach, with anybody to authenticate, **no longer starts**. Add `tls = true`
and a `tls` block, or `plaintext = true` behind a TLS-terminating proxy. See
[TLS]({{< relref "/security/tls.md#webdav-is-not-served-in-the-clear" >}}).
{{< /callout >}}

## Verified

These are things a client that this project did not write was made to do, not
assertions about the code.

- **macOS** mounts a share over SMB while `curl` is writing to the same image
  over WebDAV, and reads back what WebDAV wrote. Bob's WebDAV write to a share
  he may only read is `403`; a wrong password is `401`.
- **go-smb2** — a client this project did not write — drives twenty concurrent
  reads through SMB while twenty run through WebDAV, under `-race`, in CI.
- The access rules are checked **through every protocol** rather than in the
  configuration alone: alice writes and bob does not, over SMB and over WebDAV,
  and NFS is not offered the share at all.
- SFTP certificates are verified against **OpenSSH's own client**, which also
  refuses the same key once its certificate is moved aside.
- NFS identities from certificates were measured with a **real Linux client**
  (kernel 6.17, ktls-utils 0.9) in go-filesystems/nfs's CI — which is how
  [`MNT` in the clear and `tlshd`'s pitfalls]({{< relref "/security/nfs-certificates.md#measured-with-a-real-linux-client" >}})
  were found.
- The KRL's unsigned form is a measurement: OpenSSH 9.6 and 10.3 read a signed
  KRL and skip the signature (go-authn/krl, against both).
- **go-authn/bridge's interop lane** ([#12](https://github.com/go-authn/bridge/pull/12),
  [#17](https://github.com/go-authn/bridge/pull/17)) judges fileshare v0.13.0
  against the real bridge: the KRL, the CRL over NFS, WebDAV tokens revoked over
  shared signals, an IdP disabled by scope, and opkssh over shared signals.

## Not yet

**Writes over S3.** `PUT` and `DELETE` answer 403. The library can write, but
a share a person may only read has to refuse at the same place SFTP does, and
that is not wired. Refusing beats a half-written object.

**`--isolate` with an `admin` or a `metrics` block.** Refused: there is no one
process an API change could be applied to. See
[one process per protocol]({{< relref "/operations/isolation.md#not-with-an-admin-or-a-metrics-block-yet" >}}).

**A person per user on a shared Linux NFS client, from a certificate.** A Linux
client attaches the certificate to a mount, so every user of the mount is the
person it names. That is a property of the client, and the answer there is
`sec=krb5`. See [what it cannot promise]({{< relref "/security/nfs-certificates.md#what-it-cannot-promise" >}}).

[S3 itself]({{< relref "/protocols/s3.md" >}}) has shipped: a share is a bucket, served over
the same per-user tree SFTP uses.

## Measured, and stated as measured

Claims in these pages that are insurance or measurement rather than
reproductions of a defect, and are written that way in the source too:

- Eight goroutines writing through an unwrapped fat32 driver under `-race`
  produce no race today. The [shared lock]({{< relref "/operations/locking.md" >}}) is insurance
  on a contract — `go-filesystems/interface` promises nothing about concurrent
  path-based calls — not a fix for an observed failure.
- The [build-tag sizes]({{< relref "/operations/build-tags.md" >}}) were measured, including the
  13.2 MB that `hashicorp/go-plugin` costs on its own, which is what decided
  against a plugin framework — and the 11.7 MB gRPC costs now that the admin API
  brings it, which is why `nogrpc` exists.
- A group-tag certificate extension of its own was designed and **measured**
  against Go's X.509 parser, which refused the whole certificate; the groups
  travel as [tag URIs]({{< relref "/security/nfs-certificates.md#what-the-certificate-carries" >}})
  instead.
