# 10 Data at rest and archives

Stored data is exposed to "harvest now, decrypt later" when copies may have been taken and their keys are protected by
RSA or elliptic-curve cryptography (key wrapping, key exchange, PGP or S/MIME encryption to RSA/ECC keys).

## Triggers

- Long-lived confidential data (records kept for years, backups, archives, exported datasets) is encrypted to, or with
  keys wrapped by, RSA/ECC keys.
- An advisory says an algorithm protecting stored data is weak, or a key-encryption key was exposed.
- Moving key wrapping or encrypted exchange to post-quantum (ML-KEM) or symmetric-only schemes.

## Before you start

- Inventory: what is stored, where (including offsite and cloud copies), how it is encrypted, key hierarchy (which key
  wraps which), retention, who can restore.
- Symmetric encryption at 256 bits (AES-256) is not threatened by known quantum attacks. The exposure is usually in
  how its keys are wrapped or exchanged, or in data encrypted directly to RSA/ECC keys (PGP, S/MIME, some backup
  tools).
- Capacity and time: re-encrypting large archives takes long; prioritise by sensitivity and retention.

## Steps

1. Delete what you no longer need to keep, with your records or legal owner's sign-off (retention rules, legal holds).
   Data you don't hold can't be decrypted later.
2. For data whose content keys are symmetric: **re-wrap the content keys** under a key-encryption key that is symmetric
   (KMS/HSM-held) or post-quantum, and destroy the old wrapped copies.
3. For data encrypted directly to RSA/ECC keys (PGP/S/MIME archives, some backup formats): decrypt and re-encrypt with
   the new scheme, in a controlled environment, then, with the same sign-off, destroy the old copies including offsite ones where you control
   them.
4. Change backup tooling settings so new backups use the new scheme.
5. Record which archives were re-protected and which can't be (copies held by third parties, tapes in another
   jurisdiction), with the residual risk.

## Verification

- Sample restores from re-protected archives succeed with the new keys only.
- The old key-encryption keys are disabled; no data still depends on them (KMS key usage reports).

## Rollback

- Keep the old encrypted copies until restores from the new ones are verified; then destroy them. Before that point,
  restore from the old copies if the new ones fail.
