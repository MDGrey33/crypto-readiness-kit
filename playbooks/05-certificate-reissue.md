# 05 Certificate reissue

## Triggers

- A CA announces revocation of certificates (mis-issuance, validation error, incident), often within 24 hours or 5
  days under the CA/Browser Forum rules.
- A CA revokes its own intermediates. Example: Google Trust Services "will revoke all P-256 intermediates within the
  next 90 days" (page updated 5 Dec 2026, no date given,
  https://developers.google.com/public-key-infrastructure/updates/december2026-issuing-ca-defaults). Check whether any
  of your certificates chain to one of them (see "Before you start"), ask the CA for the date, and plan the reissue
  before it.
- Your private key may be exposed, or its algorithm or size is no longer accepted.
- A CA is distrusted by browsers or operating systems, or you move CA.
- A browser stops trusting a type of CA key. Chrome stops trusting CA keys that use ECDSA P-256 from 15 Mar 2027:
  every certificate that chains to such a CA needs a replacement before then, "issued by a CA that does not use an
  ECDSA P-256 key, ideally one that is CNSA 1.0 compliant" (Chrome, 3 Dec 2026,
  https://blog.google/security/keeping-https-connections-safe-in-chrome/).
- Moving to post-quantum or hybrid certificates where your platform supports them.

## Before you start

- Inventory of certificates: names, where each is installed (servers, load balancers, CDNs, appliances, mobile pins),
  issuing CA, key algorithm, expiry, renewal method (ACME or manual). Certificate Transparency search (for example
  crt.sh) finds certificates for your domains you didn't know about.
- For a distrust of a CA key type, record the issuing CA's key algorithm and that of every CA above it, root
  included, not only your own key's.
  - **The authoritative answer is your CA or hosting provider.** Ask which intermediates and roots your certificates
    chain to and which key each uses. Chrome's advice for its P-256 distrust is to "work with their CA or hosting
    provider", and it has told every CA using an affected key.
  - **Know the limit of a check from your side.** Each client builds its own path to a root it trusts, so the path
    can differ from one client to another, and from the certificates your server sends. Servers often leave out the
    root, or send a cross-signed root that leads some clients to a different one. Chrome builds its path from the
    Chrome Root Store. A check from your machine shows the path your machine's OpenSSL builds with its own root store.
  - **A first look from your side** (save the output; don't hide errors):
    `openssl s_client -connect host:443 -servername host -showcerts -verify_return_error </dev/null > chain.txt 2>&1; echo "exit $?"`.
    It only counts if it printed `exit 0` and `chain.txt` has no `verify error` or `Verification error` line. A
    `Verify return code: 0 (ok)` line isn't enough on its own: OpenSSL can print one even for an expired
    certificate. Any other exit, an error, or an empty file is no answer: fix the connection or the chain and run it
    again.
    - The `depth=` lines in `chain.txt` are the path that was verified, from your certificate (`depth=0`) up to the
      root (the highest depth).
    - `openssl storeutl -noout -text -certs chain.txt 2>/dev/null | grep -E 'Subject:|ASN1 OID'` lists the key of
      each certificate the server sent (`2>/dev/null` only drops OpenSSL's notes about the non-certificate text in
      the file). `prime256v1` is P-256 and `secp384r1` is P-384; an RSA certificate shows its `Subject:` line with no
      `ASN1 OID` line under it.
    - A certificate in the `depth=` lines that the server didn't send (usually the root) has no key in this list.
      Look it up in your trust store or ask your CA.
- Access to every place they are installed, and the order to replace them in.
- Pinning: any app or partner that pins your certificate or key must be updated first or they will break.
- Lifetimes: public TLS certificates are capped at 200 days since 15 March 2026, 100 days from 15 March 2027 and 47
  days from 15 March 2029. Manual reissue at scale isn't realistic; ACME automation is the preparation.

## Steps

1. **Generate new private keys** (never reuse the old key when the reissue is due to key exposure or algorithm
   change). Use the algorithm your plan sets. Keep keys in the secrets store or HSM.
2. Request the new certificates (ACME: force renewal; manual: CSR to the CA, or the CA's reissue function).
3. Install in the agreed order, behind load balancers first where possible; reload rather than restart when the server
   supports it.
4. Update pins, trust stores and partner configurations that reference the certificate or CA.
5. Revoke the old certificates once the new ones are served everywhere (immediately, if the key is exposed).
6. Update the inventory: serial numbers, fingerprints, expiry, date replaced.

## Verification

- `openssl s_client -connect host:443 -servername host </dev/null 2>/dev/null | openssl x509 -noout -serial -enddate -issuer`
  on every endpoint shows the new certificate.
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
