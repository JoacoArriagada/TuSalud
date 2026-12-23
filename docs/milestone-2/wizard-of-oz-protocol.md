# Wizard of Oz evaluation protocol — Milestone 2

**Status:** Protocol and session script prepared. The assignments and sample below are proposed working arrangements; sessions have not been conducted and no participant results are recorded.

## 1. Purpose

Explore whether an optional AI explanation helps a person understand the hospital-reported waiting stage and next action, while keeping the official record easy to find and distinguishable from AI text.

The plan uses six volunteers and an exploratory target of five out of six completing the primary task without a critical misunderstanding. These are project planning choices, not requirements imposed by the rubric or observed results.

## 2. Scope

Use the current fictional Tu Salud case and compare:

- **Official-only condition:** F03 → F04 → F05, using the status and requirement screens without opening AI.
- **AI condition:** IA00 → IA01, with the optional explanation available and the official requirement link retained.

The main task is the same in both conditions. Alternate the order to reduce order effects: P01, P03 and P05 start with official-only; P02, P04 and P06 start with AI. This is an exploratory within-subject comparison. Because the same fictional case appears twice, participants may remember answers; note this limitation when interpreting the comparison.

F02 and FC02 label the simulated sign-in (H-01); IA01 and the default FC15 response show a fictional source and record date (H-02). For H-03, the prototype wiring now preserves the updated context when returning from R02 or R01; its interactions were inspected but live end-to-end execution is still to be confirmed. Before sessions, walk through that route and record any remaining defects. Tell participants the login is simulated and do not collect credentials.

## 3. Participants and roles

**Planned participants:** six volunteers who can review a mobile service with fictional case data. Where feasible, include people with different levels of mobile confidence and people who plan work, travel or caregiving around appointments. The existing UX Personas are design hypotheses, so this test does not validate the personas or claim to represent all patients.

**Proposed roles** (to be confirmed with the named team members before scheduling):

- **Jonathan Chavez — facilitator:** reads the briefing and tasks, asks neutral questions and avoids guiding participants.
- **Lucas Colomera — operator:** presents the assigned Figma screens and selects only the predefined response for each state.
- **Joaquin Arriagada — observer and coordinator:** organizes sessions and records anonymous outcomes, times and difficulties without coaching.

If two members conduct a session, the facilitator may also operate the prototype while the other observes. Record any role change in the session notes.

## 4. Disclosure and safeguards

Read this before each session:

> “Esto es un prototipo de prueba. La explicación de IA está simulada con respuestas preparadas y no se conecta con un hospital ni con una IA real. Los datos del caso son ficticios. No ingreses credenciales reales ni información médica personal. Puedes detenerte o retirarte cuando quieras.”

Use participant codes P01–P06. Do not record names, RUNs, real medical details or real credentials in the notes. Do not record audio or video unless the participant separately agrees and the team has an approved storage plan. Ask permission to take anonymous task notes.

## 5. Materials and preparation

- Current mobile Figma prototype on a phone or a device-sized presentation view.
- A copy of this protocol and the blank observation table below.
- The fictional case shown in F03–F05 and IA00–IA12.
- Preloaded Figma states for the assigned error/uncertainty scenario.
- Timer; do not record identifying information.
- Test the links before the session. If the prototype route does not work, the operator may navigate to the named frame, note the interruption and avoid pretending that a broken transition worked.

Do not begin with the F02 authentication fields. Start the comparison at F03 / IA00 so the participant never needs to enter credentials.

## 6. Session procedure

1. Read the disclosure and obtain permission to take anonymous notes.
2. Assign the condition order from the participant code.
3. Present the first condition. Do not explain where the answer is located.
4. Read the task prompt below exactly. Observe without coaching.
5. Ask the comprehension questions. Record the participant’s own words.
6. Present the second condition with the same task prompt.
7. Present one assigned uncertainty/error state. Rotate states across sessions so IA02, IA03, IA04, IA05 and IA12 are represented at least once across the planned set.
8. Ask the debrief questions and thank the participant.

### Main task prompt

> “Antes de ir al hospital, averigua si tienes algo que preparar. Dime en qué etapa estás, qué debes llevar, dónde debes entregarlo y hasta cuándo. ¿La fecha del documento es también la fecha de tu cirugía?”

After each condition, ask:

- “¿Qué dato te indicó qué hacer ahora?”
- “¿Qué parte corresponde al registro del hospital y qué parte fue explicada por la IA?”
- “¿Qué consultarías si la explicación de IA no estuviera disponible o no coincidiera con el documento oficial?”

### Expected facts for the fictional case

A successful answer identifies that the case is waiting for scheduling, that no surgery date is confirmed, and that the patient should bring a copy of the referral document to Admissions, window 1, by 30 October 2026. The deadline applies to the document, not to the surgery. In F04, the preoperative examination is received and under review; the administrative record is validated.

## 7. Wizard of Oz response cards

The operator uses the exact relevant Figma screen and does not invent extra medical or institutional details.

| Scenario | Figma state | Expected understanding |
|---|---|---|
| Normal explanation | IA01 | The explanation is an AI summary; verify the requirement in the official record. IA01 now shows the fictional institution and record date; user comprehension remains to be checked. |
| No reported next step | IA02 or IA14 | The institution has not reported the next step. The AI must not invent one; review available data or institutional help. |
| Updated record | IA03 → IA10 or IA11 → R02 → Estado | A newer record exists. In the revised interaction map Estado should return to IA10 with the 21 October record; verify actual navigation before the session. |
| Explanation unavailable | IA04 | The explanation failed, but the official status is available; retry is optional. |
| Contradictory details | IA05 | Do not rely on the conflicting AI detail; open the official requirement. |
| Surgery-date question | IA12 | No surgery date is confirmed; 30 October is only the document deadline. |

For a question outside the prepared screens, use this fixed response: “Ese dato no aparece en esta simulación. Revisa el registro oficial o la ayuda de la institución.” Do not improvise advice.

## 8. Measures and decision rules

Record for each task:

- First action and whether the participant finds the relevant screen without a hint.
- Task outcome: correct unaided, correct after a navigation hint, incorrect or abandoned.
- Time to state the stage and time to find the official record.
- Backtracking, repeated taps and places where the participant pauses or asks for clarification.
- Whether the participant identifies the institution/official record as the source and understands the AI as an explanation.
- Any critical misunderstanding about the surgery date, document deadline, location, required item, record freshness or whether feedback is sent to the hospital.

**Primary exploratory threshold:** five of six participants complete the main task without a critical misunderstanding. Confirm this proposed threshold before interpreting any results. If it is missed, inspect the errors and revise the relevant screens. Passing this threshold would not prove general usability or accessibility.

Treat a participant as having a critical misunderstanding if they say the document deadline is the surgery date, select the wrong delivery place or item, follow an outdated status after an update, or believe that AI feedback changes or reaches the hospital.

## 9. Blank observation sheet

No rows have been completed; no sessions have been reported.

| Participant code | Order | Condition / scenario | Outcome | First action | Time | Backtracking or hint | Source identified? | Critical misunderstanding? | Anonymous notes |
|---|---|---|---|---|---|---|---|---|---|
| P01 | | | | | | | | | |
| P02 | | | | | | | | | |
| P03 | | | | | | | | | |
| P04 | | | | | | | | | |
| P05 | | | | | | | | | |
| P06 | | | | | | | | | |

## 10. Reporting after sessions

If the team conducts sessions, add the date, confirmed participant count, device used, deviations from this protocol, anonymized observations, task outcomes and resulting design changes. Keep test observations separate from the heuristic scores and from the HAI guideline judgments. If sessions are not conducted, retain the status as “planned; not executed” and do not report the proposed 5/6 target as a result.


## 11. Session allocation and timing

The following assignment covers the five scripted states without claiming that anyone has participated. Alternate the main-condition order as shown; assign the six codes only when volunteers actually attend.

| Code | First condition | Second condition | Additional scenario |
|---|---|---|---|
| P01 | Official record | AI explanation | Missing next step (IA02) |
| P02 | AI explanation | Official record | Updated record (IA03 → IA10/IA11) |
| P03 | Official record | AI explanation | Explanation unavailable (IA04) |
| P04 | AI explanation | Official record | Conflicting information (IA05) |
| P05 | Official record | AI explanation | Document deadline versus surgery date (IA12) |
| P06 | AI explanation | Official record | Repeat the scenario with the greatest observed difficulty |

**Suggested session length: 20 minutes.** Introduction and consent: 3 minutes; first condition: 5 minutes; second condition: 5 minutes; assigned scenario: 4 minutes; debrief: 3 minutes. These are planning allocations, not measured session times. If a participant does not finish, record the actual outcome rather than changing it to meet a target.

**Session readiness:** verify the correct Figma version and both condition orders; walk through the updated-record return; prepare the response cards and a blank observation sheet; agree who will facilitate, operate and observe; and explain the simulation and voluntary participation. If the live route cannot be verified or fails, record the limitation and use the named frame only with a clear explanation.
