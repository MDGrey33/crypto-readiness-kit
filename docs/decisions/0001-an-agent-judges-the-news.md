# 0001: An agent, not the script, decides what news is actionable

**Superseded by 0002 (4 December 2026):** the first version has no script. Its point stands in 0002: the agent
decides what is actionable.

Date: 4 December 2026.

**Context.** The watch must flag "only actionable items against the user's inventory". Keyword filters, age windows
and "only notify when something is new" are easy to code, but each one decides what an item means. Each will be wrong
in a case we can already name: an advisory revised in place, an old deprecation still in force, a source that moved
and went silent, an advisory published only where there is no feed. An independent review of the first design found
exactly these.

**Decision.** The script only reads and reports: it fetches every source, records each source's status, lists new
items and items whose content changed, and keeps everything (no keyword filter, no first-run window). Every run goes
either to the user (`judge = "none"`: notify with the digest) or to a judge agent with the inventory (`judge` = a
command). The agent's recorded decision (`{"actionable": ...}`) is applied by the script: notify when it says
actionable, or when its answer can't be read.

**Consequences.** One notification or one judge run per scheduled run (daily by default). First runs are long. The
judge costs a model call per run. Nothing is hidden by a rule.
