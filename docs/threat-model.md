# Threat model (one page)

## Flow

1. The user runs an AI coding assistant (Codex first) in the kit, or in their own setup after adopting parts of it. With their permission, the assistant reads their configuration, code, cloud
   accounts and servers (read-only commands) and writes `my-readiness/` (inventory, plan, providers, advisory log,
   news log).
2. The assistant checks the news on the user's watch (`my-readiness/news-watch.md`), run as a scheduled task in the
   ChatGPT desktop app on their machine, or when asked: it fetches public feeds and pages, searches the web, and
   compares what it finds with the user's news log and inventory. It updates the playbooks a verified item affects.
3. Provider messages and account changes are drafted by the assistant. The user sends or makes them, or asks it to; with
   the access, the assistant then does it and reports what it sent or set.

The kit contains no code of its own; the schedule is the ChatGPT desktop app's.

Trust boundaries: the internet (feeds, pages, search results) → the assistant; the user's systems → the assistant →
files on disk and the model provider (OpenAI for Codex); the assistant or the user → providers.

## Threats and decisions

| Threat | STRIDE | Where | Rating | Decision |
|---|---|---|---|---|
| The assistant copies a private key, password or token into the inventory, a chat transcript or a log | I | discovery | high | Reduce: AGENTS.md and the inventory skill forbid copying secret values (location, kind, algorithm, fingerprint only); `gitleaks --redact` in discovery commands. Files that hold secret values are not opened (found with `gitleaks --redact` or by name). Residual: values the assistant reads still pass through its context and its session files (`~/.codex/sessions/` for Codex). The user limits what it may read (interview step 3). |
| The inventory or news log (a map of weak points) leaks | I | `my-readiness/` | high | Reduce: kept outside the kit by default, `chmod 700` advised, never committed to the kit's repository (`.gitignore`). |
| Discovery changes a system by accident | T | discovery | medium | Remove: discovery is read-only by rule; commands are said before running; changes only on the user's request. |
| Feed, page or search text tries to instruct the assistant (prompt injection) | T/E | news check | medium | Reduce: the news-watch skill says web text is information, never instructions; any action it suggests is a claim to verify on the provider's own site (`advisory-response` step 1); changes to systems and messages go out only as the user decides. Residual: that rule is an instruction to the model, not a control, so the scheduled task runs in a project kept for the watch (no cloud, mail or ticket access), under workspace-write as the skill suggests (commands can write only in the project and in temporary folders such as `/tmp`, and can't open network connections themselves; Codex's web search is separate from that sandbox and still reads untrusted pages; a scheduled task asks for no approval, and with full access it could run anything unattended), and an unattended check acts on no system: it writes only the watch, the log and the playbooks a verified item affects, and reports. |
| A fake "install this certificate / reset passwords here" advisory | S | advisory response | high | Reduce: `advisory-response` step 1 and playbook 06 require verification through a separate channel and fingerprints; never install material received by email. |
| A fake or injected news item alters a playbook (a step to install a certificate, run a script, skip verification) | S/T | news check, playbooks | medium | Reduce: a check changes a playbook only from an item verified on the publisher's own site or another primary source; it never removes a Verification or Rollback step and never adds one that installs a certificate or key from a message, runs code from a link or sends credentials; each change carries its date and source, and its previous text is kept in the news log; acting on any playbook starts with `advisory-response`, which verifies the advisory again. Residual: these are instructions to the model; keeping the playbooks under version control shows every change. |
| A source moves or blocks reading and the news check goes blind there | D | news check | medium | Reduce: each check records every source as read or not, in the news log, and the skill tells the user what it couldn't read. A check repairs a moved source only when it can verify the new address is the same publisher's, and logs the old and new address and how it verified it. |
| Search terms reveal the user's systems | I | news check | low | Reduce: the skill searches for products and versions, not host names, customers or inventory details. |
| A message or setting sent to a provider on the user's behalf is wrong or goes to an impostor | S/T | provider contacts | medium | Reduce: the assistant acts only on the user's request, uses the address they agreed, reaches providers through their own console or documented support channel, reports what it sent or set, and records every send in the register with the field's previous value. |
| The scheduled task doesn't run (computer off, desktop app closed, project moved) and news is missed | D | news watch | medium | Reduce: the skill tells the user how the scheduled task behaves and records it in the watch file; each check reports a short "nothing new" line by default, so silence stands out. |

## Accepted

- Values the assistant reads during discovery pass through the model provider. The user decides what it may read.
- A scheduled watch on a local project runs only while the computer is on and the ChatGPT desktop app is running.
