# 05 Certificate reissue

## Triggers

- A CA announces revocation of certificates (mis-issuance, validation error, incident), often within 24 hours or 5
  days under the CA/Browser Forum rules.
- A CA revokes its own intermediates. Example: Google Trust Services "will revoke all P-256 intermediates on or
  before March 15, 2027" (page updated 7 Dec 2026,
  https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults). Check whether any
  of your certificates chain to one of them (see "Before you start"). That date is the latest it gives, so ask the CA
  when yours will be revoked, and plan the reissue before it.
- Your private key may be exposed, or its algorithm or size is no longer accepted.
- A CA is distrusted by browsers or operating systems, or you move CA.
- A browser or operating system stops trusting a type of CA key. For ECDSA P-256:
  - **Windows, 23 Feb 2027:** Microsoft plans to remove trust in P-256 root certificates in the Microsoft Trusted
    Root Program. Other Microsoft products' plans are being evaluated (Microsoft, 4 Dec 2026,
    https://github.com/TrustedRootProgram/Program-Requirements/blob/main/Announcements.md).
  - **Edge, by 15 Mar 2027:** Edge plans to stop trusting site certificates chaining to a CA with a P-256 key
    (Microsoft Edge, 4 Dec 2026,
    https://blogs.windows.com/msedgedev/2026/12/04/post-quantum-certificate-changes-coming-to-microsoft-edge/).
  - **Chrome, 15 Mar 2027:** Chrome plans to stop trusting P-256 CA keys in chains to roots in the Chrome Root Store.
    This change does not block P-256 CAs in locally trusted private PKIs (Chrome, 3 Dec, updated 11 Dec 2026,
    https://blog.google/security/keeping-https-connections-safe-in-chrome/).
  - **Apple, 15 Mar 2027:** Apple will block P-256 CA certificates currently in its Root Program for every trust
    purpose. Its policy also bars CA owners from signing P-256 subordinate CA certificates and, from 15 Jan 2027,
    from using P-256 CA keys to sign subscriber certificates or precertificates (Apple Root Program Policy 2.1,
    effective 10 Dec 2026, https://github.com/apple/apple-root-program/pull/3/files).
- Check which trust programs your clients use and replace affected chains before their applicable deadlines; aiming
  for 23 Feb 2027 covers the earliest trust-removal date above. Ask the CA about earlier revocation dates too.
- Moving to post-quantum or hybrid certificates where your platform supports them.
- Moving off P-256 before any deadline, as an interim step (`reference/current-facts.md`, short version point 6).

## Before you start

- Inventory of certificates: names, where each is installed (servers, load balancers, CDNs, appliances, mobile pins),
  issuing CA, key algorithm, expiry, renewal method (ACME or manual). Certificate Transparency search (for example
  crt.sh) finds certificates for your domains you didn't know about.
- **The target until post-quantum certificates are available:** P-384 or RSA-3072 for your own certificate's key,
  and no P-256 key anywhere in the chain above it (intermediates, cross-signs, root). The announced trust changes have
  different scopes and dates: Windows' root-program change is earliest, 23 Feb 2027; Edge, Chrome and Apple follow
  by or on 15 Mar 2027 (see Triggers). For your own key it is Chrome's strong advice, not yet a rule. Chrome's notice
  recommends "P-384, or RSA with a modulus of at least 3072 bits", in line with CNSA 1.0 (dated sources in
  `reference/current-facts.md`, "What to use in the meantime"). These are interim: plan the move to post-quantum
  certificates too (playbook 01, step 5).
- For a distrust of a CA key type, record the issuing CA's key algorithm and that of every CA above it, root
  included, not only your own key's.
  - **The authoritative answer is your CA or hosting provider.** Ask which intermediates and roots your certificates
    chain to and which key each uses. Chrome's advice for its P-256 distrust is to "work with their CA or hosting
    provider", and it has told every CA using an affected key.
  - **Know the limit of a check from your side.** Each client builds its own path to a root it trusts, so the path
    can differ from one client to another, and from the certificates your server sends. Servers often leave out the
    root, or send a cross-signed root that leads some clients to a different one. Chrome's public-root change concerns
    paths to the Chrome Root Store; locally trusted private PKIs are outside that change. A check from your machine
    shows the path your machine's OpenSSL builds with its own root store.
  - **A first look from your side** (save the output; don't hide errors):
    `openssl s_client -connect host:443 -servername host -showcerts -verify_return_error </dev/null > chain.txt 2>&1; echo "exit $?"`.
    It only counts if it printed `exit 0` and `chain.txt` has no `verify error` or `Verification error` line. A
    `Verify return code: 0 (ok)` line isn't enough on its own: OpenSSL can print one even for an expired
    certificate. Any other exit, an error, or an empty file is no answer: fix the connection or the chain and run it
    again.
    - The `depth=` lines in `chain.txt` are the path that was verified, from your certificate (`depth=0`) up to the
      root (the highest depth).
    - `openssl storeutl -noout -text -certs chain.txt 2>/dev/null | grep -E 'Subject:|Public-Key:|ASN1 OID'` lists
      the key of each certificate the server sent, yours first (`2>/dev/null` only drops OpenSSL's notes about the
      non-certificate text in the file). `prime256v1` is P-256 and `secp384r1` is P-384; an RSA certificate shows its
      size on the `Public-Key:` line (for example `(3072 bit)`) and no `ASN1 OID` line.
    - A certificate in the `depth=` lines that the server didn't send (usually the root) has no key in this list.
      Look it up in your trust store or ask your CA.
- Access to every place they are installed, and the order to replace them in.
- Pinning: any app or partner that pins your certificate or key must be updated first or they will break.
- Lifetimes: public TLS certificates are capped at 200 days since 15 March 2026, 100 days from 15 March 2027 and 47
  days from 15 March 2029. Manual reissue at scale isn't realistic; ACME automation is the preparation.

## Steps

1. **Generate new private keys** (never reuse the old key when the reissue is due to key exposure or algorithm
   change). Use the algorithm your plan sets; until post-quantum certificates are available, that is P-384 or
   RSA-3072 (see "Before you start"). Keep keys in the secrets store or HSM.
   - By hand, one key file per certificate, readable only by you and never written over an existing file (`set -C`
     makes the shell refuse to overwrite it; choose another name if it does):
     `(umask 077; set -C; openssl genpkey -algorithm EC -pkeyopt ec_paramgen_curve:P-384 > example.org.key)` (P-384)
     or `(umask 077; set -C; openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:3072 > example.org.key)`
     (RSA-3072).
   - ACME clients choose the key for you, and their defaults may still be P-256: Certbot's default is ECDSA P-256
     (`secp256r1`). Ask for P-384 with `--key-type ecdsa --elliptic-curve secp384r1`, or RSA-3072 with
     `--key-type rsa --rsa-key-size 3072`; for an existing certificate add `--cert-name <name> --force-renewal`. For
     other clients, check their key-type setting.
   - A P-384 certificate needs clients that offer P-384: a TLS 1.2 client that doesn't can't connect to a server
     that has only that certificate. If you must serve such clients, keep an RSA-3072 certificate for them.
2. Request the new certificates (ACME: force renewal; manual: CSR to the CA, or the CA's reissue function). Ask the CA
   which intermediate and root will sign them, and their keys: an RSA-3072 or P-384 certificate can still chain to a
   P-256 intermediate.
3. Install in the agreed order, behind load balancers first where possible; reload rather than restart when the server
   supports it.
4. Update pins, trust stores and partner configurations that reference the certificate or CA.
5. Revoke the old certificates once the new ones are served everywhere (immediately, if the key is exposed).
6. Update the inventory: serial numbers, fingerprints, expiry, date replaced.

## Verification

- `openssl s_client -connect host:443 -servername host </dev/null 2>/dev/null | openssl x509 -noout -serial -enddate -issuer`
  on every endpoint shows the new certificate.
- Your own certificate's key is the one you chose: in the listing from "Before you start", the first certificate shows
  `secp384r1`, or `Public-Key: (3072 bit)` or larger with no `ASN1 OID` line.
- After a reissue for a CA key distrust: your CA or hosting provider confirms that no CA in the new certificate's
  chains uses the distrusted key type, and the first look in "Before you start" counts (`exit 0`, no verification
  error) with no distrusted key (for P-256, no `prime256v1`) on any CA certificate in it, the root included.
  A run that fails, prints nothing or leaves a CA's key unchecked is not a pass.
- External check (testssl.sh, your monitoring) from outside your network.
- Old serial numbers are revoked (CA console or OCSP/CRL check).

## Rollback

- Before the old certificate is revoked: re-install it from your backup if the new one breaks a client, then fix and
  retry.
- After revocation, roll forward only: issue another new certificate.
