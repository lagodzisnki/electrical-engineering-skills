---
name: "output-quality-check"
description: "Final quality check before delivering a result — numbers, net/gross, units and orders of magnitude, criteria and assessments in calculations, XLSX↔DOCX consistency, scope completeness, form; for design documentation, consistency checks; for an electrical engineering answer, a dedicated checklist. Use as the last step of every quotation, audit, report, letter, calculation and design document."
---

# Output quality check before delivery

Goal: the reader should not find errors that could have been caught mechanically. The check is quick and mechanical — do not rewrite the whole work.

## A. Numbers (always, by script when there are files)

- Subtotals = final total; percentages add up to 100 %.
- Every amount marked **net** or **gross**; VAT calculated only where needed.
- Consistent units (currency, man-hours, m², kW, mm², A, V).
- XLSX: no `#REF!`, `#DIV/0!`, `#VALUE!`; formulas instead of typed results; recalculate the file (e.g. LibreOffice headless) and read the values.
- Recalculate 2 numbers by hand from the source as a spot check.

## B. Consistency between documents

- Amounts in the offer DOCX = amounts in the calculation XLSX (price, options O1…On, supervision).
- A client offer does **not** contain comparative methods or the minimum price.
- Dates, building name, procedure number and client name identical in all files.

## C. Subject completeness

- Quotation: all disciplines and stages from the request; I&C, designer's supervision, bills of quantities/specifications, as-built documentation, BIM with licences — included or explicitly excluded.
- Electrical calculations: assumptions and standard stated; result compared with the permissible value.
- Financial report: facts / calculations / assumptions / recommendations separated; recommendation table with priority and deadline; limitations of the analysis.
- Letter: position, facts with dates, expectation with deadline; author's signature.

## C1. Calculations and engineering answers

Apply to every calculation, sizing, opinion and technical answer.

- Units and orders of magnitude: A / kA, kW / kVA / kvar, lx / cd/m², cal/cm² / J/cm², Ω / mΩ, m / km, mm².
- Every criterion has a basis (act or standard with edition, or the note "typical — to be confirmed"). Every assessment is COMPLIES / DOES NOT COMPLY / NOT ASSESSED / NOT APPLICABLE; missing data never gives COMPLIES.
- Fault currents: both Ik max and Ik min are given. Fault protection assessed for the system earthing arrangement and for each source (grid, generator, UPS, inverter).
- Borderline result: sensitivity to the uncertain input is shown.
- Fire-safety circuits: source, position relative to the fire switch, protective devices, function maintenance as an E30/E90 system (not only the PH class).
- Lighting: result for each area separately; emergency scene calculated with the emergency luminous flux; standard edition named.
- Tool named truthfully: DIALux, ETAP, cost-estimate software only when a result file exists; otherwise "own calculation". Fault currents: name the tool and its version.
- Data marked [DATA] / [ASSUMPTION] / [TO BE VERIFIED]; status WORKING or FOR CHECKING in the header. Issue version only on instruction: without working markings and AI mentions, signature space left empty, no qualification numbers from memory.
- End of the answer: what was done · what was not assessed · what blocks issue · what decision is needed.

## D. Form

- Correct Polish characters (ąęśćźżłóń) in files and file names.
- The file opens; DOCX/PDF — preview page 1 as an image.
- File name: `<type>-<building>-<scope>-<YYYY-MM-DD>.<ext>`.

## E. Design documentation (consistency checks before issue)

Apply when delivering calculations, diagrams, plans, description, schedule, bill of quantities or specifications. Each point ends with one of three results: OK (give the numbers), ERROR (correct it) or NOT CHECKED (give the reason). Do not write OK without comparing numbers.

1. Each circuit is on the diagram, on the plan and in the schedule. Give three numbers: circuits in the register / on diagrams / on plans.
2. Power totals of switchboards and feeders agree; power from the balance = connected power = sum of circuits. Give the numbers in kW.
3. Ik max ≤ Icn/Icu at every point; Ik min ≥ tripping current within the required time. Missing Ik = NO_DATA, not OK.
4. Quantities in the bill of quantities follow from the register and drawings: compare at least the 5 items with the highest value or quantity.
5. Fire-safety equipment supplied in accordance with the fire-switch concept.
6. Every product has an indicated approval document.
7. All drawings are on the drawing list; number, revision and date on the drawing = in the register.
8. The issue version contains no working markings or estimated lengths. Search the files by script, not by eye.

This check is the author's check. It does not replace an audit or the designer's decision.

## Result of the check

- Fix errors before delivery — do not report them as "to be improved".
- In the reply, one line: `Check: totals, net/gross, offer↔calculation consistency — OK` or specifically what could not be checked and why.
- For high-stakes results (large offers, protective-device sizing, disputes) run an additional check by a separate agent instructed to "find errors, do not fix" (this is not a design check within the meaning of building law nor an independent review — do not call it that).
