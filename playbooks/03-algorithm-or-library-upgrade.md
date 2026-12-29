# 03 Algorithm or library upgrade

## Triggers

- "Upgrade to <library> x.y", "disable <algorithm/cipher/group>", "this version mishandles <algorithm>".
- A vendor or distribution ships a cryptographic fix or adds post-quantum options you need.
- Your plan calls for a library new enough to offer ML-KEM/ML-DSA (for example OpenSSL 3.5, released 8 April 2025,
  long-term support to April 2030).
- An advisory weakens ML-KEM itself, or its structured lattices, and a standards body names a backup.
- OpenSSH's next release after 10.7 (28 Dec 2026) is announced to disable by default finite-field Diffie-Hellman
  (`diffie-hellman-*`) in the client and elliptic-curve Diffie-Hellman for prime fields under 384 bits in the server
  (`reference/current-facts.md`). It is a plan, one change on each side. If it ships as announced, an upgraded client
  on its defaults stops offering finite-field Diffie-Hellman, so SSH servers that offer only finite-field
  Diffie-Hellman can't agree on a key exchange with it; and an upgraded server on its defaults stops accepting
  elliptic-curve Diffie-Hellman under 384 bits, so SSH clients that offer only elliptic-curve Diffie-Hellman under 384
  bits (no post-quantum or larger-curve option) can't connect to it. Find both kinds of peer before you upgrade
  (step 2).

## Before you start

- From the inventory and a CBOM or SBOM: every place the library or algorithm is used, including statically linked and
  vendored copies, container base images, language runtimes, appliances.
- Release notes of the target version: changed defaults (OpenSSL 3.5, for example, changed default TLS groups and
  `req`/`cms` encryption defaults), removed algorithms, API changes.
- Test environment, and a list of peers (clients, partners, devices) that must still connect.
- Switching away from ML-KEM: the backups are HQC (NIST's choice; check its standard is published) and FrodoKEM
  (recommended by Germany's BSI; France's ANSSI calls it a conservative option for high-security applications where
  its performance and bandwidth cost is acceptable), each used in hybrid mode. Both have much bigger keys and messages
  (sizes in `reference/current-facts.md`, "If ML-KEM weakens"), so check packet sizes, handshake time and anything with
  a fixed buffer or message limit (embedded devices, UDP-based protocols) in test first.

## Steps

1. Upgrade in test; run the application's tests and a connection test against each kind of peer.
2. Where an algorithm must be disabled: first log which peers still negotiate it (server logs, TLS/SSH audit), contact
   them, then disable it. For SSH servers, OpenSSH 10.7's `ssh-keyscan -O json <host>` prints one JSON object per
   connection, with the key exchanges the server offers (`kex_algs`) and what was negotiated; OpenSSH meant it as
   input for Cryptography Bill of Materials (CBOM) tooling. It shows the server side only; SSH clients are found from
   your servers' logs and your client inventory.
3. Roll out by ring: canary host, a small share, then all. Rebuild container images and redeploy; don't patch running
   containers.
4. Update appliances and managed services through their vendors; record the vendor's fixed version and date.
5. Update the inventory (versions, algorithms) and the CBOM/SBOM.

## Verification

- Version check on every host (`openssl version -a`, package manager, image digests).
- Scanners show the disabled algorithm is gone and the new options are offered.
- Error rates and handshake failures are flat after the change.

## Rollback

- Keep the previous package or image tagged; redeploy it if handshakes or the application fail.
- For a disabled algorithm: re-enable it only for the peers that need it (per-listener or per-client configuration),
  with a deadline, rather than everywhere.
