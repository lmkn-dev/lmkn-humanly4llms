# LMKN Humanly for LLMs

A research-informed Agent Skill for natural, voice-aware writing, editing, and editorial review.

## Features

- Four modes: **Preserve**, **Conform**, **Draft**, and **Audit**.
- Register-aware voice calibration and a factual fidelity check.
- A severity-ranked bank of 15 editorial patterns with original examples.
- Research-to-design mapping and a proposed blinded human-evaluation protocol.
- No external dependencies, API keys or fine-tuning required.

## Install

Clone the repository into your agent's skill directory under the skill's discovery name:

```sh
git clone https://github.com/lmkn-dev/lmkn-humanly4llms.git human-writing-research
```

Load [SKILL.md](SKILL.md) and its linked references in any compatible agent.

## Research & documentation

- [Research foundation](references/research.md): empirical findings, how they inform the skill, and limitations.
- [Editorial diagnostics](references/editorial-patterns.md): prioritized editing techniques, exceptions, examples and upstream credits.
- [Calibration and evaluation](references/calibration.md): paired examples, regression cases and a proposed blinded reader-rating protocol.

The skill passed structural validation and small qualitative forward tests. It has not been established through a controlled human-reader benchmark and does not promise authorship or classifier outcomes.

## Credits and license

Adapted from the latest Human Writing — Research Edition in [lmkn-dev/Human-Writing](https://github.com/lmkn-dev/Human-Writing), with credited inspiration from blader/humanizer, ameenmo/humanize-skill and obra/the-elements-of-style. The repository's existing [Apache-2.0 license](LICENSE) is retained; the original copied skill's [MIT notice](LICENSE-MIT) is preserved.
