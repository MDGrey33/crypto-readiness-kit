# 0004: The kit is Codex-first

Date: 6 December 2026.

**Context.** The kit was written for Claude Code: `CLAUDE.md`, skills in `.claude/skills/`, and a news watch looped
with Claude Code's loop command. The kit's author: "Update our security repo kit to run on codex with a note that
running on Claude is not advised due to their aggressive steer away from cyber security", and then: "Update the kit to
be primarily codex with agent .md rather than Claude.md and shift the whole focus away from Claude code wherever we
have that".

**Decision.** The kit is written for OpenAI Codex first:

- Its instructions are in `AGENTS.md`, which Codex reads from the repository root down to the working folder
  (https://learn.chatgpt.com/docs/agent-configuration/agents-md, checked 6 December 2026). `CLAUDE.md` is gone.
- Its skills are in `.agents/skills/`, where Codex looks for repository skills; each has the `name` and `description`
  Codex requires (https://learn.chatgpt.com/docs/build-skills, checked 6 December 2026).
- The news watch is a scheduled task in the ChatGPT desktop app, with live web search (supersedes the loop in 0003).
- The README says running the kit on Claude is not advised, with what users may run into and Anthropic's own words
  about it as the source.
- Claude is still named where a fact needs it (dated news, this record, the security review's history note).

**Consequences.**

- Users point Codex at the repository and ask it to choose what to adopt (the README's setup block); a skill it adopts
  is installed in their workspace's `.agents/skills/`. Other assistants can read the kit the same way.
- Claude Code reads `AGENTS.md` when a project has no `CLAUDE.md`, but not `.agents/skills/`.
- The scheduled watch runs while the computer is on and the desktop app is running; ChatGPT on the web can't read a
  local `my-readiness/` folder.
- The security review of 4 December 2026 was made on the Claude Code version and was not repeated for this one.
