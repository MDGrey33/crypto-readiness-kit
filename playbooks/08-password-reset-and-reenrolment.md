# 08 Password reset and re-enrolment

Resetting passwords and re-registering MFA or passkeys disrupts users and can itself be abused by phishers. Do it when
the situation calls for it, not as a reflex.

## Triggers

Reset or re-enrol **when one of these holds**:

- Password hashes or the credential store were exposed, or stored with a weak scheme (plain, unsalted, MD5/SHA-1
  without a slow KDF).
- Passwords or session secrets crossed a channel whose encryption is now broken or must be assumed broken (playbook
  02), within the window the advisory names.
- Your identity provider or a provider holding the credentials tells you to, for its own incident.
- MFA secrets (TOTP seeds) or authenticator registrations were exposed, or the authenticator type is withdrawn.

Not a trigger on its own: a general "move to post-quantum" advisory. Post-quantum changes the encryption around a
password, not good password hashing (Argon2id, scrypt, bcrypt).

## Before you start

- Scope: which users (all, admins, a tenant, those active in the window), and which credentials (passwords, MFA, API
  tokens, sessions).
- Support capacity, and a verified recovery path for users who lose access (identity checks that a phisher can't pass).
- The message to users, sent from a channel they know, telling them **never to follow a reset link that asks for their
  current password**, and how to verify the request is real.

## Steps

1. Fix the cause first (rotate the exposed store's keys, upgrade the hashing, close the broken channel), or the new
   passwords will be exposed the same way.
2. Revoke active sessions and refresh tokens for users in scope.
3. Force a password change at next login, or send reset invitations, for users in scope; admins first.
4. Re-enrol MFA where its secrets were exposed; prefer phishing-resistant methods (security keys, passkeys).
5. Rotate service and shared passwords in the secrets store (playbook 07).
6. If hashes were weak, rehash on next login with Argon2id or scrypt.

## Verification

- Directory or identity-provider reports show every in-scope account changed password or re-enrolled, and no session
  older than the reset remains.
- Login failure and support ticket rates are watched for a week; accounts not yet reset are followed up or disabled.

## Rollback

There is no rollback of a reset; recover individual users through the verified recovery path. If the reset was sent
to the wrong scope, stop further invitations, tell the affected users, and keep the changed passwords: they are not
weaker than the old ones.
