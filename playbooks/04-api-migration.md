# 04 API migration

For "move to API v2", "switch to the new authentication method", "re-create your keys on the new API" from a
provider, or your own move off an API whose cryptography is changing.

## Triggers

- A provider deprecates an API, SDK, endpoint, authentication scheme or token format, often with a date.
- A provider asks you to generate new credentials or keys under a new API (for example new post-quantum-capable keys
  or token signatures).

## Before you start

- Every integration that calls the old API: services, scripts, CI jobs, partners, mobile apps (inventory and code
  search for the endpoint, SDK and key names).
- Which credentials each uses and where they are stored (secrets store references only).
- The provider's migration guide, the cut-over date, and whether old and new can run side by side.

## Steps

1. Create the new credentials or keys under the new API, in the secrets store, with the least privilege needed.
2. Update one integration in test; verify behaviour and error handling with the new API.
3. Roll out integration by integration, keeping the old credentials valid meanwhile.
4. For mobile or desktop apps, ship the update early: old versions in users' hands keep calling the old API.
5. When traffic on the old API is zero (provider metrics or your logs), revoke the old credentials.
6. Update the inventory and the provider register.

## Verification

- Provider dashboards or logs show calls only on the new API; old credentials show no use.
- Each integration has a passing check against the new API.

## Rollback

- Until the old credentials are revoked: point the integration back at the old API and credentials.
- After revocation there is usually no rollback; that is why revocation is the last step.
