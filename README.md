# McCall Quality Model — Agent Skill

A portable **agent skill** for evaluating software quality with the McCall model (1977). Written as a `SKILL.md` bundle: the model reads the `description` in the frontmatter and loads the detailed procedure when a task involves software quality evaluation.

## What it does

The skill teaches an AI agent to assess software using McCall's hierarchy: 3 pillars (Product Operation, Product Revision, Product Transition), 11 quality factors (Correctness, Reliability, Efficiency, Integrity, Usability, Maintainability, Flexibility, Testability, Portability, Reusability, Interoperability), 23 technical criteria, trade-offs between factors, and guidance on when to use each factor. It includes a full reference guide in `references/mccall-detailed-guide.md`.

## Files

- `SKILL.md` — the skill itself (metadata plus instructions for the agent)
- `references/mccall-detailed-guide.md` — theory, metrics, and the mapping to the 23 criteria
- `LICENSE` — MIT

## Install

**Hermes Agent:** clone this repo into your skills directory.

```bash
git clone https://github.com/EunoiaAmerta/mccall-quality-model.git \
  ~/.hermes/skills/software-development/mccall-quality-model
```

**Other skill-compatible agents (Claude Code, Codex, OpenCode, etc.):** copy `SKILL.md` and `references/` into your agent's skills folder following its skill format. The frontmatter `name` and `description` are the trigger metadata.

## Usage

Ask the agent to evaluate a system with the McCall model, or simply describe a software quality assessment task. The agent loads the skill from its description:

> Evaluate this service using the McCall quality model.

## Example output shape

The skill instructs the agent to produce a per-factor assessment (criteria, evidence, gaps) rather than numeric scores without evidence. For a worked example of the same model applied to a real product, see [rinci-showcase/docs/mccall-nfr.md](https://github.com/EunoiaAmerta/rinci-showcase/blob/main/docs/mccall-nfr.md).

## License

MIT. Created by Eunoia Amerta with Hermes Agent, 2026.
