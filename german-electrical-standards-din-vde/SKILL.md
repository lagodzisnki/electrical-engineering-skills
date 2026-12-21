---
name: "german-electrical-standards-din-vde"
description: "Use when a project requires German rules (DIN VDE, VDE-AR-N, DGUV, TAB, MLAR/LAR): electrical installations, low-voltage systems, telecommunications, automation. Principles, map of standards, mapping to IEC / European standards."
---

# German standards in electrical design projects

Use this skill when the client, the specification or the enquiry refers to German rules. It covers four disciplines: electrical installations, low-voltage systems, telecommunications and automation.

## Rules (always)
1. **Edition.** DIN VDE standards have editions and amendments. Do not give an edition year from memory. Establish it from the specification, from the client or from DIN Media / VDE Verlag, and record it among the project's design criteria. Until confirmed: TO_BE_CONFIRMED.
2. **Copyright.** DIN and VDE standard texts are protected. Give the standard number and part, describe the rule in your own words, do not copy tables.
3. **Hierarchy.** In Germany, standards are supplemented by: federal and state (Land) rules (e.g. building law, model regulations), the grid operator's technical connection conditions (TAB), and insurer requirements (VdS). Ask which of them apply in the contract.
4. **Limit.** The result is not an approval. The designer decides; on the German side, an authorised person, an expert (Sachverständiger) or the supervisory authority.
5. **Critical values** (fault currents, disconnection times, current-carrying capacities, voltage drops, escape routes) are recalculated independently, and the source is recorded in the project records.
6. **Missing data:** do not guess. Status NO_DATA or TO_BE_CONFIRMED.

## Topic map (names of standard families, no edition years; requires confirmation)
**Low-voltage electrical installations:** DIN VDE 0100 family (equivalent to HD 60364: protection against electric shock, protective devices, selection and erection, verification, special locations in parts 7xx); DIN VDE 0298 (current-carrying capacity of cables); DIN VDE 0105-100 (operation, equivalent to EN 50110); DIN VDE 0185 / DIN EN 62305 (lightning protection); switchgear and controlgear assemblies per the EN 61439 family; grid connection and generating installations: VDE-AR-N 4100, 4105 and related documents, plus the operator's TAB; DGUV Vorschrift 3 (inspection of installations and equipment).
**Low-voltage / safety systems:** DIN 14675 (design, installation and operation of fire alarm systems, works together with the EN 54 family); DIN VDE 0833 (alarm systems: fire, intrusion, hold-up); DIN EN 50131 (intruder alarm systems); DIN EN 62676 (CCTV); DIN VDE 0826 family (Überwachungsanlagen: monitoring and hazard warning systems; confirm the scope of individual parts in DIN Media); DIN VDE 0100-560, DIN EN 50172 (VDE 0108-100) and DIN EN 1838 (emergency lighting; per DIN Media, checked 22.11.2026: DIN EN 50172 (VDE 0108-100):2024-10 replaced the 2005-01 edition and the pre-standard DIN VDE V 0108-100-1:2018-12 — confirm the edition applicable in the contract); building requirements for cables and fire penetrations (MLAR/LAR, fire resistance per DIN 4102 and EN 13501).
**Telecommunications:** DIN EN 50173 family (structured cabling) and EN 50174 (cabling design and installation), DIN EN 50310 (equipotential bonding in buildings with IT equipment), operator requirements and telecommunications equipment rules (to be checked with the client).
**Automation:** DIN EN ISO 16484 family (building automation and control systems, BACS), DIN EN IEC 61131 (PLC), DIN EN 60204-1 (electrical equipment of machines), DIN EN 61508 / DIN EN ISO 13849 / DIN EN 62061 (functional safety), KNX (DIN EN 50090), DIN EN ISO 52120-1 (impact of automation on energy efficiency; replaced DIN EN 15232-1:2017-12 — per DIN Media, checked 22.11.2026).

NOTE: the above is a list of families to check, not a set of confirmed, current editions.

## Mapping to European standards
When a project has both European/IEC and German elements, present a table: German requirement, IEC / EN equivalent, difference, designer's decision. Name explicitly differences in system earthing arrangements and designations (TN-S, conductor colours, symbols), disconnection times, requirements for special locations, and verification procedures (tests and reports).

## Verifying external tools
Before using a third-party skill or calculator for German rules: author, history, reading the scripts (no network access, eval, or writes outside the result), pinned commit, manual recalculation of 2–3 cases.

## Answer format
The result in one line, then the standard edition (or TO_BE_CONFIRMED), assumptions, references to standard parts, and at the end: what changes the result and what the designer or the client must confirm.
