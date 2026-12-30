# Subagent Verification Gate Spec Skill for ChatGPT/Codex

![Animated demo](demo.gif)

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

A subagent verification gate spec skill for ChatGPT/Codex that specifies verification gates where subagent work is checked before it counts as done.

This subagent verification gate spec is for creators and builders who use ChatGPT/Codex and need a repeatable workflow instead of a one-off prompt. It solves this problem: You need a repeatable subagent verification gate spec workflow instead of improvising each time.

**Platform:** for ChatGPT/Codex  
**Tier:** Overpower (Overpower)

> Independent project for ChatGPT/Codex. Not official and not endorsed by ChatGPT/Codex.

## What it produces

A complete subagent verification gate spec deliverable: define done criteria per deliverable; independent verifier role and inputs; evidence required: tests, links, screenshots; reject/repair loop with limits; audit log of verdicts and waivers.

## Install

To install this subagent verification gate spec: place `AGENTS.md` in your project root for Codex-style agents, or paste it as custom instructions for ChatGPT, then give your request. No code, API keys, or extra tools are required.

## Usage

Give the agent your inputs (multi-agent workflow; deliverable types; risk per deliverable; verifier capacity), then ask it to run the subagent verification gate spec workflow. Review the output before publishing or acting on it.

## Examples

Prompt:

> Coding subagent gates.

Output (shortened):

> Evidence and verdict spec.

See `examples.md` for three worked examples.

## Guardrails

- Verifier never grades its own work.
- Waivers recorded with reason and owner.

## FAQ

**Is this subagent verification gate spec official?** No. It is an independent, MIT-licensed skill for ChatGPT/Codex, not endorsed by the platform.

**Does it guarantee results?** No. It gives a structured workflow; outcomes depend on your inputs and testing.

**Can I adapt it?** Yes, under the MIT license. Keep the guardrails and credit the original.

## Related skills

- [Game Sprite Visual Qa Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-game-sprite-visual-qa)
- [3D Game Scene Direction Brief Skill for Gemini](https://github.com/Alkhasyyatulloh/gemini-skill-3d-game-scene-direction-brief)

## License

MIT — see `LICENSE`.

## Donate

If this skill helps you, you can support the work with a donation via PayPal: **alkhasyatulloh14@gmail.com**

Thank you!

When this skill is installed or first used, a short thank-you note appears: "Thank you to alkhasyatulloh14@gmail.com for this skill."
