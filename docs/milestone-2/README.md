# Tu Salud | Milestone 2

**ICC612 — User Experience Design, 2026/2.** This review draft uses the published Milestone 1 mobile design as its baseline. *Explícame mi espera* is the selected feature for Milestone 2. The repository links to the navigable Figma prototype and the first HAI inspection. Both are ready for team review.

## 1. Milestone 2 deliverables

| Requirement | Published baseline or work in progress | Evidence to finish the deliverable |
|---|---|---|
| Corrected Milestone 1 | The team provided the evaluation feedback and confirmed that it had not yet applied any of the listed corrections. Nine revised mobile screens are available in a Figma review section, with links to their Milestone 1 originals. See Section 1.1. | Integrate and verify the accepted revisions in the Milestone 2 walkthrough. Update the relevant screenshots and PDF in the repository for the submission. |
| One AI feature | *Explícame mi espera* is the selected feature in the primary status flow. The scope, inputs and outputs are defined in Section 2. | The navigable prototype and initial design evidence are linked in Section 2. On-device review is pending. |
| HAI self-audit | An initial HAI inspection covers the 18 guidelines with screen-level evidence. | Prioritize the unresolved findings with the team, refine the screens, and document the re-audit. |
| Error and uncertainty | Four candidate AI errors and their screen responses are drafted below. | Confirm the error costs and demonstrate at least three corresponding screen states. |
| Autonomy contract | Draft action classification below. | Confirm what the AI may do, apply it in the interface and show how the user keeps control. |
| Classical heuristic and accessibility evaluations | The complete Milestone 1 interface set provides the inspection baseline. | Incorporate workshop evidence and inspect the complete current product, including the AI addition. Document findings and fixes with evidence. |
| AI evaluation plan | Draft Wizard of Oz protocol below. | Confirm tasks, participant profiles, oversight, measures and decision criteria. Record the procedure and observations if a session takes place. |
| AI Usage Log | The repository contains the Milestone 1 log. | Declare tools, instructions and assisted artifacts used in Milestone 2. Record at least three reasoned team decisions per assisted artifact, including accepted and corrected material. |
| Presentation and submission | The rubric allocates 10 minutes to the English presentation and 2 minutes to the Spanish pitch. | Prepare the live mobile or web demonstration, disclose any simulation, and include the Figma and GitLab links in the presentation PDF. Provide the repository appendices as PDFs for submission. |

### 1.1 Milestone 1 feedback and correction record

**Source.** Evaluation feedback supplied by the team. The team reported that the listed corrections had not yet been applied. The Figma section *Hito 2 · Correcciones HD* contains editable review versions. They link to the existing destinations for comparison and spot checks. The published Milestone 1 walkthrough still opens the original frames.

| Feedback | Baseline | Correction in the review version and verification |
|---|---|---|
| R4 · Repeated *Inicio* in the sign-in outcomes | UI05 had a single icon-only return. UI06–08 each displayed two buttons labeled *Inicio*: one opened the simulated sign-in and the other returned to the welcome screen. UI09 repeated the same labels. [UI05](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-50) · [UI06](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-45) · [UI09](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-48) | Show *Volver al inicio* in UI05. Use *Reintentar ingreso* and *Volver al inicio* in UI06–08. Use *Volver a ingresar* and *Volver al inicio* after session expiry. The destination of each control was checked in Figma. [UI05](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1767) · [UI06](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1800) · [UI07](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1832) · [UI08](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1863) · [UI09](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1894) |
| R4 · Contact unavailable lacked a clear next action | UI12 displayed an explanation of the missing contact, an unlabeled back arrow, navigation tabs and an explicit *Salir* action. [Original UI12](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-64) | Explain that the institution has yet to provide a contact and that the patient can still view the case and requirements. The prominent *Volver a mi espera* button opens the case status. Retain the available tabs and the sign-out action. [Revised UI12](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1925) |
| R4 · Next action after postponement | The prototype included guidance in both frames, below the date and reason blocks. The guidance began around the bottom edge of the 800-pixel viewport in each case. [Original UI14](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-53) · [Original UI15](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-54) | Put *Qué debes hacer ahora* immediately after the case summary and show it on entry. UI14 retains the institution's instruction to wait for contact. UI15 says that the institution has yet to report a next step and puts the linked *Ayuda* action directly under that message. The summary, confirmed-date information and reason remain accessible. [Revised UI14](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1979) · [Revised UI15](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-2052) |
| R4 · Back control and visual hierarchy in the pending requirement detail | UI25 placed the icon-only back control after *Estado* and *Requisitos*. [Original UI25](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=2-66) | Put the labeled *Volver a requisitos* before both tabs and route it to the requirements list. Use the current typographic hierarchy and consistent spacing on the revised detail and postponement screens. Visually inspect the revised views and check representative icon/text pairs for center alignment. Broader accessibility evaluation remains part of the whole-product inspection. [Revised UI25](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-2125) |
| R3 · AI policy for the low-fidelity wireframes | The team drew the sketches on paper and disclosed that ChatGPT/Codex transferred them to digital low-fidelity wireframes. The evaluation reduced this criterion from 3 to 2 under the Milestone 1 restriction. | Keep that disclosure. If the team replaces the affected low-fidelity wireframes with independently produced versions, preserve the original sketches and document who made the replacement, how it was created and how it relates to the HD design. A replacement has yet to be supplied. |
| C4 · Value Proposition Canvas, personas and benchmark rated *Regular* | The feedback gives a shared rating and recognizes the benchmark's local public-sector comparison in R2. The personas remain based on the course scenario and stated assumptions. | Trace each Canvas job and pain to the relevant value proposition and screen. Keep persona assumptions visible and cite evidence only when it exists. Check the benchmark appendix against the required exploration criteria, annotated captures, idea map and comparison. Record any more specific feedback if the team has it. |
| Milestone 2 presentation | The feedback asks for greater emphasis on the main flow and the evolution of the interfaces. It recognizes the problem framing, interface consistency, scoped solution, benchmark context, AI Usage Log and timekeeping. | Present the main journey first and show a short before/after sequence. Use UI14 and UI25 to explain how visual order affects comprehension and navigation. Use one representative AI error to demonstrate recovery and user control. |

**Verification performed.** The nine review frames were rendered together. Their 26 click destinations were checked in the Figma configuration. UI14 and UI15 place the guidance within the initial mobile viewport. In UI15 the *Ayuda* button is also visible on entry. The review section constitutes design evidence for the corrections. Integrating the review screens into the final Hito 2 walkthrough and testing that walkthrough on-device are separate verification tasks.

[Open the nine Milestone 2 review screens in Figma](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=201-1766)

## 2. Approved AI feature

**Explain my wait (*Explícame mi espera*).** The patient can request a short explanation within *Mi espera quirúrgica*. The explanation rephrases the hospital's reported stage, relevant update text and next action in plain Spanish. The hospital's official status, source, date, requirement states and instructions remain available through the primary flow. The design uses fictional case records for demonstrations and evaluations.

**Journey.** The relevant moments are *Use and preparation*, when the patient reads the hospital's instructions, and *Ongoing support and follow-up*, when the patient reviews a new update. Gesvan needs short, actionable language. Camila needs to distinguish the hospital's instructions from an interpretation when helping the patient, using the case that she is authorized to view. Mario needs details he can rely on before arranging leave or travelling. The personas and journey represent design hypotheses. The current sign-in uses a demo identity, and delegated caregiver access remains a separate dependency.

**Where AI adds value.** Institutional free-text updates may use varying wording. The model is intended to rephrase these updates and combine relevant details into a short explanation. The reported stage, date, requirement state, location and deadlines remain sourced from official fields. Fixed labels and repeatable states such as a pending requirement can be presented with templates. Test the explanation against the existing status view and consider a short template if it provides comparable comprehension with fewer factual errors.

**Inputs and behavior.** Use the current authorized case's official administrative fields and relevant update text. Render the institutional source and update date from the record. If necessary fields are absent, contradictory or superseded, show the appropriate fallback and preserve access to the official status and institutional help. Treat a pending item, a received item and a validated item as distinct states. If the institution explicitly says to keep waiting, preserve that instruction. If the institution has supplied no next step, state that it has supplied none. A date or procedural instruction can appear only when it is explicitly supported by the same case record.

### Prototype states

| Screen | Trigger and visible evidence to design |
|---|---|
| S1 · *Mi espera quirúrgica* | Keep the official summary and *Ver requisitos*. The secondary *Explícame mi espera* button sits after *Ver requisitos*. The visible note says *La IA explica lo que informó tu institución. Puede equivocarse*. |
| S2 · *Explicación con IA* | The explanation includes *Fuente: Centro Hospitalario Demo*, the institution’s update date, *Ver requisito oficial* and *Volver al estado oficial*. For the pending referral example, the summary can repeat the requirement and the existing official instructions to hand in a copy in person at *Admisión · ventanilla 1*. |
| S3 · *Información insuficiente* | For a missing or contradictory institutional instruction, state what cannot be clarified, for example *La institución aún no informa el próximo paso*. The missing-data scenario offers *Ver estado oficial* and *Ayuda de la institución*. A separate conflicting-data screen is pending. |
| S4 · *La información se actualizó* | The simulation shows the date of the earlier explanation and the date of the new institutional record, then offers *Revisar estado actualizado*. The user requests a new explanation from the updated status. |
| S5 · *La explicación no está disponible* | If generation fails, offer *Ver estado oficial* and *Reintentar*. Keep the user on the same case so they can continue without repeating sign-in or reopening it, provided the session is still valid. |

### Interactive mobile prototype

- [Main Milestone 2 flow](https://www.figma.com/proto/TsHsKfWw82yhAjKT8TtK6a?node-id=205-2041) — simulated ClaveÚnica sign-in → *Mi espera quirúrgica* → *Explícame mi espera* → official requirement.
- [Missing next step](https://www.figma.com/proto/TsHsKfWw82yhAjKT8TtK6a?node-id=205-2225) · [Case updated](https://www.figma.com/proto/TsHsKfWw82yhAjKT8TtK6a?node-id=205-2236) · [Explanation unavailable](https://www.figma.com/proto/TsHsKfWw82yhAjKT8TtK6a?node-id=205-2247) — direct simulation starts for controlled inspection.
- [Editable Figma screens](https://www.figma.com/design/TsHsKfWw82yhAjKT8TtK6a?node-id=205-2040) · [HAI baseline self-audit](hai-self-audit.md) · [AI Usage Log for Milestone 2](ai-usage-log.md).

The prototype uses scripted outputs and fictional case data. The primary route includes the revised mobile pending requirement. The start screen links to the revised sign-in help, and canceling sign-in links to the revised canceled state. Remaining HD corrections can be inspected in the review section linked above. The seeded main case and the fictional update are prototype scenarios. Verification on a physical device and any participant sessions remain pending.

## 3. Candidate error and uncertainty matrix

Costs are design estimates for prioritization. Evidence of actual user impact will come from evaluation.

| Error | User cost and priority | Designed response and evidence target | HAI links |
|---|---|---|---|
| E1 · Unsupported scheduling claim | High. A fabricated date or appointment could lead to an unnecessary trip or arrangements for leave. | S1 and S2 display the official stage. Suppress an unsupported date and show the reported absence of a confirmed date, or S3 if the source is inconsistent. | G2, G4, G10, G11 |
| E2 · Requirement state or instruction changed in the explanation | High. Treating *Recibido* as *Validado*, or changing what to bring or where, may delay preparation or cause an unnecessary trip. | S2 reads status and administrative details from official fields and links to the official requirement. Use S3 if the instructions cannot be reconciled with those fields. | G4, G9, G10, G11 |
| E3 · Previous explanation still displayed after an update | High. The patient may act on an instruction that the hospital changed. | S4 shows the date of the earlier explanation and the newer record date, then leads to the updated status. The patient chooses whether to request a new explanation. | G9, G11, G14 |
| E4 · Explanation unavailable or difficult to understand | Medium. The patient may need more time or assistance to identify what the hospital asks. | S5 preserves the official route. S2 offers *Ver requisito oficial* and *Volver al estado oficial*. Consider per-result feedback if the team defines how it would be used. | G5, G6, G8, G9, G15, G16, G17 |

### Proposed autonomy contract

| Level | Behavior and rationale |
|---|---|
| Does on its own | Check whether the source is usable and label the explanation with the official date and source. These display actions are reversible and help expose uncertainty. |
| Does and notifies | If the source changes while a result is open, warn that the explanation belongs to an earlier update. Preserve user control over when to reopen the official status or request another explanation. |
| Asks permission | Generate or refresh an explanation when the user chooses *Explícame mi espera*. Any future feedback sharing would require an explicit action and a clear description of its effect. |
| Never does | Confirm or predict dates, update official records, mark a requirement validated, submit documents, contact the hospital, or give medical advice. Errors in those actions could affect preparation, travel or care, while the patient has limited control over reversing the outcome. |

## 4. HAI inspection criteria

Judgments follow an adaptation of the procedure in Amershi et al. (2019), which rated each example on a 5-point semantic differential. We use a categorical judgment per guideline (Meets, Partial, Does not meet, Not applicable), oriented to design decisions. Every Partial specifies what is met and what is not, and every Not applicable explains why the guideline is irrelevant to the audited feature.

**Scope.** The optional explanation of the current surgical waiting status and next action, including its entry point, result, official source or requirement links, uncertainty, stale information and generation failure. The table records inspection targets for S1–S5. The [HAI baseline self-audit](hai-self-audit.md) links initial judgments to the current prototype. Re-audit the affected guidelines following design revisions.

**Dependency on the HD corrections.** The review versions of UI12, UI14 and UI15 provide candidate reference patterns for return paths and missing information. Verify their equivalents in the AI flow before judging G8, G9 and G10. Preserve the distinction between an instruction to wait and an institution that has yet to report an instruction.

| Guideline | Screen / flow | Evidence to inspect and applicability to confirm | Linked error or user cost | Design change and re-audit target |
|---|---|---|---|---|
| G1 · Make clear what the system can do | S1 | Before opening, look for the name, scope and distinction between the explanation and the official case. | Wrong expectations | Make the scope visible alongside the entry button. |
| G2 · Make clear how well the system can do what it can do | S1, S2, S3 | Look for an explicit limitation and uncertainty messages specific to absent or conflicting data. | E1 | Verify the wording before the first request and in the fallback. |
| G3 · Time services based on context | S1, invocation | Candidate Not applicable for proactive timing if the feature is entirely user-invoked and never interrupts the primary flow. Revisit if an automatic suggestion or interruption is added. | Interruption | Test whether the panel opens only after the patient requests it. |
| G4 · Show contextually relevant information | S2, S3 | Match the explanation to this case, its current stage and its actionable administrative details. | E1, E2 | Compare against the official fields in each scenario. |
| G5 · Match relevant social norms | S1–S5 | Inspect respectful, plain Chilean Spanish in the entry, explanation and fallback messages. | E4 | Revise institutional jargon or language that treats the patient as responsible for missing data. |
| G6 · Mitigate social biases | S2, S3 | Compare outputs for fictional users with identical administrative situations. Check that the explanation avoids assumptions about age, kinship, literacy or access. | E4 | Add paired cases and inspect differences in clarity or recommended action. |
| G7 · Support efficient invocation | S1 | Check whether one labeled control is available where the user sees the next action. | Discoverability | Verify navigation from the button and accessibility of its label. |
| G8 · Support efficient dismissal | S2–S5 | Check closing and returning to the official status without losing the case or the place in the primary flow. | E4 | Verify the close and back routes on each affected state. |
| G9 · Support efficient correction | S2–S5 | Check how a patient recovers from a misleading summary, gets the official detail, and flags a misleading result if a control exists. | E2, E3, E4 | Verify source access, recovery controls and handling of the affected result. |
| G10 · Scope services when in doubt | S3 | Inspect separate responses for missing and conflicting data. Verify that an unknown next step stays unknown. | E1, E2 | Trigger both cases in the demonstration and inspect the official alternatives. |
| G11 · Make clear why the system did what it did | S2, S4 | Look for the institutional date and source, plus a path to the specific field or update behind the action. A generic source label is limited evidence. | E1, E2, E3 | Verify that the user can trace a summary claim to the underlying record. |
| G12 · Remember recent interactions | S1–S5 | Candidate Not applicable to AI memory if each request is independent and there are no follow-up turns. Keeping the case open when closing a panel is ordinary navigation. | Repeated effort | Revisit if the feature adds follow-up questions or revision requests. |
| G13 · Learn from user behavior | S1–S5 | Candidate Not applicable if the feature has no user profiling, behavior-based personalization or learning from individual use. | Unexpected personalization | Confirm the behavior contract. Revisit if feedback changes future results for that user. |
| G14 · Update and adapt cautiously | S2 → S4 | Verify that a newer hospital update is distinguished from the earlier explanation and does not silently replace it. Confirm independently whether model releases alter behavior during use. | E3 | Run the change scenario and record the visible transition and refresh control. |
| G15 · Encourage granular feedback | S2 | Check whether feedback can be attached to the specific result. Determine where it goes and whether its benefit warrants the extra interaction. | E4 | Add a result-level control or document the decision to leave it out and the unresolved limitation. |
| G16 · Convey the consequences of user actions | S2 feedback, if added | Inspect the visible explanation of how a feedback or correction action affects later behavior. Candidate Not applicable if no interaction has such an effect and no feedback is captured. | E4 | Reassess once the feedback design is decided and verify that the interface makes accurate claims. |
| G17 · Provide global controls | S1 and any AI preference | Verify access to the full official flow without invoking AI and check whether a persistent AI preference is justified. | E4 | Inspect the official route from every AI state and record what global controls the final design actually provides. |
| G18 · Notify users about changes | Entry to the feature after a capability change | Inspect a capability-change notice if the design contemplates continuing use across releases. A patient case update is separate from a change to what the AI can do. | Misaligned expectations | Define and demonstrate the release-notice state, or document why capability updates are outside the audited design. |

For each revision, record the guideline, initial judgment, exact affected screen and control, linked error and cost, revision and final judgment with evidence. Retain remaining partial and unmet judgments with a reason.

## 5. Draft evaluation plan

Compare the official status view with and without the optional explanation. Use two comparable fictional scripts and alternate which version is shown first. Cover people with limited mobile experience, patients planning around work or travel, and people who help a patient coordinate the process where feasible. The team can simulate the model with predefined data and Wizard of Oz responses. Explain the simulation during the classroom demonstration and to participants in the study briefing.

Ask participants to identify the current stage and whether there is a confirmed date, explain what to bring and where, distinguish *Recibido* from *Validado*, and recover when the explanation is uncertain or unavailable. Record whether each answer matches the source, whether participants find the official record without help, whether they treat the AI text as official, the time to find the next step and the critical misunderstandings. A critical misunderstanding about a date, delivery location or required action triggers a design review even if the experience is quicker. Record the sample and limits of any completed evaluation.

## 6. Team decisions to confirm

- The prototype findings to prioritize for redesign and the evidence to retain for the re-audit.
- Any comments that explain the individual *Regular* ratings for the Canvas, personas or benchmark, and the location of workshop reports on Nielsen heuristics and accessibility.
- Which states the team will demonstrate and which evidence is suitable for a before/after HAI comparison.

**AI assistance to record.** ChatGPT/Codex assisted with reading the rubric, identifying repository evidence, drafting this working document, proposing candidate AI states and errors, and creating and checking the nine HD review frames in Figma. Record the team's decisions about which designs to accept or correct, with reasoning for each assisted artifact.

## Project sources

- [Tu Salud README at the reviewed GitLab commit](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design/-/blob/dc1c4ff4/README.md)
- [Milestone 1 AI Usage Log](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design/-/blob/main/docs/AI_USAGE_LOG.md)
- [Customer Journey Map](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design/-/blob/main/docs/Customer_Journey.png)
- [Milestone 1 mobile status screen](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design/-/blob/main/docs/surface/screenshots/CU02-Movil-Estado.jpg)
- ICC612 project rubric, pp. 4–5, and HAI self-audit guide, pp. 2–5 and 8–9.
- [Amershi et al. (2019), Guidelines for Human–AI Interaction](https://doi.org/10.1145/3290605.3300233)
