# claude-skill-bm

A Claude skill for Bahasa Malaysia — covering three registers used daily by Malaysian professionals, writers and developers.

Built by [@ahozir-ux](https://github.com/ahozir-ux).

---

## What This Skill Does

Installs three BM language registers into your Claude environment:

**Register 1 — Conversational & Islamic BM**
For app interfaces, notifications, Islamic reflection content, and user-facing copy. Covers correct Islamic terminology, natural Malaysian phrasing, UI copy patterns, and common English-to-BM translation errors to avoid.

**Register 2 — Formal Regulatory & Corporate BM**
For government correspondence, MCMC licensing documents, ministerial briefs, and surat rasmi. Covers correct structure, honorific usage, regulatory terminology (AKM 1998, SKMM, NFP/NSP/ASP licences), and formal language patterns.

**Register 3 — Editorial BM**
For public-facing articles, newsletters and explainers on technology, telecoms, AI and the economy. Puts reading flow first: one idea per sentence, plain connectors, explain-then-name, a working technology glossary, and before/after examples. First built for the Rekiran Brief.

**Bonus — Address Normalisation Reference**
Abbreviation expansion table (JLN→Jalan, KG→Kampung, TMN→Taman), ambiguous case handling, and TTS pronunciation guide for Malaysian addresses.

---

## Installation

### Option A — Manual install (Claude.ai computer use)

1. Download or clone this repository:
```bash
git clone https://github.com/ahozir-ux/claude-skill-bm.git
```

2. Copy the skill folder into your Claude skills directory:
```bash
cp -r claude-skill-bm /mnt/skills/user/bm-language
```

3. Claude will automatically detect and load the skill in future sessions.

### Option B — Claude Code

From your project directory:
```bash
git clone https://github.com/ahozir-ux/claude-skill-bm.git /mnt/skills/user/bm-language
```

---

## Usage

Once installed, Claude will apply this skill automatically when you:

- Ask it to write BM notifications, app copy, or reflection prompts
- Draft a surat rasmi or MCMC correspondence
- Request BM text that avoids direct English translation
- Ask it to expand or normalise a Malaysian address string
- Use Islamic terminology naturally in BM context

You can also trigger it explicitly:

> "Using the BM language skill, write a morning notification for a Muslim reflection app."

> "Draft a surat rasmi to MCMC applying for an NSP licence."

> "Normalise this address for TTS: No 5, Jln SS2/24, KG Baru, 47300 PJ"

---

## Examples

See the `/examples` folder for sample inputs and expected outputs:

| File | Register | Use Case |
|------|----------|----------|
| `conversational-bm-warm-register.md` | Conversational | Warm, natural BM for personal apps |
| `surat-rasmi-kerajaan.md` | Formal Regulatory | Malaysian government correspondence |
| `address-normalisation.md` | Address | TTS-ready address expansion |

---

## Token Cost

This skill file is approximately 4,000 tokens. It loads once at session start. At Claude API pricing, cost per session is a fraction of a US cent. For personal Claude.ai subscribers, it draws from your existing plan — no additional charge.

---

## Contributing

Contributions welcome. Priority areas:

1. **Additional Islamic terminology** — especially less common Arabic-origin terms used in Malaysian Islamic context
2. **State-specific address abbreviations** — Sabah, Sarawak, and East Malaysia variants are underrepresented
3. **Regulatory terminology updates** — post-2024 MCMC instruments, JENDELA 2 specific terms
4. **Examples** — real-world input/output pairs for both registers

### How to contribute

1. Fork the repo
2. Add or edit content in `SKILL.md`
3. Add a matching example in `/examples` if relevant
4. Submit a pull request with a clear description of what you added and why

Please do not submit AI-generated BM text as examples without native speaker verification.

---

## Roadmap

- [ ] Jawi script support section
- [ ] Sabah/Sarawak address variants
- [ ] Integration with `bm-address-normaliser` npm/pip library (coming separately)
- [ ] Versioned releases with changelog
- [ ] Powered by [bm-address-normaliser](https://github.com/ahozir-ux/bm-address-normaliser) for address expansion
---

## Disclaimer

This skill and all examples illustrate BM language conventions, structure, and usage patterns only. Nothing in this repository constitutes legal, regulatory, procedural, or professional advice.

Formal regulatory examples show correct surat rasmi language and structure — they do not represent the official requirements, procedures, or positions of any Malaysian government agency or regulatory body. Always verify current requirements directly with the relevant authority before submitting any official document.

The author accepts no liability for any reliance placed on the contents of this repository.

---

## License

MIT License — free to use, modify, and distribute with attribution.

---

## Author

Ahmad Hozir — Malaysian regulatory professional and developer.
[github.com/ahozir-ux](https://github.com/ahozir-ux)
