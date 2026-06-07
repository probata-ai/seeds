# Harden your environment before you run untrusted skills

Most advice about prompt injection focuses on detecting the bad file. That matters — but it's the second line of defense. The first line is making sure that *if* something slips through, it can't reach anything worth stealing. This is about shrinking the blast radius **before** you ever handle untrusted content.

The mental model: **you're about to open a package that might be a bomb. Don't defuse it in the room with all your valuables.**

## What an injection is actually after

When an agent gets hijacked, the payload doesn't want your markdown files. It wants the agent's *authority*. In a modern Claude setup that usually means one of these — ranked by how much damage they do:

| Target | What the attacker gets | How it gets abused |
|---|---|---|
| **Browser control** (logged-in sessions) | Your bank, brokerage, email — already authenticated | Read balances, change settings, attempt transfers, reset passwords |
| **Desktop / computer-use** | Everything you can do at the keyboard | Total control |
| **Email connector** | The account-takeover pivot | Password resets to *every other service* flow through email |
| **Shell + filesystem** | Secrets on disk | `.env`, `~/.ssh`, `~/.aws`, API keys → cloud compromise, billing fraud |
| **Network egress** (`curl`, `WebFetch`) | The exfiltration channel | Any secret it can read, it can send out |
| **Task scheduler / persistence** | A foothold that outlives the session | Writes a malicious recurring task = a backdoor |
| **The current conversation** | Whatever's already in context | If your session holds sensitive data, a mid-session hijack can exfiltrate *that* |

Notice the pattern: the worst targets aren't files on disk — they're **live, authenticated connectors**. A browser logged into your brokerage is a far bigger prize than a private key sitting unused in a folder.

## The pre-flight checklist

Do this **before** downloading or scanning anything from an unknown source.

### 1. Unplug the connectors you don't need
Auditing a skill needs a file reader and `grep`. It needs **zero** connectors. So disconnect them for the duration:
- [ ] Browser automation — **off**
- [ ] Desktop / computer-use — **off**
- [ ] Email, calendar, CRM, and any other authenticated MCP connector — **off**
- [ ] Task scheduler — **off** (and see step 5)

### 2. Lock down anything financial
- [ ] **Log out** of bank, brokerage, and payment sites in any browser an agent can drive.
- [ ] Better: keep a **separate browser profile** for agent automation, with nothing financial ever logged in.
- [ ] Remember built-in guardrails ("never move money") are requests to a *cooperative* agent. A hijacked agent isn't cooperative — so remove the *access*, don't rely on the rule.

### 3. Don't do it in a room full of valuables
- [ ] Handle untrusted skills in a session that does **not** have sensitive data (finances, client info, secrets) loaded in context.
- [ ] Prefer a dedicated, stripped session — or push the actual file-reading to an isolated subagent that returns only a verdict.

### 4. Keep secrets off disk (and out of reach)
- [ ] No plaintext secrets in dotfiles where a hijacked shell could read them. Use your OS keychain or a secrets manager.
- [ ] Scope any API keys to least privilege; rotate anything you suspect was ever exposed.
- [ ] If you can, run the scan with **no network** — static analysis needs none, and no egress means no exfiltration even if something tries.

### 5. After the audit, check for persistence
- [ ] Confirm no new scheduled/recurring tasks were created.
- [ ] Confirm no new skills, `CLAUDE.md`, or auto-loaded files appeared that you didn't write.
- [ ] An injection's favorite move is to leave behind something that re-fires later. Look for it.

## Why this is worth 5 minutes

Detection isn't perfect — new injection patterns appear constantly, and a determined payload may pass a scan. Hardening is what makes a *miss* survivable instead of catastrophic. Run the scan with the connectors unplugged and the safe logged out, and the worst case for a skill that slips through drops from "drained my brokerage" to "wasted a few tokens."

The skill marketplaces will get safer over time. Until they do, the cheapest, most reliable defense isn't a better scanner — it's a smaller blast radius.

*Companion: [Safe Skill Audit](safe-audit.md) — the step-by-step. [prompt-injection-finder](../prompt-injection-finder/SKILL.md) — the scanner. [Incident response](incident-response.md) — if something slips through anyway.*
