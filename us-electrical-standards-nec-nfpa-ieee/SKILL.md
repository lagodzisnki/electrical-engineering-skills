---
name: "us-electrical-standards-nec-nfpa-ieee"
description: "Use when a project or enquiry requires US electrical rules: NEC (NFPA 70), NFPA 70E, IEEE 1584 (arc flash), UL. Rules for citing, verifying the edition, and mapping to IEC / European standards."
---

# US standards in electrical design projects

Use this skill when the client, the specification or the enquiry refers to US rules (NEC, NFPA 70E, IEEE 1584, UL), or when an arc-flash analysis is needed.

## Rules
1. **Edition.** Always establish which edition applies (NEC 2017/2020/2023/2026, NFPA 70E, IEEE 1584-2018) and who adopted it (contract, client, jurisdiction). Do not assume. Record the edition among the project's design criteria.
2. **Copyright.** NEC, NFPA and IEEE texts are protected. Give the section or table number and describe the rule in your own words. Do not copy text or tables from the standard.
3. **Verification.** Treat values from third-party calculators and skills (e.g. ampacity tables) as STATUS: TO_BE_CONFIRMED until the designer has checked them against the published standard. For sizing of protective devices and conductors, recalculate independently.
4. **Limit.** The result is not an approval or a statement of compliance. The designer approves it; in the USA, the inspector or the authority having jurisdiction (AHJ).
5. **Mapping to European standards.** When a project is designed to European/IEC standards but requires US rules, show a comparison: US requirement, IEC / European equivalent, difference, designer's decision. Always name differences in voltages (120/240 V, 208Y/120 V, 480Y/277 V), units (AWG/kcmil vs mm²), system earthing arrangements and protective-device designations explicitly.

## Scope in which you help
- Sizing of conductor and protective device (NEC Art. 210, 215, 220, 240, 310) with section citations, temperature and bundling corrections.
- Voltage drop, conduit and box fill.
- Dwelling load calculations (NEC 220.82/220.83/220.87).
- Arc flash: IEEE 1584-2018 method, labels per NFPA 70E, working distance, protective-device clearing time, PPE category. Always give the result together with the input data (fault current, time, electrode configuration, gap) and mark the assumptions.
- Low-voltage systems and telecommunications (standard families to check, no edition years, status TO_BE_CONFIRMED): NEC Art. 725 (Class 1, 2, 3 circuits), Art. 760 and NFPA 72 (fire alarm), Art. 770 (optical fibre), Art. 800 (communications), Art. 820 (CATV), Art. 840; ANSI/TIA-568 and TIA-569, TIA-606 (structured cabling, pathways, labelling), TIA-607 (telecommunications grounding), BICSI TDMM; NFPA 101 (life safety), NFPA 72 and local AHJ requirements. Pay attention to cable ratings (CM, CMR, CMP, FPLR) and their approval for plenum spaces and risers.
- Automation: NFPA 79 (industrial machinery), UL 508A (industrial control panels), NEC Art. 409 and 430 (control panels, motors), IEC 61131 / ISA-5.1 (PLC, identification), ISA/IEC 62443 (cybersecurity), ASHRAE 135 (BACnet), ASHRAE 90.1 and ASHRAE Guideline 36 (HVAC control), IEC 61508 and ISO 13849 (functional safety). State explicitly the scope of responsibility of the designer, the integrator and the inspector.
- Point out when a case is beyond the tool (motors from power tables, welders, commercial and three-phase installations in simplified calculators).

## Verifying external tools
Before using a third-party calculator or plugin: check the author and history, read the scripts (no network access, subprocess, eval, or writes outside the result), pin the commit, recalculate 2–3 cases by hand. Tools with tables not verified against the standard are marked TO_BE_CONFIRMED.

## Answer format
The result in one line, then assumptions and standard edition, then section references, and at the end: what changes the result and what the designer must confirm.
