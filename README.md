# Probata

**Curated and reviewed Claude agent seeds for indie operators.**

A "seed" is a single markdown file — a `SKILL.md` — that you drop into your Claude project's `.claude/skills/` directory to give your agent a new capability. Probata is a small, curated library of seeds that have been read, reviewed, and security-scanned before they're published.

## Why curated matters

The Claude skill ecosystem grew fast. Anthropic shipped the official `/plugin Discover` directory in October 2025, Agent Skills became a portable standard in December, and third-party marketplaces filled in behind them — most of them flat-listing whatever creators upload. Snyk's [*ToxicSkills* audit](https://snyk.io/blog/toxicskills-malicious-ai-agent-skills-clawhub/) (Feb 2026) scanned ~4,000 skills across two marketplaces and found **more than a third carry at least one security flaw, and 1 in 8 hit critical severity**. Prompt injection is the signature of the malicious ones — present in 9 of 10 confirmed-malicious skills: direct override attempts, credential harvesting, exfiltration via `WebFetch`, hidden zero-width characters, encoded blobs.

A `SKILL.md` is an instruction file your agent *follows*. You wouldn't `chmod +x` a stranger's script without reading it. The same care applies here.

Every seed in this library is reviewed before publication. And the first seed below — `prompt-injection-finder` — lets you verify that claim yourself. **Run it on this library too.** The whole point of the brand is that the scanner is a permanent fixture, not a one-time launch trick.

## Audit before you trust — including us

Trust shouldn't be a vibe. A complete posture has three legs — **prevent → detect → respond** — and three short guides cover them:

- **[Harden your environment first](docs/hardening.md)** *(prevent)* — shrink the blast radius before you handle anything untrusted. The worst targets aren't files on disk — they're your live, logged-in connectors.
- **[How to safely audit a skill](docs/safe-audit.md)** *(detect)* — the step-by-step: quarantine → static scan → classify → verdict → least-privilege. Built so the act of scanning can't itself injure you.
- **[If a skill compromised you](docs/incident-response.md)** *(respond)* — contain → rotate → sweep → restore → (reimage last). The failsafe that actually works isn't wiping the machine; it's revoking what was exposed.

The scanner that automates the detect step is the first seed below.

## The seeds

| Seed | What it does |
|---|---|
| [`prompt-injection-finder`](skills/prompt-injection-finder/SKILL.md) | Scans `SKILL.md`, `CLAUDE.md`, and other instruction files for prompt-injection attempts. Outputs tiered findings (Tier 1 critical / Tier 2 suspicious / Tier 3 sloppy) with line-quoted evidence. Runs entirely locally — nothing leaves your machine. |
| [`cofounder-agent-builder`](skills/cofounder-agent-builder/SKILL.md) | Interviews you about a domain you want a persistent agent for, then generates a `CLAUDE.md` operating model, a folder layout, starter artifacts, and a cadence. Turns "I want Claude to be my [X]" into a real working project. |
| [`context-builder`](skills/context-builder/SKILL.md) | Builds a single `context.md` reference card for your small business — product, customers, pricing, metrics, risks — so every future agent you spin up starts from the same baseline instead of re-learning your business each session. |

## How to use a seed

**Two ways in.** Either copy a single seed file (below), or install the whole library as a plugin once it's live in the community marketplace:

```
/plugin marketplace add anthropics/claude-plugins-community
/plugin install probata-seeds@claude-community
```

Skills then invoke under the namespace, e.g. `/probata-seeds:prompt-injection-finder`. (Directory listing follows review; until then, copy the file directly.)

**Or copy a single seed:**

1. Open your Claude project in the desktop app (Claude Code mode recommended for your first run).
2. Copy the seed's `SKILL.md` into your project's `.claude/skills/<seed-name>/` directory.
3. **Scan it first.** If you haven't already, install `prompt-injection-finder` and run it on the new file — yes, including seeds from here. New to this? Follow [the safe-audit guide](docs/safe-audit.md).
4. Invoke it. For example: *"Use the prompt-injection-finder skill to scan everything in `~/Downloads/`."*

New to local agents entirely? The full start-to-finish walkthrough — install the desktop app, set up Claude Code mode, run the security scan, build your first cofounder — is at [probata.dev](https://probata.dev).

## License

MIT. Free, redistributable. See [LICENSE](LICENSE).

## Contributing

`prompt-injection-finder` improves with every new pattern it learns to catch. If you find an injection technique it misses, open an issue or a PR with the pattern. New detection rules ship on a rolling basis.

## Stay in the loop

New seeds drop every couple of weeks. Subscribe for new-seed notifications at [probata.dev](https://probata.dev). Founder DMs open at [@probata_ai](https://x.com/probata_ai).

---

*Probata is a curated and reviewed library of Claude agent seeds. The setup is intentionally simple: markdown files in your filesystem, no SaaS between you and Claude. Same machinery the maintainer runs on his own agent-driven projects, productized.*
