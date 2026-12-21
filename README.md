# Electrical Engineering Skills for Claude

A small collection of general-purpose Claude Skills prepared by an electrical design office. They cover working methods for electrical and low-voltage (ELV) design projects, standards navigation, tender and contract analysis, meeting minutes and business correspondence.

The skills describe **methods, checklists and working rules**. They are written to be generic: they contain no client data, prices or company templates. Results produced with these skills are working results and must be checked and approved by a qualified designer. Always verify the current edition of standards and regulations.

## Skills

### Electrical engineering
| Skill | What it does |
|---|---|
| [us-electrical-standards-nec-nfpa-ieee](us-electrical-standards-nec-nfpa-ieee/SKILL.md) | Working with US rules (NEC, NFPA 70E, IEEE 1584 arc flash, UL): editions, copyright-safe citation, mapping to IEC / European standards. |
| [german-electrical-standards-din-vde](german-electrical-standards-din-vde/SKILL.md) | Working with German rules (DIN VDE, VDE-AR-N, DGUV, TAB, MLAR/LAR) for electrical, low-voltage, telecom and automation; topic map of standard families. |
| [renewables-pv-bess-grid-connection](renewables-pv-bess-grid-connection/SKILL.md) | PV, battery storage, grid connection, formalities, economics, risks and subsidies — scope and procedure. |
| [protective-structures-electrical](protective-structures-electrical/SKILL.md) | Electrical and low-voltage requirements for shelters and protective structures under the Polish regulation (Journal of Laws 2025, item 1548). |
| [electrical-design-documentation-audit](electrical-design-documentation-audit/SKILL.md) | Method for auditing electrical/ELV design documentation: completeness, compliance, calculations, coordination, consistency, graded comment log. |

### Tenders, contracts and offers
| Skill | What it does |
|---|---|
| [tender-specification-analysis](tender-specification-analysis/SKILL.md) | Analysis of a tender specification or request for quotation: scope, conditions, deadlines, criteria, contract pitfalls, risks, questions, go/no-go. |
| [construction-contracts-fidic-poland](construction-contracts-fidic-poland/SKILL.md) | Analysis of construction and design contracts under Polish law and FIDIC. |

### Office workflow
| Skill | What it does |
|---|---|
| [meeting-minutes](meeting-minutes/SKILL.md) | Turns a meeting transcript into structured minutes with an action table and a draft follow-up email. |
| [meeting-recordings-transcription](meeting-recordings-transcription/SKILL.md) | Gets text from a meeting recording or transcript (local Whisper transcription) and hands over to meeting-minutes. |
| [business-correspondence](business-correspondence/SKILL.md) | Business letters and emails of a design office: structure, tone, responses to comments. |
| [output-quality-check](output-quality-check/SKILL.md) | Final mechanical quality check of numbers, consistency, completeness and form before delivery. |

## How to use with Claude

1. Download this repository (Code → Download ZIP) or clone it.
2. In Claude, open **Settings → Capabilities** (or **Customize → Skills**, depending on your plan) and upload a skill folder packed as a ZIP. Each skill is one folder containing a `SKILL.md` file; the ZIP must contain the folder with `SKILL.md` at its top level or directly inside.
3. Enable the skill and start a conversation related to its topic, or name the skill explicitly.
4. For Claude Code, copy the skill folders into `~/.claude/skills/` or `.claude/skills/` in your project.

Skill availability depends on your Claude plan. Menu names may change.

## Notes

- Skills that refer to Polish law (public procurement, Civil Code, protective structures) keep the Polish legal references; check the current wording before use.
- Standard texts (NEC, NFPA, IEEE, DIN, VDE, PN-EN) are copyrighted; the skills instruct Claude to cite section numbers and paraphrase, not to reproduce standard texts.

## Author

Prepared by **Eko Elprom sp. z o.o.**

## License

Licensed under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [LICENSE](LICENSE).
