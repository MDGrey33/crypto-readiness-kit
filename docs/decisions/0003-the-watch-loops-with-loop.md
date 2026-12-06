# 0003: The news watch is set up with the user and looped with /loop

Date: 4 December 2026.

**Superseded in part by 0004 (6 December 2026):** the kit is Codex-first, and the watch is now a scheduled task in the
ChatGPT desktop app rather than a Claude Code loop. Setting up the watch with the user is unchanged.

**Context.** Under 0002 the news check ran only when someone asked, so a user could miss news by forgetting. The
kit's author: "It can launch /loop it proposes it to the user and helps them define the topics and channels to listen
to and builds it for them then loops it".

**Decision.** The `news-watch` skill proposes a watch and helps the user choose:
- topics, from their inventory;
- channels, from `reference/news-sources.md` and their own.

It writes the watch to `my-readiness/news-watch.md` and starts Claude Code's `/loop` with an interval (daily by
default) and a prompt that runs the skill against that file. The kit stays instructions only: the loop is Claude
Code's own feature.

**Consequences.**
- The watch runs while the user's Claude Code session is open. Missed runs aren't caught up.
- A recurring loop expires after 30 days (7 days on versions before 2.1.330). The skill records the expiry and
  reminds the user.
- For a watch that runs without an open session, Claude Code's Desktop or cloud scheduled tasks are offered, and set
  up only when asked.
