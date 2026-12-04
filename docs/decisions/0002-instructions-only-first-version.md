# 0002: The first version is instructions only

**Its news-watch part is superseded by 0003 (4 December 2026):** the watch now loops with `/loop`; the kit stays
instructions only.

Date: 4 December 2026.

**Context.** The kit first shipped a news-watch script, scheduled with cron or launchd. It kept state and handed a
digest to an agent to judge. The kit's author asked: "It should be instruction only nothing deterministic at least the
first version".

**Decision.** The kit is written instructions only: CLAUDE.md, skills, playbooks, templates and reference pages. It
has no code, no scheduled job and no state of its own.
- The news watch is the `news-watch` skill. When asked, the agent reads the sources in `reference/news-sources.md`,
  searches for what has no feed, compares with the news log it keeps in the user's workspace (new, changed,
  withdrawn), and decides what is actionable for the inventory.
- Checks that keep the kit's shape true live with whoever maintains it, outside the published folder.

**Consequences.**
- Nothing watches by itself: news reaches the user when someone asks for a check, so the plan records a rhythm.
- Continuity between checks is the news log, written by the agent.
- Each check uses the user's Claude usage and their web search.
- A scheduled version may come later. It would be a separate decision.
