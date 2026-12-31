# 01 Move RSA and elliptic-curve uses to post-quantum

The proactive migration. As of 4 December 2026 this is the main recommendation: NSA (2 Dec 2026) advises an
immediate push to post-quantum cryptography, and Cloudflare's CEO said to "assume anything that uses RSA or Elliptic
Curve cryptography". NIST's dates (30 Dec 2026): elliptic curves under 384 bits, P-256 and Ed25519 included, are
deprecated now and disallowed after 31 December 2027, except for verifying signatures and recomputing keys for data
already protected; RSA and P-384 are deprecated after 2028; a general disallow is planned after 2032
(`reference/current-facts.md`).

**Which algorithms first** (US agencies' joint statement, 30 Dec 2026): DSA, deprecated Diffie-Hellman groups (such
as IKE groups 22, 23 and 24) and pairing-based cryptography "should be mitigated immediately": by configuring or
updating to approved cryptography, by compensating controls that remove the exposure, or by added layers of protection
until the update is in place. Elliptic curves other than P-384 and P-521, such as P-256 and Ed25519, "should be
quickly transitioned". RSA is not on its list. Mitigate the first group wherever it is, whatever step below it falls
under; then follow the steps, with P-256 and Ed25519 ahead of RSA and P-384 within each. The statement also puts
high-value systems first and weighs long-term sensitive data, keys underpinning trust and authentication,
internet-facing exposure and time to transition.

## Triggers

- An advisory or regulator tells you to transition to post-quantum cryptography, or sets a date.
- Your inventory shows RSA, DH, ECDH, ECDSA or EdDSA protecting data that must stay secret for years, or identities
  that others rely on.
- A provider announces post-quantum support you can switch on.

## Before you start

- Inventory done for the systems in scope; each quantum-vulnerable item has an owner.
- Know your software versions: post-quantum key exchange needs, for example, OpenSSL 3.5+ (offers ML-KEM and prefers
  `X25519MLKEM768` by default), OpenSSH 9.9+ (`mlkem768x25519-sha256`, default from 10.0), current browsers, current
  Go/Java/.NET runtimes, or your vendor's PQ release. SSH host and user keys with hybrid post-quantum signatures need
  OpenSSH 10.6+ (`ssh-mldsa44-ed25519`) or 10.7+ (`ssh-mldsa87-p384`) on both ends.
- A test environment, or a canary host, and a way to see which algorithm each connection negotiated.
- Clients you don't control (old devices, partners): know them, because a server that only offers post-quantum options would
  lock them out. Hybrids keep classical clients working.

## Steps

1. **Key exchange first** (harvest-now-decrypt-later): enable hybrid groups on TLS 1.3 servers, proxies, load balancers
   and CDNs (`X25519MLKEM768`; consider `SecP384r1MLKEM1024` / ML-KEM-1024 where long-lived secrecy matters and
   performance allows). Move remaining TLS 1.2 endpoints to 1.3. Then SSH (`mlkem768x25519-sha256`), VPN/IPsec (vendor PQ
   options, RFC 9370 style hybrid IKEv2), internal service-to-service TLS and database connections.
   - SSH's host and user keys are signatures, so they belong with step 4, but SSH already has hybrid post-quantum key
     types for them: `ssh-mldsa44-ed25519` (OpenSSH 10.6+) and `ssh-mldsa87-p384` (10.7+). OpenSSH 10.7 puts both
     first in its default signature preference, and makes ECDSA P-384 the default type for new keys, in line with its
     stated preference for interim classical algorithms with more security margin (`reference/current-facts.md`).
   - Ed25519 SSH keys, `ssh-keygen`'s default before OpenSSH 10.7, are now named: the 30 Dec 2026 US statement lists
     Ed25519, and NIST deprecates it now and disallows it after 31 December 2027 except for verifying old signatures.
     Find yours with `for f in ~/.ssh/*.pub; do ssh-keygen -lf "$f"; done` and the host keys in your inventory, and
     replace user and host keys as playbook 07 does: with `ssh-mldsa44-ed25519` (`ssh-keygen -t ssh-mldsa44-ed25519`,
     OpenSSH 10.6+) where the other end accepts it, otherwise ECDSA P-384 (`ssh-keygen -t ecdsa -b 384`).
   - **Where hybrid isn't available, prefer P-384** (`secp384r1`) over X25519 and P-256 for the classical exchange.
     That is this kit's interim choice, in line with CNSA 1.0, which uses P-384 for key exchange. Mozilla recommends
     enabling P-384 for key exchange where `X25519MLKEM768` can't be deployed, TLS 1.2 included, and Firefox will put
     P-384 ahead of X25519 and P-256 (`reference/current-facts.md`, "What to use in the meantime"). Keep X25519 and
     P-256 enabled last, for clients that offer nothing else.
   - Listing `secp384r1` after the hybrid group is not enough: a TLS 1.3 server takes the key share the client sent,
     for example X25519 or P-256, even when P-384 is on both lists. With OpenSSL 3.5 or later, put groups of equal
     preference in tuples separated by `/`, so the server asks the client for a better key share when it supports
     one, and turn on server preference for TLS 1.2:
     `X25519MLKEM768:SecP384r1MLKEM1024/secp384r1/X25519:prime256v1`. In nginx built on OpenSSL 3.5 or later that is
     `ssl_ecdh_curve X25519MLKEM768:SecP384r1MLKEM1024/secp384r1/X25519:prime256v1;` with
     `ssl_prefer_server_ciphers on;`. Other servers and CDNs: check where they let you set the groups and their order.
     A client that supports P-384 but sent another key share takes one extra round trip.
2. **Make algorithm choices configuration**, not code, wherever you touch them (crypto-agility). Record each in the
   inventory.
3. **Re-protect long-lived stored data** whose keys are wrapped or exchanged with RSA/ECC (playbook 10).
4. **Signatures** as your platforms support them: code signing, firmware, internal CAs, SSO/JWT signing, licence
   signing. Plan ML-DSA (FIPS 204) or SLH-DSA (FIPS 205), hybrid or dual-signed where verifiers are mixed. Keep the
   ability to rotate classical keys quickly in the meantime (playbook 07, 11).
5. **Public TLS certificates**: post-quantum WebPKI certificates depend on browsers and CAs (for example Merkle Tree
   Certificates, piloted in 2026). Follow your CA's and CDN's dates, and make issuance fully automated now (playbook 05).
   Until then, use P-384 or RSA-3072 keys, with no P-256 key in the chain (playbook 05, "Before you start"). A P-384
   certificate needs clients that offer P-384; keep an RSA-3072 certificate for TLS 1.2 clients that don't.
6. **Vendors**: ask each for its post-quantum plan and date (provider register). Put post-quantum requirements into
   purchases and renewals (NSA: specify CNSA 2.0 in acquisitions, for US national security systems).
7. **What can't move**: isolate it, monitor it, set a replacement date.

## Verification

- TLS: `openssl s_client -connect host:443 -groups X25519MLKEM768` (OpenSSL 3.5+) connects; or `testssl.sh` shows the
  hybrid group; browsers' developer tools (Security tab) show the key exchange; your CDN's analytics show the share of
  post-quantum connections.
- TLS without hybrid: `openssl s_client -connect host:443 -servername host -groups X25519:prime256v1:secp384r1 </dev/null 2>&1 | grep "Temp Key"`
  offers the three classical groups and no hybrid. `secp384r1` means such a client gets P-384, the fallback this kit
  recommends; `X25519` or `prime256v1` means it gets that group instead. It doesn't show that the server still accepts
  X25519 or P-256: to check that older clients still connect, run the same command with `-groups X25519`, then with
  `-groups prime256v1`; a failed handshake means those clients can't. Add `-tls1_2` to check TLS 1.2 clients too: the
  group a server picks can differ between TLS 1.3 and 1.2.
- SSH: `ssh -vv host 2>&1 | grep "kex: algorithm"` shows `mlkem768x25519-sha256` (or `sntrup761x25519-sha512`).
- Classical-only clients that must keep working still connect (test with one).
- Inventory rows updated: algorithm, date changed, verified by whom.

## Rollback

- Remove the hybrid group from the server's preferred list (keep classical groups enabled throughout; they are the
  fallback). Reload; confirm the affected clients connect.
- For signatures: keep classical signatures valid alongside new ones until every verifier accepts the new ones; roll
  back by publishing the classical-signed artefact.
- Note what broke (some middleboxes mishandle large hybrid key shares) and the fix before retrying.
