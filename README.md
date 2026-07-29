# Technical English — ASD-STE100 Simplified Technical English Skill

A [Hermes Agent](https://hermes-agent.nousresearch.com/) skill implementing the ASD-STE100 Issue 8 specification for controlled technical writing.

## What is STE?

ASD-STE100 Simplified Technical English is a controlled natural language designed to make technical documentation clear, unambiguous, and easy to understand for non-native English speakers. Originally developed for aerospace maintenance (1986), now used across automotive, medical, defense, IT, and heavy machinery.

The specification has two parts:
- **Part 1 — Writing Rules:** 53 rules in 9 sections covering grammar, style, sentence structure
- **Part 2 — Controlled Dictionary:** ~900 approved words (each with one meaning, one part of speech) + ~1,200 unapproved words with alternatives

## Skill Features

- All 53 writing rules with examples
- 6 general recommendations (GR-1 through GR-6)
- Dictionary structure explanation (4-column format)
- Quick reference table: common unapproved → approved word replacements
- 10 common pitfalls
- 14-item verification checklist
- Actionable workflows for writing, auditing, and converting STE-compliant text
- Dictionary lookup commands for the full reference

## Directory Structure

```
technical-english-github/
├── skill/
│   ├── SKILL.md              # Full skill with all 53 rules, workflows, pitfalls, checklist
│   └── references/
│       └── ASD-STE100-ISSUE-8.txt   # Pointer to full spec download location
├── .gitignore
├── LICENSE
└── README.md
```

## Usage

Load the skill in Hermes Agent:
```
skill_view(name='technical-english')
```

### Workflows

- **Write** — Create STE-compliant text from scratch (7-step process)
- **Audit** — Check existing text for compliance (rule-by-rule, structured report)
- **Convert** — Transform non-STE text to STE (4-pass: words → grammar → structure → style)

### Dictionary Lookup

The full 45,338-line ASD-STE100 Issue 8 specification can be downloaded free from the [official ASD site](https://www.asd-ste100.org/). Place it at `skill/references/ASD-STE100-ISSUE-8-full.txt` for in-skill dictionary lookups.

## Topics

`technical-writing`, `controlled-language`, `aerospace`, `documentation`, `ste100`, `simplified-technical-english`, `asd-ste100`

## License

MIT — see [LICENSE](LICENSE)

The skill content is original work. The ASD-STE100 specification itself is © ASD, 2021 — All rights reserved. Download the official free copy from [asd-ste100.org](https://www.asd-ste100.org/).