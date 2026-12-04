# 09 Re-create accounts

For "create a new account, tenant, subscription or API client and migrate to it", when a provider can't fix
credentials in place (for example root keys that can't be rotated, a tenant created with old cryptography, or an
incident on the provider side).

## Triggers

- A provider tells you to re-create an account, tenant, OAuth client, service principal, or device registration.
- Account-level secrets that can't be rotated were exposed.

## Before you start

- Everything tied to the old account: resources, DNS records, integrations, billing, users and roles, audit logs you
  must keep, API clients, webhooks and their signing secrets.
- What the provider can migrate for you, and what you must rebuild.
- Data export and retention: export what you must keep before the old account is closed.
- Notification address and MFA set on the new account from the start (provider-contacts).

## Steps

1. Create the new account with an owner from the agreed group, MFA and the agreed notification address.
2. Rebuild configuration from code where you can (infrastructure as code), otherwise from a checklist of the old
   settings.
3. Migrate data and resources; issue new credentials for every integration (playbook 04, 07).
4. Switch traffic and integrations over; keep the old account read-only.
5. Close or lock the old account after the agreed period; revoke its credentials; keep exported logs.
6. Update the provider register and inventory.

## Verification

- All integrations work against the new account; the old account shows no activity.
- Users and roles in the new account match the agreed list (no stale admins carried over).

## Rollback

- Until the old account is closed: switch integrations back to it.
- After closure, roll forward only.
