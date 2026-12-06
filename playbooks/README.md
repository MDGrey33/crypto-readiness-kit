# Playbooks

One file per kind of advisory. Each has **Triggers** (when it applies), **Before you start**, **Steps** (in order),
**Verification** and **Rollback**. They are generic: the `advisory-response` skill adapts one to the user's inventory
and the advisory's own instructions. Where a verified advisory and a playbook disagree, follow the advisory: the
deviation goes through your change process like any change. Log why and update the playbook.

| Playbook | Typical advisory |
|---|---|
| [01 Move RSA/ECC to post-quantum](01-move-rsa-ecc-to-post-quantum.md) | "Transition to post-quantum cryptography now" (NSA, 2 Dec 2026) |
| [02 Classical crypto assumed broken](02-classical-crypto-assumed-broken.md) | "RSA / elliptic-curve keys must be considered compromised" |
| [03 Algorithm or library upgrade](03-algorithm-or-library-upgrade.md) | "Upgrade to OpenSSL x.y", "disable algorithm Z" |
| [04 API migration](04-api-migration.md) | "Move to API v2 / new auth method; recreate your keys on it" |
| [05 Certificate reissue](05-certificate-reissue.md) | "Your certificates will be revoked; reissue within N days" |
| [06 Vendor-issued replacement certificate](06-vendor-issued-replacement-certificate.md) | "Here is your new certificate, install it now" |
| [07 Key rotation](07-key-rotation.md) | "Rotate signing keys / API keys / tokens" |
| [08 Password reset and re-enrolment](08-password-reset-and-reenrolment.md) | "Reset passwords", "re-register MFA / passkeys" |
| [09 Re-create accounts](09-recreate-accounts.md) | "Create a new account / tenant / client and migrate" |
| [10 Data at rest and archives](10-data-at-rest-and-archives.md) | "Re-encrypt", "re-wrap keys", harvest-now-decrypt-later exposure |
| [11 Firmware and code signing](11-firmware-and-code-signing.md) | "Update firmware", "re-sign releases", "replace devices" |

## Rules for every playbook

- **Verify the advisory first** (`advisory-response` step 1). Attackers imitate exactly these messages.
- **Changes go through your change process**: a change record, the approver named in your plan, a window and a tested
  rollback; in an emergency, your emergency change procedure. With the assistant, your request to make the change, within what
  that process approved, is the go-ahead; on production it says what each command does as it runs it, and stops if
  the system doesn't respond as the plan expects.
- **Change one thing at a time where you can, and keep the old path until the new one is verified.** Most rollbacks
  depend on that.
- **Tell people before you break their sessions**: users, customers, partner integrations. Keep message drafts in your
  advisory log.
- **Never paste secrets** into tickets, chats or logs while working. Use the secrets store.
- **Log what you did, when, and how you verified it**, in `advisory-log.md`.
