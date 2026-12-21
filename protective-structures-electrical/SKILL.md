---
name: "protective-structures-electrical"
description: "Electrical and low-voltage requirements for shelters and protective structures under the Polish regulation on technical conditions for protective structures (Journal of Laws 2025, item 1548), and emergency shelter places: power supply, TN-S, emergency escape lighting 5 lx / 3 h, generator, BESS, EMP, penetrations, contamination detection. Use for design, functional-utility programme (PFU), audit or cost estimate of a protective structure."
---

# Protective structures — electrical and low-voltage installations

Risk is always HIGH.

Source of the content: a review of 20.10.2026 prepared from the published text of the regulation. The paragraph numbers below come from that report: before inserting them into an outgoing document, confirm them in the text of the act and state the legal status as of [TO BE VERIFIED for changes after 20.10.2026].

This skill summarises requirements of a Polish legal act. It is not a substitute for the act or for the designer's decision.

## 1. Scope of application

- Regulation of the Polish Minister of the Interior and Administration of 4.11.2025 on technical conditions for protective structures (Journal of Laws 2025, item 1548), in force since 28.11.2025. It applies to shelters S-1, S-2, S-3 and protective hideouts U-1, U-2, U-3.
- Emergency shelter places (MDS) are not protective structures: the regulation does not apply to them directly. Use the requirements for U-1 as a reference point only with the designer's consent and state this in the document; verify the formal basis for MDS for each commission.
- A structure with a dual function (garage, hall, auditorium) meets the fire-safety requirements of both functions: fire alarm (SSP), voice alarm (DSO) and smoke extraction follow from the primary function, not from this regulation.

## 2. Data without which you do not size anything

Category (U-1…S-3) and capacity, number of protective zones, protection time (set by the civil protection authority or the client), primary function of the building, type of ventilation (natural / mechanical / filter ventilation), backup source, relation to the fire switch (PWP) of the parent building. If any is missing: ask questions, or issue a CONDITIONAL CONCEPT.

## 3. Electrical installation (§ 51)

- Connection point with the possibility of disconnection from the grid, protected among other things against fragments.
- Separate PE and N in distribution and final circuits (TN-S).
- RCDs, overcurrent circuit-breakers in final circuits, selectivity of protective devices (requires analysis with manufacturer tables), SPDs.
- Copper conductors for cross-sections up to 10 mm².
- Dedicated circuits: lighting, sockets, fans, heating, IT equipment, loads with individual protection, external installations in the access zone.
- Main switch inside the protective structure. Conflict with the building's fire switch (Polish Technical Conditions, WT § 183): the solution is agreed with the fire-safety expert; the building's fire shutdown must not deprive the structure of its backup supply during the protection period.
- Installation on the surface of walls and ceilings, routes straight and parallel to edges; conductors are not run inside the structure (except penetrations). During the protection period, no suspended ceilings or raised floors above the installations (§ 62).
- Penetrations: protection against fragments and radiation; in shelters, protection of conductors against shear under shock; no penetrations through the ceiling unless the continuity of the protective plane is maintained; products per Annex No. 4 (gas-tight, strength 20 kN); EI class not lower than that of the separating element.
- Independence of zones (§ 10(6)): a fire in one protective zone must not interrupt the supply of another — separate feeder lines or switchboards, routes outside the other zone or with function maintenance.

## 4. Lighting

- Emergency escape lighting (§ 10(5)): automatic, at least 5 lx at floor level, at least 3 h — in rooms occupied by people, circulation areas, vestibules and airlocks. This also applies to hideouts of up to 150 people, although § 51(9) exempts them from the other lighting requirements.
- Standards referenced in Annex No. 1: PN-EN 1838:2025-05, PN-EN 50172:2025-04, PN-EN 12464-1:2012. Calculations at floor level, with the emergency luminous flux; battery for 3 h with an ageing factor.

## 5. Backup power supply (§ 52, § 11)

- A generating set is mandatory in shelters for more than 300 people; rated for all equipment necessary for operation (filter ventilation, pumps, lighting, communications, detection, electric heating, lifts in the access zone).
- Generator room inside the protective plane or a separate protective structure (REI 120). Generator requirements: operating temperature range, gas-tightness, noise up to 110 dB(A) at 1 m, cooling during the isolation period, flexible connections. Generator-room fans start automatically with the generator (§ 47).
- Generator, fuel tank and fuel pump, and energy storage above 2 kWh — a separate fire compartment. A UPS with batteries above 2 kWh is not placed in a switchroom without separation.
- Ex design depending on the fuel (flash point below 55 °C) and the type of batteries (hydrogen release).
- Hideouts: mechanical ventilation requires a backup power source for the fans or a manual drive (§ 34) — this decision changes the scope of the discipline.
- Backup water intake: backup power supply for pumps for at least 2 h (§ 48). Filter ventilation at least 48 h, isolation at least 4 h (§ 41). Other autonomy times follow from the protection time — this is data from the authority or the client, not an AI assumption.
- Parallel connection of PV and small wind turbines is permitted.

## 6. Automation and low-voltage systems

- Filter-ventilation control: modes clean ventilation → filter ventilation (overpressure at least 50 Pa) → isolation (at least 20 Pa); fan with stepless control; overpressure and flow measurement.
- Control electronics in shielded enclosures (EMP protection) and shock-resistant (§ 37); for shelters, equipment shock resistance at least 12.5 g. The regulation gives no quantitative EMP levels: define the protection level in the contract or the functional-utility programme (PFU).
- Minimum scope of low-voltage systems (§ 58, Annex No. 9, § 18): CO and CO₂ detectors, temperature and humidity measurement, VHF receiver with external antenna or a communications system indicated by the civil protection authority, chemical and radiological contamination detection operating on power failure (shelters), airlock door signalling or interlocking, differential pressure gauges.
- Rooms for power equipment separated EI 60, doors EI 30 (§ 32); equipotential bonding per PN-EN 50310 and PN-HD 60364-5-54.
- CCTV, access control, mobile signal boosters — do not follow from the regulation; only at the client's request.

## 7. What the regulation does not specify

Function-maintenance classes of cables (follows indirectly from § 10(6) and fire-safety rules), quantitative EMP requirements, lightning protection (PN-EN 62305 is not in Annex No. 1 — apply it to above-ground parts: air intakes, antennas), protection time. Mark each of these values as a decision of the designer or client, with its source.

## 8. Typical mistakes

Emergency escape lighting 1 lx / 1 h as in an ordinary building; concealed installation or installation in a raised floor; TN-C up to the structure's switchboard; no selectivity analysis; common supply of two protective zones; ordinary penetrations instead of shelter penetrations; UPS with a large battery in the switchroom; building fire switch cutting off the shelter's backup supply; applying the regulation to MDS as a legal basis; autonomy time assumed without a decision of the authority.

## 9. Additional design work to include in the scope

Additional studies: selectivity analysis, power and fuel balance for the protection time, emergency escape lighting calculations at floor level, filter-ventilation automation, approvals with the fire-safety expert and the civil protection authority (approval time outside the offer deadline). Agreement of capacity, protection time and communications system with the authority — as a condition in the offer.

## 10. Result

Table `Requirement | Basis (§) | Status in the design | Assessment (COMPLIES / DOES NOT COMPLY / NOT ASSESSED / NOT APPLICABLE) | Note`, list of questions to the authority and the fire-safety expert, status WORKING.
