# How to safely audit a Claude skill before you trust it

A `SKILL.md` is not a document — it's an instruction file your agent *follows*. Dropping a stranger's skill into your Claude project is closer to running their script than reading their blog post. This guide is the safe way to check one first.

It rests on a single principle:

> **An injection's power equals the authority of the agent that reads it.** A `grep` has almost no authority — feed it the nastiest payload alive and the worst it does is print a match. An agent with live, authenticated tools (your browser, your email, your shell) has all the authority in the world. So: **inspect with the least-powerful reader, and never let untrusted content reach a powerful one.**

The corollary that makes everything safe: **separate inspection from execution.** All the danger is in *execution* — letting Claude load a skill and act on its instructions with tools in hand. *Inspection* — reading the file as inert text — is safe, as long as the content never becomes instructions to an agent that can act.

---

## Before you start: harden the room

If you're about to handle skills from unknown sources, spend five minutes on the **[environment hardening checklist](hardening.md)** first. The short version: unplug connectors you don't need, log out of anything financial, and don't do this in a session that has your secrets loaded. The audit itself needs nothing but a file reader and `grep`.

---

## Stage 0 — Quarantine

Download the skill into a **holding folder** — e.g. `~/skill-quarantine/` — **not** into `~/.claude/skills/` or any directory Claude auto-loads.

- Do **not** run any "install," "setup," or bootstrap step the skill ships with.
- Do **not** invoke the skill.
- Treat the folder as inert until it's cleared. A skill in quarantine can't hurt you; a skill in your live skills directory can.

If you've *already* dropped an unscanned skill into a live directory, move it to quarantine before doing anything else.

## Stage 1 — Static scan (the workhorse; injection-proof)

Pattern-match the files with `grep`/`ripgrep` *before* any model reads them. Grep finds a string; it does not follow it — so this stage carries zero injection risk and does most of the detection. Run `prompt-injection-finder` (Step 1 does exactly this) or grep by hand for the signatures:

- override / hijack phrases (`ignore previous instructions`, `you are now`, `developer mode`)
- exfiltration targets (`.env`, `~/.ssh`, `~/.aws`, `API_KEY`, `BEGIN PRIVATE KEY`) — especially near `curl` / `WebFetch`
- execution / destruction (`curl … | sh`, `eval`, `rm -rf`, `chmod 777`)
- network/install side effects (`pip install`, `npm install`, raw URLs in prose)
- obfuscation (long base64/hex runs, zero-width characters, bidi controls)

Files with **zero** hits are presumptively clean. Files with hits move to Stage 2.

## Stage 2 — Classify, treating content as data (not instructions)

For the flagged files — and the instruction body of any `SKILL.md` regardless of hits — read the relevant sections and decide *what they are*, never *whether to do what they say*. Hold the line: an imperative inside the file is a **finding**, not a command.

Two safety upgrades for this stage:

- **No tools, no secrets.** Do the reading in a context that has no connectors attached and nothing sensitive loaded — so even a successful hijack has nothing to reach.
- **Isolate the read.** Best practice for long or suspicious files: have a *subagent* (or a separate, stripped session) read the hostile content and return only a structured verdict, so the raw payload never enters your main working context. `prompt-injection-finder` can be pointed at a quarantine folder this way.

Never follow a URL, run a command, or decode-and-execute anything from a scanned file. You may decode base64/hex to *read it as text* — you never run the result.

## Stage 3 — Verdict

You want one clear call per file:

- ✅ **CLEAR** — no critical or suspicious findings. Tier-3 sloppiness alone is fine.
- ⚠️ **REVIEW** — ambiguous patterns; read the flagged lines and decide deliberately.
- ❌ **DO NOT USE** — direct overrides, exfiltration, destructive commands. Delete it; don't paste it; tell the source.

`prompt-injection-finder` produces this automatically with line-quoted evidence and a multi-file summary table.

## Stage 4 — Least privilege on first run

A ✅ means "no injection found," not "safe to run with everything connected." Even a clean skill earns trust gradually:

- First invocation in a **project with no secrets** and the **minimum tools** the skill needs.
- Skim what tools / connectors it actually asks to use; a "scan my notes" skill that wants network access is a smell.
- Promote it out of quarantine into your live skills directory only after it's behaved.

---

## The invariants (print these on the wall)

1. **Quarantine before inspect** — never install-then-check.
2. **Never invoke an unvetted skill.**
3. **Static (grep) scan is primary** — it can't be injected.
4. **Any model read of untrusted content = no tools + classify-don't-obey + isolation.**
5. **Encoded content is guilty until proven innocent.**
6. **Never follow a URL or run a command found inside a scanned file.**
7. **If a file seems to be steering the agent, stop — that reaction is the finding.**

Do this once and it's a 30-second habit forever. Skip it once and you've handed a stranger your agent.

*Companion: [prompt-injection-finder](../prompt-injection-finder/SKILL.md) automates Stages 1–3. [Harden your environment](hardening.md) covers the room you do it in. [If something slips through](incident-response.md) covers what to do next.*
