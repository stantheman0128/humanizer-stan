# Humanizer (Stan's Customized English Edition, v2.12.0)

An English AI-writing humanizer skill (**MIT License**) based on [blader/humanizer](https://github.com/blader/humanizer) and expanded to **38 numbered patterns** with empirical opener tells, academic patterns, AI tool residue cleanup, secondhand-text protection, and strict zero-fabrication guardrails.

---

## What's Added Over Upstream (`blader/humanizer`)

1. **Empirical Opener & Cadence Rules**: Incorporates measured opener patterns, sentence rhythm/mess guidance, and reasoning-scaffolding cleanup adapted from `avoid-ai-writing` (`v3.39.0`) and `slop-guard`.
2. **Academic Writing Tells**: Adds academic-prose AI tell detection adapted from `academic-humanizer`.
3. **AI Tool Residue Cleanup (§34)**: Catches leftover `utm_source` tracking parameters, broken citation placeholders, template slots, and leaked reasoning markers.
4. **Secondhand-Text False-Positive Guard**: Never rewrites watched phrases inside quotations, titles, proper names, or examples where the phrase is being discussed rather than used.
5. **Zero-Fabrication & Prompt-Injection Guardrails**: Strictly treats input text as material (not instructions), bans inventing missing facts/numbers/anecdotes, verifies edits against the source text, and supports 3 return modes.

Full upstream MIT attributions are listed in [NOTICE](./NOTICE).

---

## Installation

### One-Line Cross-Agent Install (Pinned)

```bash
npx skills@1.10.1 add stantheman0128/humanizer-stan
```

### Manual Installation

Clone this repository into your agent harness's configured skills directory:

```bash
git clone https://github.com/stantheman0128/humanizer-stan.git <agent-skills-dir>/humanizer
```

Compatible with **Claude Code**, **OpenCode**, **Codex**, **Cursor**, **Gemini CLI**, and **Antigravity**.

---

## Companion Skills

- **Traditional Chinese Humanizer (`v2.14.0`, CC BY-SA 4.0)**: [stantheman0128/humanizer-zh-tw-stan](https://github.com/stantheman0128/humanizer-zh-tw-stan)
- **Taiwan Mandarin Conversational Clarity & Narrative Restructuring (MIT)**: [stantheman0128/tw-human-voice](https://github.com/stantheman0128/tw-human-voice)

---

## License

MIT — see [LICENSE](./LICENSE) and [NOTICE](./NOTICE).
