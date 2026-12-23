# Classical heuristic evaluation — Milestone 2

**Status:** Preliminary AI-assisted desk review of the current Figma prototype. Team validation is pending. No participant sessions were conducted for this review.

## Scope and method

The review covers the five main-flow frames F01–F05 and the AI feature screens that affect the same patient tasks: IA00–IA05, IA10–IA12 and IA14. It also checks the official requirement route R02. The focus is on finding the current waiting stage, the next action, the requirement status and the correct source when an AI explanation is uncertain.

The review applies Nielsen’s ten usability heuristics to visible frames and to targeted prototype routes. The route IA03 → IA10/IA11 → R02 → Estado was checked in the Figma interaction map. This is a design inspection; it does not establish success with users or verify every one of the prototype’s 281 interactions.

Severity and frequency use the 0–4 scale proposed on the Figma “Plan de prueba y exposición” page. Severity: 0 none, 1 cosmetic, 2 minor, 3 major, 4 critical. Frequency: 0 not expected in the reviewed flow, 1 rare, 2 occasional, 3 common, 4 every attempt of the relevant flow. The ranking score is the mean of severity and frequency. Scores are preliminary judgments, not measured user-impact data.

## Findings

| ID | Heuristic | Screen and observation | Severity | Frequency | Mean | Status |
|---|---|---|---:|---:|---:|---|
| H-01 | Match to the real world; error prevention | F02 now displays “Simulación · No uses datos reales”; the same notice appears in FC02. | 2 | 4 | 3.0 | Corrected in design; participant review pending |
| H-02 | Visibility of system status; explanations | IA01 now displays the fictional institution and record date alongside the explanation. The default FC15 answer also displays them. | 3 | 4 | 3.5 | Corrected in design; participant review pending |
| H-03 | User control; consistency; visibility of status | The route IA11 → R02 → Estado previously returned to the older IA00 record. The revised wiring sends users back to IA10 when they came from the updated record. | 3 | 2 | 2.5 | Corrected in interaction map; live walkthrough pending |

### H-01 · Label the simulated sign-in

**Reinspection, 23 December:** F02 and FC02 now show “Simulación · No uses datos reales”. [Current F02 capture](evidence/2026-12-23-F02-simulated-signin.png) · [Current FC02 capture](evidence/2026-12-23-FC02-simulated-signin.png). The prior annotated image below records the earlier finding.

**Original finding:** F02 had ClaveÚnica branding and RUN/password fields without a simulation notice. A participant could mistake it for a live service or try to enter real credentials. The notice has since been added.

**Correction proposed in the original review:** add a visible, persistent notice such as “Simulación de acceso. No ingreses tus credenciales reales.” Do not ask test participants to enter actual credentials.

![Annotated F02 capture showing the missing simulation notice](evidence/H01-F02-simulated-signin.png)

[F02 in the current Figma file](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=5-3)

### H-02 · Show the source and date beside the AI explanation

**Reinspection, 23 December:** IA01 and the default FC15 response now show the fictional institution and record date. [Current IA01 capture](evidence/2026-12-23-IA01-source-date.png) · [Current FC15 capture](evidence/2026-12-23-FC15-source-date.png). The prior annotated image below records the earlier finding.

**Original finding:** IA01 warned that AI can be wrong and linked to the official requirement, but did not show the institution or record date beside the explanation. Both are now visible in the inspected frame.

**Correction proposed in the original review:** show the institution and record date next to the explanation, for example “Centro Hospitalario Demo · Actualizado el 20 oct 2026”, and retain the official-record link. This finding also corrects the earlier documentation claim that IA01 visibly showed those details.

![Annotated IA01 capture showing that the institution and record date are not visible](evidence/H02-IA01-source-date.png)

[IA01 in the current Figma file](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-441)

### H-03 · Preserve the updated record after following the official link

**Reinspection, 23 December:** IA10 and IA11 mark the updated context when opening R02. Estado in R02 and R01 now routes to IA10 for that context; ordinary context routes to IA00. IA10 visibly shows “Registro actualizado: 21 oct 2026”. This was checked against the saved interaction map and a rendered capture; a live walkthrough and user testing remain pending. [Updated status capture](evidence/2026-12-23-IA10-updated-record.png).

**Original finding:** IA11 → R02 → Estado opened IA00, which displayed the earlier 20 October status after the updated record had been viewed. The revised conditional return is described above and remains to be exercised live.

**Suggested correction:** preserve the active 21 Oct record context when returning, or clearly label the earlier record and give the patient an explicit route to the current one. Recheck the complete route after the change.

![Annotated IA11 capture showing the official-record action connected to the stale return path](evidence/H03-stale-record-return.png)

[IA11](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-708) · [R02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-804) · [IA00](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-352)

## Heuristic coverage notes

| Nielsen heuristic | Evidence reviewed | Preliminary result |
|---|---|---|
| 1. Visibility of system status | F03 shows the reported stage, last update and next action. IA03 and IA04 provide update and failure messages. | H-02 is corrected in the inspected design; the revised H-03 interaction still needs a live walkthrough. |
| 2. Match between system and the real world | The main flow uses patient-facing Spanish and names the document, location and deadline. | H-01 is corrected in the inspected frames. Check whether participants understand the label. |
| 3. User control and freedom | F05 has a labeled return action; AI screens offer routes to the official record or the main case. | The H-03 interaction map now distinguishes the updated and original contexts; confirm this behavior in a live walkthrough. |
| 4. Consistency and standards | F04 labels Pending, Under review and Validated with text, icons and color. | Labels are distinct in the list. Recheck consistency across the updated-record route. |
| 5. Error prevention | IA02, IA04 and IA05 distinguish missing information, an unavailable explanation and conflicting data. | Recovery choices are visible. F02 and FC02 now identify the simulated sign-in. |
| 6. Recognition rather than recall | F03 shows the next action; F04 lists requirement states; F05 groups submission mode, place and deadline. | Clear in the sampled frames. |
| 7. Flexibility and efficiency of use | AI is optional and the main status and requirements routes remain available. | No major issue observed in the sampled screens. |
| 8. Aesthetic and minimalist design | The primary screens use a clear heading, status card and action hierarchy. | No major overload observed in the sampled frames. |
| 9. Help users recognize, diagnose and recover from errors | IA02, IA04 and IA05 explain the condition and offer a next route. | Recovery is visible in these frames; user comprehension remains untested. |
| 10. Help and documentation | F03 and F04 expose institutional help; AI states retain access to official information. | Help routes are visible. IA01 now displays the fictional source and date; comprehension is not yet tested. |

## Review limitations and next steps

- Ask the team to confirm the findings and provisional scores.
- Recheck H-01 and H-02 with the team and during user evaluation; visual corrections are present.
- Repeat the IA11 → R02 → Estado route in the live prototype before demonstrating the updated-record scenario.
- Reinspect the changed frames and record whether each finding is fixed, still open or not applicable.
- Keep the “no participant testing” and “no device testing” limitations explicit until those activities occur.
