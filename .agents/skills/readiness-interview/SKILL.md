---
name: readiness-interview
description: Start here. Interview a system administrator about what they want to safeguard against cryptography advisories (post-quantum, RSA/elliptic-curve, AI-found weaknesses), agree what may be read, and set up their private readiness folder. Use for "help me get ready", "where do I start", or a first conversation in this kit.
---

# Readiness interview

Goal: by the end, you and the user agree on **what to safeguard**, **what you may look at**, **who decides what**, and
where their notes live. Then you move on to the inventory.

## 0. Orient first, then ask

Open with three or four dated lines from `reference/current-facts.md`: what happened, that nothing is known to be
broken in practice yet, and that the priority is moving RSA and elliptic-curve uses to post-quantum (key exchange
first). Then name what they told you that you'll look at, and promise the ground rules (read only what they allow,
change nothing, never copy secret values).

Then ask the two questions that matter most, unless they've answered them already:

1. Which of their systems matters most if its encryption failed (and what does each do)?
2. What data must stay secret for years (records, archives, backups)?

The rest of this skill is a checklist to work through over the conversation, one or two questions at a time, in
their words. Skip what they've already told you. Offer examples when a question is abstract ("for instance: the
customer web shop, the office VPN, the backup server").

## 1. What to safeguard

- Which products, services or systems do you want to protect? (Customer-facing apps, internal tools, infrastructure,
  devices, data stores.)
- Who uses them: customers, staff, partners, other services? Roughly how many?
- What would hurt most if its encryption failed: data leaking, someone impersonating you or your service, being
  unable to log in, signed software or firmware being forged?
- How long must the data stay secret? (Medical, legal, financial or personal records, trade secrets, anything kept for
  years: these are the "harvest now, decrypt later" targets.)
- What is regulated or contractual (PCI DSS, HIPAA, NIS2, government contracts, CNSA 2.0)? That may set deadlines.

## 2. What exists

- Where does it run: which clouds, data centres, offices, devices, SaaS?
- What do you build yourselves, and in which languages and frameworks? What do you buy?
- Who provides certificates, DNS, identity/login, email, payments, VPN, hardware (HSMs, firewalls, IoT)?
- Is there an asset list, CMDB, SBOM or CBOM already? (Use it; don't redo it.)

## 3. What you may look at

Agree explicitly, and note it at the top of their inventory:

- First, say plainly: everything you read and write here goes to the AI model provider under their organisation's
  terms for this tool. Ask them to check their organisation allows that for confidential security data.
- Which repositories, folders, servers or accounts you may read, and with which commands or CLIs.
- Anything that is off-limits.
- Confirm the rule: **discovery is read-only**, and **secret values are never copied**, only where they are and what
  kind.

## 4. Who decides and who acts

- Who owns each system; who can approve a change, a certificate reissue, a password reset; who talks to customers.
- Which mailbox should receive providers' security and action-needed notices (a monitored shared address is better
  than one person's inbox). This feeds the `provider-contacts` skill.

## 5. Set up their folder

Create the folder (default `my-readiness/`) where their organisation keeps restricted security documents (encrypted,
access-controlled, backed up), not in personal cloud storage, and copy the templates: `inventory.md`, `plan.md`,
`providers.md`, `advisory-log.md`. If it sits inside any git repository, add it to that repository's `.gitignore`. On a
shared machine, make it readable only by them (`chmod 700`). Record the date, the scope from step 1, the permissions
from step 3 and the approvers from step 4.

## Then

Say in a few lines what you understood (scope, priorities, permissions) and ask them to correct it. Then start
`crypto-inventory` with the system they care most about.
