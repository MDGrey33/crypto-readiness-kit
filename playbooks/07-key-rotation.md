# 07 Key rotation

Signing keys (SSO, JWT, code, licences), API keys and tokens, SSH keys, service credentials, encryption keys in a KMS.

## Triggers

- An advisory says a key type, size or algorithm must be replaced, or a provider asks you to rotate.
- Possible exposure: a leak, a departed admin, a compromised host or CI system, a secret found in a repository.
- Moving signatures to post-quantum or hybrid algorithms.

## Before you start

- Inventory rows for the keys in scope: where they live, who uses or verifies them, how verifiers learn the new key
  (JWKS endpoint, metadata, pinned, compiled in).
- For signing keys: whether verifiers can accept two keys at once (overlap is what makes rotation safe).
- For keys that encrypt stored data: rotating the key-encryption key is not the same as re-encrypting the data
  (playbook 10).

## Steps

1. Generate the new key in the secrets store, KMS or HSM, with the algorithm your plan sets.
2. **Publish before use**: add the new public key to the verifiers (JWKS, SAML metadata, `authorized_keys`, trust
   stores, licence verifiers) while the old one is still accepted.
3. Switch signing or authentication to the new key.
4. Wait out the overlap: until tokens, sessions and caches signed with the old key have expired.
5. Remove the old key from verifiers; disable it, then destroy it under your retention rules (and revoke it where
   it is a certificate or API key).
6. For API keys and service credentials: create new, deploy to every consumer, confirm the old one shows no use, then
   revoke.
7. Update the inventory: key id, fingerprint, algorithm, date, next rotation.

## Verification

- New tokens or signatures carry the new key id; verifiers accept them.
- Logs show no use of the old key after the overlap.
- SSH: `ssh-keygen -lf` fingerprints match the inventory; old keys are gone from `authorized_keys` and host key lists.

## Rollback

- During the overlap: switch signing back to the old key; both are still trusted.
- After the old key is removed: roll forward with another new key. If exposure triggered the rotation, never re-enable
  the old key.
