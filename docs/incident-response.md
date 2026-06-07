# If you think a skill compromised you — incident response & recovery

Prevention and detection aren't perfect. Sooner or later something slips through, or you realize too late that you invoked a skill you never audited. This is the plan for that moment.

The instinct most people have is "wipe the machine and start over." **That's the last resort, not the first move** — and on its own, it doesn't fix the thing that actually hurt you. Here's the principle:

> **A prompt injection doesn't usually "own your computer." It hijacks your *agent* to use your agent's authority** — to read a secret and send it out, to drive a logged-in browser tab, to fire off an email, maybe to leave behind a scheduled task so it can do it again. The damage that matters — leaked credentials, an abused live session — **already happened before you'd ever reimage.** A factory reset cleans the disk; it can't un-leak an API key or un-send an email.

So the goal isn't a clean disk. It's: **stop the bleeding, then revoke what was exposed.** Speed on those two beats thoroughness on the wipe.

---

## Signs something's wrong (detect)

- Network connections, emails, messages, or commits you didn't initiate
- Files, skills, `CLAUDE.md` changes, or scheduled/recurring tasks you didn't create
- New login items, launch agents, or browser extensions
- Account activity you don't recognize — especially financial or email
- The agent doing something a scanned file *told* it to do, instead of flagging it

If you're unsure, treat it as real. The cost of over-reacting is a few minutes; the cost of under-reacting is everything the agent could reach.

## The response sequence

**1. Contain (seconds).** End the agent session. Disconnect from the network. Unplug every connector — browser, email, calendar, shell, task scheduler, anything authenticated. The point is to cut the agent's authority immediately, before deciding anything else.

**2. Rotate — this is the step that actually recovers you.** Whatever the agent could reach, assume it was taken:
- Rotate/revoke API keys and access tokens
- Revoke OAuth grants and connector authorizations (so old tokens stop working)
- Change passwords for anything reachable — start with email (it's the reset-everything pivot) and anything financial
- Check bank/brokerage/payment accounts for unauthorized activity; call the institution if anything's off
This is the only step that undoes a real compromise. Do it before you think about the disk.

**3. Sweep the persistence spots.** Injection hides in a small, known set of places. Check each against what you remember putting there, and remove anything foreign:
- Scheduled / recurring tasks
- `~/.claude/` skills and `CLAUDE.md` files (and any project's `.claude/`)
- Login items and launch agents (`~/Library/LaunchAgents` on macOS)
- Shell startup files (`.zshrc`, `.bashrc`, `.profile`)
- MCP / connector configuration

**4. Restore from a clean, versioned backup — then re-audit it.** Roll your working files back to a known-good point from **before** the incident. Two cautions: a backup can carry the taint (if the bad file was already committed/synced, your "recent" backup isn't clean — pick a point you're confident predates the incident), and **re-run the audit on whatever you restore** before trusting it again.

**5. Reimage only as a last resort.** If the sweep is inconclusive, or you have reason to think something deeper landed, *then* do the factory reset — and restore files (not applications or settings) from the clean backup, re-auditing as you go. This is the nuclear option. It's rarely the right first one.

## Prepare now, so recovery is possible later

Recovery only works if you set it up before you need it:

- **Keep your work in a versioned, off-machine backup.** Version history is what lets you roll back to a *pre-incident* point and diff for unauthorized changes. A backup with no history just preserves the taint.
- **Encrypt sensitive data at rest** wherever the backup lives — the backup shouldn't become its own leak.
- **Know your persistence locations** (the list in step 3) so the sweep is fast.
- **Keep secrets rotatable** — use a password manager and scoped, revocable API keys, so step 2 is minutes, not days.
- **Harden the environment** ([hardening.md](hardening.md)) so a miss is survivable: the fewer live connectors and logged-in sessions in play, the less an injection can reach in the first place.

## What not to do

- **Don't "reconnect everything and see if it's fine."** Rotate first; reconnect last, one connector at a time.
- **Don't restore a backup without re-auditing it.** You may be restoring the thing that compromised you.
- **Don't assume a wipe fixed it.** A wipe addresses the disk, not the leaked credential or the abused session. Rotation does that.
- **Don't automate the destructive parts.** A tool that auto-wipes or auto-rotates on a false alarm is its own disaster. Detection can be automated; pulling an irreversible trigger stays with you.

---

*This is the third leg of a complete posture: **prevent** ([hardening.md](hardening.md)) → **detect** ([prompt-injection-finder](../prompt-injection-finder/SKILL.md) + [safe-audit.md](safe-audit.md)) → **respond** (this). No single layer is enough; together they make a compromise unlikely, survivable, and recoverable.*
