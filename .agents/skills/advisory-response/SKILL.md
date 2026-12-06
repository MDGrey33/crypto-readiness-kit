---
name: advisory-response
description: When an advisory, vendor email, CA notice or news item about cryptography arrives, check it is genuine, work out what it asks and which of the user's systems it touches, pick the playbook, adapt its steps to their inventory and log the response. Use for "we got this email from our CA", "NSA says...", "do we need to reset passwords", or an actionable item from a news check.
---

# Responding to an advisory

## 1. Is it genuine?

Advisories are a favourite phishing pretext ("your certificate is compromised, install this one now", "reset your
password here"). Before acting:

- Find the same notice on the provider's or agency's own site, reached by typing the address yourself, not by a
  link in the message.
- Never install a certificate, key or software received by email or chat without verifying it through a separate,
  known channel (the provider's console, a published fingerprint, a call to a known number).
- Check the sender against the provider register (`providers.md`): is this the address you agreed with them?
- If it fails verification, report it to their security team as phishing.

## 2. What does it ask?

Classify it. One advisory can be several of these:

| It says | Playbook |
|---|---|
| Move off RSA / elliptic curves; enable post-quantum or hybrid | 01 |
| A widely used algorithm is broken or must be assumed broken | 02 |
| Upgrade a library, protocol or algorithm | 03 |
| Move to a new API, endpoint, SDK or authentication method; recreate keys on the new API | 04 |
| Reissue or revoke certificates (CA incident, mis-issuance, algorithm change, distrust) | 05 |
| "Here is your replacement certificate": vendor or CA issues it | 06 |
| Rotate keys, secrets, tokens, signing keys | 07 |
| Reset passwords, re-enrol MFA or passkeys | 08 |
| Delete and re-create accounts, tenants, API clients | 09 |
| Re-encrypt stored data or archives | 10 |
| Update firmware, replace devices, re-sign software | 11 |

Note its date, deadline, severity, what it says is affected (algorithms, key sizes, products, versions), and what it
does not say.

## 3. What does it touch?

Search the user's `inventory.md` for every affected item: algorithm, product, version, provider. List them with their
owners. Say what the inventory can't answer (unknown versions, systems not yet inventoried) and how to find out.

## 4. Adapt the playbook

Open the playbook(s) and write the concrete steps for these items: order, owners, the maintenance window, what users
or customers must be told, verification and rollback. Keep the playbook's conditions. For example, a password reset
applies only where its triggers hold. If the verified advisory contradicts a playbook, follow the advisory: the
deviation goes through their change process like any change. Log why, and update the playbook. Production changes go through their change process
(`playbooks/README.md`).

## 5. Log it

Add an entry to `advisory-log.md` (template in `templates/`): the advisory, link, date received, verified how,
affected items, decision, steps taken with times, verification, open items. If facts in
`reference/current-facts.md` changed, propose the update with source and date.
