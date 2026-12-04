# 02 Classical cryptography assumed broken (emergency)

For the day an advisory says RSA or elliptic-curve keys (or a size of them) must be considered compromised, or a
practical attack is published. As of 4 December 2026 this has **not** happened. Prepare it so that it is a known
procedure if it does.

## Triggers

- A government agency, standards body or major vendor states on its official site that an algorithm or key size you
  use is practically broken, or must be treated as such, with immediate action. A post on social media is a lead to
  verify, not a trigger.
- Proof-of-concept attack code appears against an algorithm you use.

## Before you start

- Prepare **now**, not on the day: your inventory sorted by what the broken algorithm protects; playbooks 03, 05, 07,
  08 and 10 rehearsed; the provider register current; a call list of owners.
- Decide in advance who can declare the emergency and approve service interruptions.

## Steps

1. **Verify** the advisory at source (`advisory-response` step 1). Read exactly what is broken: which algorithms,
   which sizes, classical or quantum, practical cost, whether keys must be presumed already compromised.
2. **Triage by consequence**, from the inventory:
   - *Authentication you rely on now* (TLS server keys, SSH host keys, SSO and token signing keys, code-signing and
     update keys): an attacker could impersonate you or push malicious updates. Highest priority.
   - *Recorded traffic and stored data*: anything protected by the broken key exchange may be readable. Treat secrets
     that crossed it (passwords, API keys, session tokens) as exposed.
   - *Integrity of signed artefacts*: signatures can be forged from now on, and possibly backdated.
3. **Switch key exchange and signatures** to post-quantum or hybrid where supported (playbook 01). Disable the broken
   algorithm where clients allow. Where they don't, isolate the service.
4. **Replace keys and certificates** made with the broken algorithm (playbooks 05, 07). Revoke the old ones.
5. **Rotate secrets that travelled over the broken protocol**: API keys, tokens, service passwords, and **user
   passwords only if they crossed it or their hashes are exposed** (playbook 08).
6. **Freeze trust in old signatures**: stop accepting artefacts signed only with the broken algorithm after a stated
   date; re-sign what you distribute (playbook 11).
7. **Communicate**: customers, partners and staff, what you changed and what they must do. Involve legal and
   compliance: a regulator may need notice within fixed hours (NIS2: early warning within 24 hours; GDPR: 72 hours for
   a personal data breach).

## Verification

- Scans show the broken algorithm is no longer offered (testssl.sh, ssh-audit, CBOM rescan).
- Old certificates are revoked and no longer served; new key fingerprints recorded.
- Monitoring for misuse of old credentials (logins with rotated keys, old certificates seen in the wild).

## Rollback

There is no rollback to a broken algorithm. Roll back individual changes that broke service by restoring the previous
**configuration with new keys**, not old keys. Where a service can't run without the broken algorithm, keep it isolated
(no internet exposure, allow-listed peers) until it is replaced.
