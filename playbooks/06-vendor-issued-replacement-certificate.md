# 06 Vendor-issued replacement certificate

For "here is your new certificate, install it now", whether from a CA, a SaaS or appliance vendor, or a partner who
issues client certificates. This is also a common phishing script.

## Triggers

- A vendor or CA sends, or makes available, a replacement certificate, key pair or trust bundle, usually urgently.
- A partner rotates the client certificate or CA they require you to present or trust.

## Before you start

- **Verify through a separate channel**: log in to the vendor's console yourself, or call a known number, and confirm
  the notice and the certificate's fingerprint. Never install a certificate or key received only by email or chat.
- Prefer that **you generate the key** and send a CSR. A vendor that generated your private key holds a copy of it.
  Ask why, and whether you can supply a CSR instead.
- Know where the current certificate or trust anchor is installed (inventory), and who depends on it.

## Steps

1. Download the replacement from the vendor's authenticated console or API (not from the email).
2. Compare its fingerprint with the one the vendor published or read to you (`openssl x509 -noout -fingerprint -sha256 -in cert.pem`).
3. Check it: subject and names, issuer, validity dates, key algorithm and size, intended usage.
4. If it includes a private key, import it yourself, not through the assistant, so the key never enters the session: straight
   into the secrets store or HSM; delete transient copies, and
   plan to replace it with a key you generate.
5. Install alongside the old one where the software allows both; switch over; then remove the old one.
6. Record in the inventory and the advisory log: source, fingerprint, how it was verified.

## Verification

- The endpoint presents the new certificate (or trusts the new CA) and the partner confirms connections succeed.
- The fingerprint you installed matches the one verified out of band.

## Rollback

- Re-enable the previous certificate or trust anchor if it is still valid and not reported compromised; tell the
  vendor; retry after fixing.
- If the vendor said the old one is compromised, roll forward only.
