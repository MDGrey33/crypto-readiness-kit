# 05 Certificate reissue

## Triggers

- A CA announces revocation of certificates (mis-issuance, validation error, incident), often within 24 hours or 5
  days under the CA/Browser Forum rules.
- Your private key may be exposed, or its algorithm or size is no longer accepted.
- A CA is distrusted by browsers or operating systems, or you move CA.
- Moving to post-quantum or hybrid certificates where your platform supports them.

## Before you start

- Inventory of certificates: names, where each is installed (servers, load balancers, CDNs, appliances, mobile pins),
  issuing CA, key algorithm, expiry, renewal method (ACME or manual). Certificate Transparency search (for example
  crt.sh) finds certificates for your domains you didn't know about.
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
- External check (testssl.sh, your monitoring) from outside your network.
- Old serial numbers are revoked (CA console or OCSP/CRL check).

## Rollback

- Before the old certificate is revoked: re-install it from your backup if the new one breaks a client, then fix and
  retry.
- After revocation, roll forward only: issue another new certificate.
