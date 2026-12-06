# 11 Firmware and code signing

Signed software, updates and firmware are how you and your vendors prove "this came from us". NSA (2 Dec 2026)
singles out firmware signatures and hardware roots of trust: they may be "difficult or impossible to update after
acquisition".

## Triggers

- An advisory affects the signature algorithm, keys or tooling you use to sign releases, packages, containers,
  firmware or licences.
- A vendor ships firmware with new (post-quantum or hybrid) signature verification, or announces end of updates for a
  device.
- Your signing key may be exposed.

## Before you start

- Inventory: what you sign (releases, packages, container images, firmware, licences), with which keys and
  algorithms, where the keys live (HSM, CI secret, a laptop), and what verifies the signatures (update clients,
  package managers, secure boot, devices in the field).
- Devices and products whose verification keys are burnt in or can't be updated: these decide your timeline. Some may
  need replacing.
- For purchased devices: each vendor's plan for post-quantum firmware signing (provider register).

## Steps

1. Move signing keys into an HSM or a signing service if they aren't already.
2. Where verifiers support it, add a post-quantum or hybrid signature (ML-DSA, SLH-DSA, or LMS/XMSS for firmware where
   your platform uses stateful hash-based signatures) alongside the classical one: dual-sign during the transition.
3. Ship verifier updates (update clients, secure boot databases, device firmware) **before** you rely on the new keys.
4. Rotate exposed or weak signing keys (playbook 07); re-sign the artefacts users still download; publish the new
   key fingerprints through a channel users already trust.
5. For devices that can't be updated: isolate, monitor, and schedule replacement; add post-quantum signing to purchase
   requirements. When buying devices meant to last 10-15 years, choose ones that can change their algorithm later
   through a firmware update (crypto-agility), not ones that lock a single algorithm into the hardware: the algorithm
   you choose today may need replacing within the device's life.

## Verification

- Verifiers accept new signatures and, after the cut-over date, reject artefacts signed only with retired keys.
- A test device updates successfully through the normal channel with the new signatures.

## Rollback

- During dual-signing, the classical signature keeps old verifiers working; if the new signature breaks a verifier,
  publish the artefact with the classical signature only and fix the verifier.
- A verifier update that bricks devices: stop the rollout ring, and use the vendor's recovery image.
