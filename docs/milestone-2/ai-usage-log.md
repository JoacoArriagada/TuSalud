# Tu Salud | AI Usage Log · Milestone 2

ChatGPT/Codex assisted with checking the course requirements, converting instructor feedback into design changes, authoring the Figma review prototype, and preparing and updating the HAI inspection. The AI shown in the product prototype uses scripted outputs. This log describes AI assistance in producing the project artifacts.

## Course policy and scope of assistance

The course rubric, page 1, generally permits generative AI with disclosure and a reasoned decision trace. For Milestone 1 it limits assistance to iteration of high-fidelity interfaces; using AI to transfer the team's sketches to digital low-fidelity wireframes is disclosed in the [Milestone 1 log](../AI_USAGE_LOG.md) and was noted in the instructor's evaluation. Milestone 2 also makes AI an object of design. The rubric does not provide a separate, explicit authorization or prohibition for AI assistance on each Milestone 2 audit or evaluation artifact; the uses below are disclosed as they occurred, subject to any additional instructor instructions. Disclosure alone does not establish compliance or replace the team's own review.

| Assisted artifact | Instruction and decisions |
|---|---|
| HD corrections | Use the instructor feedback and the existing design system. Distinguish retry from return to welcome because the original controls had different destinations. Move postponement guidance into the opening viewport because the original messages were below the visible area. Keep the missing-contact explanation and give the patient a route to their case instead of adding an unverified contact. |
| AI prototype | Build the approved optional explanation for the current case. Keep *Ver requisitos* as the primary action because official instructions should stay easy to access. Label the explanation and connect it to the official requirement and record date because patients may act on those details. Provide distinct missing-information, update and failure states because each calls for a different recovery action. |
| HAI baseline | Evaluate the 18 guidelines against observable prototype elements. Record provisional findings based on rendered screens and verified links. Identify what remains incomplete in each partial judgment. Prioritize conflicting administrative information and stale context because their consequences include acting on the wrong instructions. |
| Updated HAI, error matrix and autonomy contract | Compare the new Figma frames IA00–IA15 and official requirement R02 with the 18 HAI guidelines. Map four scripted error states (missing information, stale record, unavailable explanation, and contradiction), plus the date-clarification risk, to visible recovery controls. Describe the on-demand, update, feedback, and prohibited-action boundaries. Keep costs as estimates, flag the stale-record return path, and state that user/device validation is pending. Device and participant review remain pending. |
| Task 4 · classical heuristics, accessibility and Wizard of Oz | ChatGPT/Codex inspected the rendered Figma frames and targeted interaction routes, drafted a preliminary Nielsen review, recorded three evidence-linked findings, summarized the existing layout samples, and expanded the test protocol. These are design-review outputs only. Team confirmation and device/participant validation remain pending; no participant sessions or accessibility certification are claimed. |

Approval recorded: the user confirmed *Explícame mi espera* as the feature for Milestone 2. On 23 December 2026, the user reported that the team had reviewed and approved the Figma corrections, the HAI self-audit, and this AI Usage Log. Individual comments and the participants in that review were not provided.


## Reinspection and corrections · 23 December 2026

**Reinspection.** The same assistance declared above produced the following changes at the user's request. Team approval of the Figma corrections, HAI self-audit, and this log was reported by the user; user testing remains pending.

| Assisted artifact | Instruction, observed result and rationale |
|---|---|
| Simulated access · F02 and FC02 | Add “Simulación · No uses datos reales” to both access screens. The ClaveÚnica-like form was otherwise easy to mistake for a real login; preserving the existing layout keeps the route recognizable. [F02 capture](evidence/2026-12-23-F02-simulated-signin.png) · [FC02 capture](evidence/2026-12-23-FC02-simulated-signin.png). |
| AI explanation · IA01 | Add the fictional “Centro Hospitalario Demo” and “Registro del 20 oct 2026” to the explanation card. Keep the official requirement link so the patient can verify the information. [IA01 capture](evidence/2026-12-23-IA01-source-date.png). |
| Full flow · FC15 | Restore the same fictional source and record date to the default “¿Qué me falta?” answer, matching the other answer states. This helps users identify the basis of the displayed response. [FC15 capture](evidence/2026-12-23-FC15-source-date.png). |
| HAI and heuristic reinspection | Mark H-01 and H-02 as corrected in the inspected design, retain the earlier annotated images as historical evidence, and leave G11/G12 partial and H-03 open because the shared official requirement still returns to the earlier record. No user or device outcome is inferred from a screenshot. |
| Accessibility and evaluation plan | Add a note describing the visual reinspection, retain unmeasured contrast and assistive-technology checks as pending, and update the Wizard of Oz protocol without inventing sessions or results. |

**Decision status.** The user reported team approval of the Figma corrections, HAI self-audit, and AI Usage Log. This approval does not establish participant results. H-03 was subsequently revised as described below and awaits a live walkthrough. The earlier restriction on AI-assisted low-fidelity work remains disclosed in the Milestone 1 log.


## Updated-record navigation and evaluation plan · 23 December 2026

ChatGPT/Codex revised the prototype at the user's request. The official-record link from IA10/IA11 stores the updated context; Estado on R02/R01 selects the updated or original status according to that context; sign-out and the original IA00 state reset it. IA10 labels the 21 October demo record. This avoids silently returning to the older status while preserving the original scenario. The saved interaction map and screenshot were inspected; the live end-to-end walkthrough remains pending. The Wizard of Oz plan now has a balanced condition order, scenario allocation, timing, and proposed team roles; no session or team assignment is claimed to have occurred.
