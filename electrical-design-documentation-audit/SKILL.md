---
name: "electrical-design-documentation-audit"
description: "Audit of electrical and low-voltage (E/ELV) design documentation (building permit design, technical design, detailed design, functional-utility programme, as-built): completeness, compliance with regulations, calculations, coordination, consistency, comment log graded Critical/Major/Minor."
---

# Audit of electrical / low-voltage design documentation

Use this skill when a design (building permit design PB, technical design PT, detailed design PW, functional-utility programme PFU, concept, as-built documentation) is to be checked: verification for the client, check before pricing the works, taking over a design, dispute, SSP/ELV audit, expert opinion.

This skill describes the method and the format. It does not replace domain expertise on conductor and protective-device sizing, lighting standards, fire alarm, voice alarm, lightning protection or arc flash.

Polish abbreviations used: PB — building permit design, PT — technical design, PW — detailed (execution) design, PFU — functional-utility programme, SWZ — automatic disconnection of supply, WT — Polish Technical Conditions.

## 0. Rules

1. **A comment = evidence.** Each comment has: sheet/drawing and location, quotation or description of the state, requirement (regulation, standard with year, guideline, manufacturer data), consequence, recommendation. A comment without a basis is a suggestion — mark it as such.
2. **Recalculate, don't judge by eye.** Recalculate key calculations independently (voltage drops, automatic disconnection, fault currents, protective-device sizing, lighting, power balance, battery autonomy of fire alarm / voice alarm) for critical and longest circuits.
3. **Revisions.** Work on the indicated revision; list the documents with revision number and date. Contradictions between revisions are a separate comment.
4. **Regulations in their current wording.** Building law, Technical Conditions, the ordinance on the scope of the building permit design, the ordinance on design documentation, technical specifications (STWiORB) and the investor's cost estimate (Dz.U. 2021 poz. 2454 and Dz.U. 2021 poz. 2458) [TO BE VERIFIED consolidated text; state the check date in the document], fire-safety rules — check consolidated texts. List withdrawn standards together with the replacing standard.
5. Factual tone, no assessment of the author as a person. The documentation is someone else's property: do not share it outside the commission.

## 1. Audit scope (establish at the start)

Purpose (for the client / before pricing / dispute / before issue), documentation stage, disciplines, depth (formal review / technical review / with recalculations), time. If not specified, assume: technical review with recalculation of critical circuits, and state this.

## 2. Completeness

Checklist by stage (PB / PT / PW) — mark `PRESENT / MISSING / INCOMPLETE`:
- title page, designer's and checker's declarations, qualifications and chamber membership certificates,
- technical description: basis of the design, scope, power supply (DSO connection conditions, connected power, system earthing), power balance, shock protection, surge protection, lightning protection, fire safety (fire switch, supply of fire-safety equipment with fire-resistant cables), emergency lighting, testing, occupational safety,
- calculations: power balance, sizing of cables and protective devices, voltage drops, fault currents, automatic disconnection, selectivity, lighting (Em, U0, UGR, Ra), emergency lighting, batteries,
- drawings: site plan (cable routes), plans of all floors, switchboard diagrams, ELV system diagrams, risers, installation details, legend,
- schedules: luminaires, equipment, cables; data sheets where required,
- approvals: fire-safety expert, DSO, others,
- technical specifications (STWiORB) and bill of quantities (if in scope).

## 3. Technical compliance

Additionally, always:
- **supply and balance**: power from the balance = connected power = sum of circuits on the diagrams (discrepancy → `DATA CONFLICT`),
- **shock protection**: system earthing arrangement, condition Zs·Ia ≤ U0, disconnection times 0.4 s / 5 s, 30 mA RCD where required (sockets, bathrooms, outdoor circuits, HD 60364-4-41 and Part 7),
- **sizing**: Ib ≤ In ≤ Iz with grouping and temperature factors, ΔU (lighting, final circuits), PE and N, selectivity,
- **fire safety**: equipment that must operate during a fire supplied and wired with the required fire resistance (PH/E90), fire switch, emergency lighting per PN-EN 1838 and PN-EN 50172, penetrations through fire separations,
- **ELV**: fire alarm (PN-EN 54, CNBOP), voice alarm, intruder alarm, access control, CCTV, LAN (PN-EN 50173/50174) — backup supply and autonomy time, separation of routes from power installations,
- **lightning protection and earthing**: LPS class from the risk analysis per PN-EN 62305-2, coordinated SPDs T1/T2/T3,
- **fault currents and apparatus**: Ik max and min at every point, Ik max ≤ Icn/Icu, Ik min ≥ tripping current within the required time, selectivity from manufacturer tables (not "by eye"), reactive power compensation,
- **cables**: CPR class required for the given route, fire resistance where required by fire safety,
- **emergency lighting**: battery, autonomy time, category per PN-EN 50172,
- **where in scope**: arc flash (IEEE 1584, NFPA 70E) — assumptions and results; DALI and control — bus load, addressing, power supply.

## 4. Multidisciplinary coordination

Clashes and missing interfaces: HVAC (power and control of air-handling units, fire dampers, smoke extraction), plumbing (pumps, water heaters, wet zones), structure (penetrations, load capacity of routes), architecture (fire compartments, escape routes, suspended ceilings under luminaires), technology. Every load from another discipline must have a circuit and protection.

## 5. Consistency of documents

Description ↔ drawings ↔ diagrams ↔ schedules ↔ bill of quantities ↔ specifications: quantities, types, cross-sections, circuit designations. Brand names without "or equivalent" with a public contracting authority. For the bill of quantities: whether it covers all drawings.

## 6. Comment log

XLSX (source) + DOCX or PDF for handover. Columns:

`No. | Document / drawing | Location | Category (completeness / safety / regulatory compliance / calculations / coordination / consistency / editorial) | Severity | Description of state | Requirement and basis | Consequence | Recommendation | Designer's response | Status`

Severity:
- **Critical**: danger to life, fire, non-compliance with a regulation blocking the permit or acceptance, calculation error that changes the sizing,
- **Major**: non-compliance with a standard, missing element affecting cost or execution, clash,
- **Minor**: editorial issues, designations, readability.

At the beginning of the report: summary (number of Critical/Major/Minor comments, the 5 most important ones, readiness assessment: `READY FOR ISSUE` / `READY FOR ISSUE AFTER CORRECTIONS` / `REQUIRES MAJOR REWORK`), scope and limitations of the audit (what was not checked), list of documents with revisions. At the end: cost impact of major comments, if the audit precedes pricing.

## 7. Check before delivery

- [ ] every Critical and Major comment has a basis and a location in the documentation,
- [ ] recalculations of critical circuits attached as an appendix,
- [ ] standards with edition year, withdrawn ones indicated,
- [ ] scope and limitations of the audit described,
- [ ] no personal assessment of the design's author.
