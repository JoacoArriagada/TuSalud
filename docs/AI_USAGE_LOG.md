# AI Usage Log — Tu Salud · Milestone 1

## 1. Tools and assisted artifacts

Before the mobile high-fidelity (HD) stage, the project had the team’s original paper sketches, digital low-fidelity wireframes, and a requirements document. The [interface evolution appendix](interface-evolution.pdf) shows the progression from paper to low-fidelity wireframes and HD screens. The AI-assisted transfer of the paper sketches to digital wireframes is recorded in Section 2.

For the HD stage, the team used **ChatGPT/Codex** in Figma. The brief asked for editable screens and connections between the simulated flows, based on the project requirements. During review, the team requested shorter messages and more visual cues to reduce information overload. Sections 3 and 4 show the resulting changes, including illustrations and navigation icons paired with text. The record identifies the HD brief and the subsequent changes. Authorship of the first editable HD version is still to be confirmed.

## 2. Instructions used

### General wireframe prompt

The following is an English translation of the instruction to create wireframes on an empty page in the existing Tu Salud Figma file.

> Develop a design in the TuSalud Figma file. It has several pages with components and one empty page. Use the empty page to design wireframes based on the project requirements. You can refer to the examples and sketch images to see how some screens might look. Go ahead.

The team used **ChatGPT/Codex** to transfer its paper sketches into low-fidelity wireframes in Figma, using the existing components and examples as references.

### Detailed prompt for the HD prototype

A team member provided a separate instruction based on the project requirements. It asked ChatGPT/Codex to build an editable, navigable prototype in Figma covering simulated ClaveÚnica sign-in (CU-01), surgical waiting status and institutional help (CU-02), and surgical requirements (CU-03). It called for plain Spanish, fictional data, reusable components, and scenarios showing success, unavailable information, and errors. For the status flow, it specified a visible next step, access to recorded changes, and separate scenarios for a required action, an instruction to keep waiting, and an unavailable next step.

## 3. Decision trace

The decisions below document what the team requested, corrected, or retained during iteration of the mobile HD prototype.

| Decision | Outcome and evidence in the current HD | Rationale |
|---|---|---|
| Add visual cues alongside text | **Added at the team's request.** The welcome, requirements, and institutional help screens use illustrations. The **Estado** and **Requisitos** tabs pair icons with labels. | The cues help users recognize the purpose of each screen and find the two main consultation areas. |
| Reduce on-screen text | **Corrected.** The team asked for shorter copy. The current prototype uses brief messages for scenarios such as an expired session, a lost connection, or unavailable information. | A short message helps users find the reason for the interruption and the action available, such as signing in again or retrying. |
| Keep the next step on the status screen and the history separate | **Requested in the HD brief and retained in the final prototype.** The team specified that **Mi espera quirúrgica** should tell the patient what to do now and offer access to the recorded events. The final HD shows **Qué debes hacer ahora** on the status screen and keeps dated events in **Cambios registrados**. [Status screen](surface/screenshots/CU02-Movil-Estado.jpg) · [History and waiting scenario in the current Figma](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-559) | Patients can tell whether they need to act or wait without reading the history first. |
| Distinguish received from validated requirements | **Retained from low-fi.** The HD brief kept **Recibido** and **Validado** as separate institutional states. The final list makes the difference explicit with **Recibido · En revisión** and **Validado por la institución**. [Low-fi requirements](wireframes/03-preparation-and-requirement.png) · [HD requirements](surface/screenshots/CU03-Movil-Requisitos.jpg) | Patients can tell whether the hospital has received a document or already accepted it. |
| Open the surgical waiting status directly after sign-in | **Changed from low-fi to HD.** The low-fi route opened an **Inicio** menu with **Mi cirugía** and **Mis documentos**. The HD brief specified a direct return to **Mi espera quirúrgica** after successful sign-in. The final prototype follows that route and keeps **Requisitos** available as a tab. [Low-fi access and menu](wireframes/01-access-and-menu.png) · [HD status screen](surface/screenshots/CU02-Movil-Estado.jpg) | Patients reach the main consultation without an extra selection and can open their requirements from the same screen. |

## 4. Decision trace by screen

The instructions below paraphrase the detailed HD prompt, which was based on the requirements document. The results describe what is visible in the final mobile prototype.

### CU-01 · Sign-in

#### Welcome

- **Instruction from the prompt.** Introduce Tu Salud briefly, make **Ingresar con ClaveÚnica** the primary action, and offer guidance on creating or recovering ClaveÚnica through the official service.
- **Added in HD.** An illustration supports the short introduction. The sign-in and help buttons have distinct labels and visual emphasis so first-time users can see where to start or get help. [Welcome screen](surface/screenshots/CU01-Movil-Bienvenida.jpg)

#### Identificación externa

- **Instruction from the prompt.** Label the external authentication as a simulation, use fictional information, and cover successful and canceled sign-in. A successful sign-in should open **Mi espera quirúrgica**.
- **Verified in HD.** The screen identifies the simulation, displays a demo identity, and offers **Simular ingreso válido** and **Cancelar ingreso**. This makes the access flow testable with a demo identity. [Simulated sign-in](surface/screenshots/CU01-Movil-ClaveUnica-Simulada.jpg)
- **Changed from low-fi to HD.** Successful sign-in now opens **Mi espera quirúrgica** directly. The low-fi route opened **Inicio** first. The change removes a selection before the patient can see their status. [Low-fi access and menu](wireframes/01-access-and-menu.png) · [HD status screen](surface/screenshots/CU02-Movil-Estado.jpg)

### CU-02 · Surgical waiting status and institutional help

#### Mi espera quirúrgica

- **Instruction from the prompt.** Show the procedure, responsible institution, reported stage, last institutional update, and next step. Provide access to requirements, history, and institutional help.
- **Verified in HD.** The case summary and **Qué debes hacer ahora** appear in separate blocks. In the pending-document scenario, **Ver requisitos** leads to the list. This helps the patient identify their current stage and find the instructions for the action requested by the institution. [Surgical waiting status](surface/screenshots/CU02-Movil-Estado.jpg)

#### Cambios registrados

- **Instruction from the prompt.** Show a chronological list of recorded institutional events and allow the patient to return to the status screen. Use reported events and dates.
- **Verified in HD.** **Cambios** opens a separate view with dated entries such as **Requisito pendiente** and **Antecedente recibido**. The separation lets patients check what changed while keeping the next action visible on the status screen. [Recorded changes in the current Figma](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-559)

#### Continue waiting

- **Instruction from the prompt.** Represent the scenario in which the institution explicitly instructs the patient to keep waiting. Distinguish this from a next step that has yet to be reported.
- **Verified in HD.** **Qué debes hacer ahora** tells the patient to wait for the institution to contact them and explains that no additional action was reported. The **Sin fecha confirmada** notice separately explains the scheduling status. [Continue waiting scenario in the current Figma](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-918)

#### Ayuda de la institución

- **Instruction from the prompt.** Show the institutional contact channel when supplied. Use clearly fictional contact information and explain when a channel or detail is unavailable.
- **Added and verified in HD.** The help screen uses an illustration, identifies the demo service desk as an in-person channel, and labels the opening hours as unavailable. Patients can identify the reported channel and see which details they still need to confirm before visiting. [Institutional help in the current Figma](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n?node-id=6-628)

### CU-03 · Surgical requirements

#### Requisitos de mi cirugía

- **Instruction from the prompt.** Show each requirement’s name, institutional status, update date, and an entry to its detail. Distinguish pending, received, and validated requirements.
- **Retained from low-fi.** The cards show **Pendiente**, **Recibido · En revisión**, and **Validado por la institución**. The HD wording clarifies that receipt and validation are separate steps. Each card opens its detail so patients can check the instructions for that requirement. [Low-fi requirements](wireframes/03-preparation-and-requirement.png) · [HD requirements](surface/screenshots/CU03-Movil-Requisitos.jpg)

#### Documento de derivación

- **Instruction from the prompt.** Show what the institution requests, how and where to submit it, and any reported deadline. Provide a way back to the list.
- **Verified in HD.** The detail identifies the requirement as **Pendiente** and shows the institution’s instruction to submit a copy in person at the admissions desk. The status and instructions are presented separately so patients can see both what is outstanding and where to act. [Pending referral document](surface/screenshots/CU03-Movil-Detalle-Pendiente.jpg)
