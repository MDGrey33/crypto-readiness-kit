# Readiness plan: <organisation>

Save as `my-readiness/plan.md`. Each line points at inventory rows (#) and has an owner and a date.
Facts used as of <date> (see the kit's `reference/current-facts.md`).

## Now (this month)

| What | Inventory rows | Owner | By | Status |
|---|---|---|---|---|
| Set the security notification address at every provider (provider-contacts) | providers | | | |
| Set up the news watch (topics, channels, interval; looped with `/loop`) | | | | |
| Enable hybrid post-quantum key exchange where it is a configuration change | | | | |
| Automate certificate renewal (ACME) everywhere it isn't | | | | |

## Next (this quarter): priority migrations

| What | Why first | Playbook | Inventory rows | Owner | By | Status |
|---|---|---|---|---|---|---|
| | | | | | | |

## Later (by 2030)

| What | Playbook | Inventory rows | Owner | Target |
|---|---|---|---|---|
| | | | | |

## Can't fix yet: isolate, monitor, replace

| System | Why it can't change | Isolation / monitoring | Replacement date | Owner |
|---|---|---|---|---|
| | | | | |

## Questions for vendors

| Provider | Question (post-quantum plan and date, notification address, key ownership) | Asked | Answer |
|---|---|---|---|
| | | | |

## Ready for a sudden advisory

| Playbook | Who runs it | Rehearsed (date, where) | Gaps |
|---|---|---|---|
| 01 Move RSA/ECC to post-quantum | | | |
| 02 Classical crypto assumed broken (emergency) | | | |
| 05 Certificate reissue | | | |
| 07 Key rotation | | | |
| 08 Password reset and re-enrolment | | | |
