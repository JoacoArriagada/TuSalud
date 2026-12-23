# Tu Salud | Milestone 2

**ICC612 — User Experience Design, 2026/2.** The current Figma file contains the Hito 2 main flow, revised mobile screens, and the *Explícame mi espera* simulation. This working document links to the current design, its initial HAI inspection, and the [participant feedback reported by the team](usability-participant-feedback.md).

## 1. Milestone 2 deliverables

| Requirement | Published baseline or work in progress | Evidence to finish the deliverable |
|---|---|---|
| Corrected Milestone 1 | The new Figma file contains the main flow and revised access, contact, postponement, and requirement-detail screens described in Section 1.1. | The repository's high-fidelity PDF and ten screenshot files (five main-flow and five complementary screens) have been refreshed from the new Figma. Review on a physical device remains pending. |
| One AI feature | *Explícame mi espera* is the selected feature in the primary status flow. The scope, inputs and outputs are defined in Section 2. | The navigable prototype and initial design evidence are linked in Section 2. On-device review is pending. |
| HAI self-audit | The Figma prototype has a screen-level assessment of all 18 HAI guidelines in [hai-self-audit.md](hai-self-audit.md). The user reported team approval of this audit and the Figma changes on 23 December 2026. | Verify the revised updated-record return path live and test the remaining design questions with users. |
| Error and uncertainty | Four scripted uncertainty and error states (IA02–IA05) and a separate date-ambiguity check (IA12) are mapped below. Impact levels are design estimates. | Demonstrate at least three states and validate the estimated costs through evaluation. |
| Autonomy contract | The levels below map the current on-demand explanation, record-update notice, local feedback flow, and prohibited actions to Figma evidence. | Confirm the boundaries with the team; the current prototype is a simulation and has no live AI or data connection. |
| Classical heuristic and accessibility evaluations | Preliminary AI-assisted reviews are in [heuristic-evaluation.md](heuristic-evaluation.md) and [accessibility-evaluation.md](accessibility-evaluation.md), with three annotated captures. | Team validation, prototype corrections, contrast measurement, assistive-technology and device checks, and re-audit remain pending. |
| AI evaluation plan | A planned [Wizard of Oz protocol](wizard-of-oz-protocol.md) specifies six proposed participants, a 5/6 exploratory target, a session allocation, and proposed team roles. | Confirm the participant plan and team roles. Conduct sessions only after deciding how to handle the open prototype findings; report anonymized observations if sessions take place. |
| AI Usage Log | The [Milestone 2 log](ai-usage-log.md) records assisted artifacts and design decisions. The user reported that the team approved the log on 23 December 2026. | Keep the decision trace current as the work changes; record additional team decisions only when supplied. |
| Presentation and submission | [Final English presentation PDF (12 slides)](presentacion-hito-2.pdf), [Spanish pitch PDF (4 slides)](pitch-hito-2.pdf), [Canva presentation](https://www.canva.com/design/DAHegDWR7aM/edit), [Canva pitch](https://www.canva.com/design/DAHegIHrUA4/edit), and [timed run-of-show](presentation-and-pitch.md). | Both Canva exports were checked for page count, legibility and links. Rehearse within the time limits and verify the current Figma interactions live before presenting. |

### 1.1 Milestone 1 feedback and correction record

**Source.** Evaluation feedback supplied by the team. The team reported that the listed corrections had not yet been applied at that point. The current Figma file now presents the main flow and the revised states on its *Flujo principal*, *Consultas y ayuda*, and *Situaciones adversas* pages. Original Hito 1 links below remain as historical comparison; current links point to the new file.

| Feedback | Baseline | Correction in the review version and verification |
|---|---|---|
| R4 · Repeated *Inicio* in the sign-in outcomes | UI05 had a single icon-only return. UI06–08 each displayed two buttons labeled *Inicio*: one opened the simulated sign-in and the other returned to the welcome screen. UI09 repeated the same labels. [UI05](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-50) · [UI06](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-45) · [UI09](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-48) | The current sign-in screen uses *Autenticar* and a labeled *Volver*. UI06–08 distinguish *Reintentar ingreso* from *Volver al inicio*; UI09 offers *Volver a ingresar*. [F02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=5-3) · [UI06](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1081) · [UI07](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1100) · [UI08](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1118) · [UI09](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1141) |
| R4 · Contact unavailable lacked a clear next action | UI12 displayed an explanation of the missing contact, an unlabeled back arrow, navigation tabs and an explicit *Salir* action. [Original UI12](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-64) | The current UI12 explains that no contact channel is available and offers *Volver a mi espera* or *Ver requisitos*. [UI12 (current Figma)](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1254) |
| R4 · Next action after postponement | The prototype included guidance in both frames, below the date and reason blocks. The guidance began around the bottom edge of the 800-pixel viewport in each case. [Original UI14](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-53) · [Original UI15](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-54) | UI14 now tells the patient to wait for the institution to contact them. UI15 says that the next step has not been reported and offers *Consultar ayuda*. [UI14 (current Figma)](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1271) · [UI15 (current Figma)](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-1294) |
| R4 · Back control and visual hierarchy in the pending requirement detail | UI25 placed the icon-only back control after *Estado* and *Requisitos*. [Original UI25](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-66) | The current F05 puts *Volver a requisitos* above the tabs and provides the document submission location and deadline. [F05 (current Figma)](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=5-6) |
| R3 · AI policy for the low-fidelity wireframes | The team drew the sketches on paper and disclosed that ChatGPT/Codex transferred them to digital low-fidelity wireframes. The evaluation reduced this criterion from 3 to 2 under the Milestone 1 restriction. | Keep that disclosure. If the team replaces the affected low-fidelity wireframes with independently produced versions, preserve the original sketches and document who made the replacement, how it was created and how it relates to the HD design. A replacement has yet to be supplied. |
| C4 · Value Proposition Canvas, personas and benchmark rated *Regular* | The feedback gives a shared rating and recognizes the benchmark's local public-sector comparison in R2. The personas remain based on the course scenario and stated assumptions. | Trace each Canvas job and pain to the relevant value proposition and screen. Keep persona assumptions visible and cite evidence only when it exists. Check the benchmark appendix against the required exploration criteria, annotated captures, idea map and comparison. Record any more specific feedback if the team has it. |
| Milestone 2 presentation | The feedback asks for greater emphasis on the main flow and the evolution of the interfaces. It recognizes the problem framing, interface consistency, scoped solution, benchmark context, AI Usage Log and timekeeping. | Present the main journey first and show a short before/after sequence. Use UI14 and UI25 to explain how visual order affects comprehension and navigation. Use one representative AI error to demonstrate recovery and user control. |

**Evidence in the current repository.** The current Figma includes the corrected five-screen main route, revised interruption and postponement states, and the AI-assisted flow. The [high-fidelity annex](../surface/hi-fi-interfaces.pdf) now contains 10 screens: F01–F05 from *Flujo principal*, plus E02 (history), E03 (stage meaning), H01 (institutional help), R03 (received requirement), and E04 (waiting without tasks). They span three pages, with four captures on each of the first two and two on the last. The [interface-evolution appendix](../interface-evolution.pdf) includes the Hito 2 correction map. Figma paths were reviewed. The team also reported exploratory participant feedback, documented [here](usability-participant-feedback.md); the devices and exact flows used have not yet been specified.

[Open the current Tu Salud Figma design](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=0-1)

## 2. Approved AI feature

**Explain my wait (*Explícame mi espera*).** The patient can request a short explanation within *Mi espera quirúrgica*. The explanation rephrases the hospital's reported stage, relevant update text and next action in plain Spanish. The hospital's official status, source, date, requirement states and instructions remain available through the primary flow. The design uses fictional case records for demonstrations and evaluations.

**Journey.** The relevant moments are *Use and preparation*, when the patient reads the hospital's instructions, and *Ongoing support and follow-up*, when the patient reviews a new update. Gesvan needs short, actionable language. Camila needs to distinguish the hospital's instructions from an interpretation when helping the patient, using the case that she is authorized to view. Mario needs details he can rely on before arranging leave or travelling. The personas and journey represent design hypotheses. The current sign-in uses a demo identity, and delegated caregiver access remains a separate dependency.

**Where AI adds value.** Institutional free-text updates may use varying wording. The model is intended to rephrase these updates and combine relevant details into a short explanation. The reported stage, date, requirement state, location and deadlines remain sourced from official fields. Fixed labels and repeatable states such as a pending requirement can be presented with templates. Test the explanation against the existing status view and consider a short template if it provides comparable comprehension with fewer factual errors.

**Inputs and behavior.** Use the current authorized case's official administrative fields and relevant update text. Render the institutional source and update date from the record. If necessary fields are absent, contradictory or superseded, show the appropriate fallback and preserve access to the official status and institutional help. Treat a pending item, a received item and a validated item as distinct states. If the institution explicitly says to keep waiting, preserve that instruction. If the institution has supplied no next step, state that it has supplied none. A date or procedural instruction can appear only when it is explicitly supported by the same case record.

### Current prototype states

| Screen | Evidence in the current Figma prototype |
|---|---|
| [IA00](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-352) · *Mi espera con asistencia* | Shows the official case and next action, with an optional *Explícame mi espera* control. |
| [IA01](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-441) · *Explicación* | Labels the result as AI, warns that AI may be wrong, and links to the official requirement. The rendered frame now shows the fictional institution and record date (H-02 corrected in the inspected design). |
| [IA06](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-484)–[IA12](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-554) · guided questions | Provides questions about missing requirements, status meaning, and surgery date; IA12 separates the document deadline from an unconfirmed surgery date. |
| [IA02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-577) and [IA14](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1056) · *missing information* | Keep an unreported next step unknown and direct the person to the available record or institutional help. |
| [IA03](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-603) → [IA10](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-681) / [IA11](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-708) · *record updated* | Show the earlier explanation date, the newer record date, and routes to the updated status and explanation. The official-referral return now branches according to the updated-record context; verify it live. |
| [IA04](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-629) · *explanation unavailable* | Keeps the official case available and offers a retry. |
| [IA05](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-655) · *contradictory data* | Hides the conflicting explanation and opens the official referral detail. |
| [IA09](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1006) → [IA13](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1028) / [IA15](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1042) · *report a problem* | Distinguishes incorrect data from unclear wording. The prototype states that feedback is local and will not be sent to the hospital. |

### Interactive mobile prototype

- [Main Milestone 2 flow](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=5-2) — simulated ClaveÚnica sign-in → *Mi espera quirúrgica* → requirements and the pending referral detail.
- [Missing information](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-577) · [Case updated](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-603) · [Explanation unavailable](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-629) · [Contradictory data](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-655) · [Report a problem](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-1006).
- [Editable Figma design](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=1-4) · [AI-flow prototype](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-352) · [Current HAI self-audit](hai-self-audit.md) · [AI Usage Log for Milestone 2](ai-usage-log.md) · [High-fidelity PDF](../surface/hi-fi-interfaces.pdf) · [Interface evolution PDF](../interface-evolution.pdf).

The prototype uses scripted outputs and fictional case data; it has no live model or hospital connection. The primary route shows the revised requirement detail. The AI simulation is on *Funcionalidad con IA*. The updated HAI audit and matrices map directly to its current frames. The updated-record return was changed in the interaction map; a live walkthrough and verification on a physical device remain pending. The team reported exploratory participant feedback and a brief demonstration of the AI feature; its relationship to the planned AI protocol has not been established.

## 3. Error and uncertainty matrix

Costs and priorities below are design estimates. The team has not yet measured user impact. Four scripted AI error or uncertainty states are in the current Figma; the fifth row records a foreseeable date misunderstanding.

| ID / risk | User cost and priority | Current prototype response and evidence | HAI |
|---|---|---|---|
| E1 · Missing institutional next step | High. A patient could travel or prepare the wrong item if the interface invents an instruction. | [IA02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-577) says information is insufficient and offers the available record or institutional help. [IA14](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1056) says the institution has not reported a next step. | G1, G2, G10, G11 |
| E2 · Earlier explanation after a case update | High. The patient could follow an outdated instruction or miss a new update. | [IA03](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-603) distinguishes the 20 October explanation from the 21 October record. [IA10](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-681) and [IA11](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-708) show the updated status and explanation. The former stale return through [R02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-804) has been changed in the interaction map; verify it live before demonstration. | G8, G11, G12 |
| E3 · Explanation unavailable | Medium. The patient may think the case record is also unavailable or repeat the task unnecessarily. | [IA04](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-629) says the explanation failed, keeps the official status available, and offers a retry. | G2, G8, G9 |
| E4 · Conflicting delivery location or instruction | High. The patient could go to the wrong service point. | [IA05](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-655) withholds the conflicting explanation and links to the official [R02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-804) referral detail. The conflict detection is simulated. | G2, G9, G10, G11 |
| U1 · Document deadline mistaken for surgery date | Medium. The patient could plan around a date that applies only to a document. | [IA12](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-554) says that surgery has no confirmed date and that 30 October is the referral-document deadline; [R02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-804) shows the official requirement. | G4, G10, G11 |

## 4. Autonomy contract

| Level | Contract in the current design | Evidence and boundary |
|---|---|---|
| Does on its own, after the user invokes it | Rephrase only administrative fields for the selected fictional case. The intended behavior is to show institution and record date and never fill missing values with a guess. | IA00 opens the feature. IA01 warns, displays the fictional institution and date, and links to R02. The default FC15 response also displays them. Missing data is handled in IA02. |
| Does and notifies, within the update scenario | When the update scenario is opened, explain that the previous response used the 20 October record and that a 21 October record is available. Offer the updated status and explanation. No push notification or background monitoring is implemented. | [IA03](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-603), [IA10](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-681), and [IA11](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-708). The return path through the official requirement must retain the newer case context. |
| Asks permission | The user chooses whether to request an explanation and may choose a suggested question. Feedback choices remain local in this simulation. Any future transmission of feedback would require a separate, explicit confirmation and explanation of its effect. | [IA00](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-352), [IA06](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-484), [IA09](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1006), [IA13](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1028), and [IA15](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1042). The feedback screens state that comments are not sent to the hospital. |
| Never does | Predict or assign a surgery date; change the hospital record; validate a requirement; upload a document; book an appointment; contact the institution; or make clinical recommendations. | The AI flow links back to the official case and requirement. No such action or real service connection exists in the prototype. |

The displayed responses are scripted Wizard of Oz states, not generated by a live model. All case details are fictional.

## 5. HAI inspection and re-audit priorities

The [current HAI self-audit](hai-self-audit.md) contains a preliminary judgment for each of the 18 guidelines and links to the new Figma frames. The main re-audit items are:

| Focus | Current evidence | Next review |
|---|---|---|
| Missing versus conflicting data | [IA02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-577), [IA14](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1056), [IA05](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-655) | Confirm that users distinguish “no next step reported” from contradictory information and find the official route. |
| Record freshness and context | [IA03](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-603), [IA10](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-681), [IA11](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-708), [R02](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-804) | The return controls are configured to preserve the updated context; repeat the full update walkthrough live. |
| Source, date, and user control | [IA01](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-441), [IA12](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-554), [IA09](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1006), [IA13](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-1028) | Test whether users can identify the institution's source, distinguish document and surgery dates, and understand that feedback is not sent. |
| Comprehension and accessibility | [IA00](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-352), [IA01](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-441), [IA04](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=7-629) | Review on device with target users, screen sizes, enlarged text, and assistive technology. See the [reported participant feedback](usability-participant-feedback.md) for the text-size observation. |

For each design change, retain the affected screen/control, linked error and estimated cost, decision, and revised HAI judgment. Completion of the planned AI-specific user evaluation has not been established.

## 6. AI evaluation plan

The [Wizard of Oz protocol](wizard-of-oz-protocol.md) defines the comparison, participant target, scripted responses, observation measures and blank record sheet. It compares the official-only route with the optional AI explanation and alternates the order. The current Figma page proposes six participants and a 5-of-6 exploratory success target; the team must confirm both before recruiting. The team reported exploratory feedback from five participants and a brief demonstration of how the AI feature would work. It has not confirmed a comparison with and without the explanation or that the sessions followed this protocol.

## 7. Team decisions to confirm

- Confirm the error priorities and the return-path issue in E2 before the live demonstration.
- Agree whether the feedback flow should remain local or whether a future service would collect and resolve reports.
- Apply the team-reviewed HAI judgments and update them when the design changes, especially partial findings and the reasons for Not applicable.
- Decide which screens and tasks the team will use in the HAI and Wizard of Oz demonstration.
- Review H-01 and H-02 corrections, verify the revised H-03 route, and assess accessibility limits before the live demonstration or any participant session.
- Confirm the proposed six-participant target, the 5/6 exploratory success criterion, and the facilitator/operator and observer.

**Design inspection.** The user reports team approval of the Figma changes, HAI audit, and AI Usage Log. The stale-record correction awaits a live walkthrough and completion of the planned AI-specific participant evaluation has not been established. Assistance and design decisions are documented in the [AI Usage Log](ai-usage-log.md).

## Project sources

- [Current Tu Salud Figma design](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=0-1)
- [AI-assisted prototype flow](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-352)
- [Current HAI self-audit](hai-self-audit.md)
- [Milestone 2 AI Usage Log](ai-usage-log.md)
- [Milestone 1 AI Usage Log](../AI_USAGE_LOG.md)
- ICC612 project rubric, pp. 4–5, and HAI self-audit guide, pp. 2–5 and 8–9.
- [Amershi et al. (2019), Guidelines for Human–AI Interaction](https://doi.org/10.1145/3290605.3300233)


## 8. Reinspection · 23 December 2026

F02 and FC02 now label the simulated sign-in. IA01 and the default FC15 answer display a fictional source and record date. These are visual corrections for H-01 and H-02, approved by the team according to the user and with no confirmation yet that these specific corrections were reviewed by participants. H-03 was revised: the R02/R01 Estado controls now branch based on the updated-record context; live execution remains to be checked. [Reinspection evidence](heuristic-evaluation.md#findings) · [AI Usage Log](ai-usage-log.md).
