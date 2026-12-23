# Milestone 2 presentation and pitch

**ICC612 · Tu Salud**  
[Project repository](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design)

The final English presentation is limited to 10 minutes, followed by a Spanish pitch of no more than 2 minutes. The following timing is a rehearsal target, not a measured presentation time.

- [Final presentation (PDF, 12 slides)](presentacion-hito-2.pdf) · [Editable Canva design](https://www.canva.com/design/DAHegDWR7aM/edit)
- [Pitch (PDF, 4 slides)](pitch-hito-2.pdf) · [Editable Canva design](https://www.canva.com/design/DAHegIHrUA4/edit)

## Final presentation · English · 9:50

| Slides | Presenter | Time |
|---|---|---:|
| 1–4 | Joaquin Arriagada | 3:10 |
| 5–7 | Jonathan Chavez | 3:10 |
| 8–12 | Lucas Colomera | 3:30 |
| **Total** | **Three presenters** | **9:50** |

### Slide-by-slide script

#### 1 · Tu Salud · 0:20 · Joaquin

“Hello. We are Joaquin Arriagada, Jonathan Chavez, and Lucas Colomera. This is Tu Salud, our ICC612 project. It helps patients understand the information they receive while waiting for surgery.”

#### 2 · The questions patients need answered · 1:00 · Joaquin

“Our starting point is the course scenario of a long wait for surgery. It raises three practical questions: What stage is the case at? What should the patient do next? Does a date refer to an update, a document deadline, or a confirmed operation? These questions came from the course scenario, not patient interviews.”

#### 3 · A focused solution for the wait · 1:00 · Joaquin

“Tu Salud brings together the stage reported by the institution, the latest update, the next action, requirement statuses, and a route to institutional help. The prototype focuses on administrative information during the wait. It does not give medical advice, predict a surgery date, or connect to a live hospital system. The case information shown is fictional.”

#### 4 · How the route evolved · 0:50 · Joaquin

“The interface moved from paper sketches to low-fidelity wireframes and then to high fidelity. The sketches outlined the case. The wireframes mapped sign-in, the Inicio menu, and the requirements. High fidelity opens the status directly after sign-in. We also clarified the sign-in exits, guidance after postponement, and the way to return from a requirement detail.”

#### 5 · A key change in the patient flow · 1:00 · Jonathan

“Here we compare earlier and revised high-fidelity screens. The surgery overview makes the reported stage and progress clearer, and the requirements screen separates each item and its status. These changes build on the earlier decision to remove an extra menu and take the patient directly to their waiting information.”

#### 6 · The main patient flow · 1:10 · Jonathan

“I’ll walk through the main flow: welcome, simulated ClaveÚnica sign-in, Mi espera quirúrgica, the requirements list, and the referral detail. The sign-in is a demonstration only; it does not authenticate with ClaveÚnica. Each step leads to the information the patient needs for the next decision.”

**Demo order:** F01 → F02 → F03 → F04 → F05. If the live interaction is unavailable, use the [current ten-screen high-fidelity annex](../surface/hi-fi-interfaces.pdf). The linked prototype and the repository's reinspection captures are the reference for the most recent corrections.

#### 7 · The status screen shows what happens now · 1:00 · Jonathan

“The case is waiting to be scheduled. The screen separates the latest institutional update from the action requested of the patient. In this example, the patient must deliver a copy of the referral document by 30 October. That is a document deadline, not a confirmed surgery date. The dates and case are fictional.”

#### 8 · Make each requirement clear · 0:50 · Lucas

“Pending means the patient still needs to submit the item. Received means the institution has it and is reviewing it. Validated means it has been accepted. The detail explains what to bring, where to submit it, and the document deadline.”

#### 9 · An optional AI explanation · 0:50 · Lucas

“The patient chooses whether to request an explanation. The prototype uses scripted responses with fictional records, not a live AI model. The explanation rephrases the available information, while the institution remains the source of the official status. If the explanation fails, the patient can retry or return to the official status.”

#### 10 · AI decisions, risks and user control · 0:55 · Lucas

“The feature adds value by helping patients understand the waiting process in plain language. A key risk is confusing a document deadline with a surgery date or misunderstanding a requirement. Patients can check the official information and report a problem. The AI does not decide, change the hospital record, or assign an appointment.”

#### 11 · What we reviewed and what comes next · 0:40 · Lucas

“The team reported that five people explored the prototype and found it fairly easy to learn. Some older participants needed larger text. We documented heuristic, accessibility and HAI reviews. The AI feature was briefly demonstrated, but we have not established the results of a separate Wizard of Oz comparison. The next steps are to improve readability and verify the updated-record navigation.”

#### 12 · Explore the prototype · 0:15 · Lucas

“The Figma and GitLab links are on this slide. Thank you. We’re ready for your questions.”

## Pitch · Spanish · 2:00

| Slide | Presenter | Time |
|---|---|---:|
| 1 | Joaquin Arriagada | 0:20 |
| 2 | Jonathan Chavez | 0:35 |
| 3 | Lucas Colomera | 0:45 |
| 4 | Joaquin Arriagada | 0:20 |
| **Total** | **Three presenters** | **2:00** |

### Guion por diapositiva

#### 1 · Tu Salud · 0:20 · Joaquin

«Hola, somos Joaquin Arriagada, Jonathan Chavez y Lucas Colomera. Tu Salud propone ayudar a pacientes a entender la información de su espera quirúrgica y saber qué deben hacer.»

#### 2 · La incertidumbre de la espera · 0:35 · Jonathan

«Partimos del escenario del curso: una espera prolongada para una cirugía. La persona puede no saber en qué etapa está su caso, qué documento debe preparar o si una fecha es una actualización, un plazo de entrega o una fecha de cirugía.»

#### 3 · Una ruta directa para consultar el estado · 0:45 · Lucas

«El flujo comienza en la bienvenida y continúa con un ingreso simulado. Después, el paciente llega directamente a Mi espera quirúrgica, revisa el estado y la próxima acción, consulta los requisitos y abre el detalle del documento pendiente. La explicación con IA es opcional y guionada; usa datos ficticios y no se conecta a un sistema real.»

#### 4 · Lo que aprendimos · 0:20 · Joaquin

«Cinco personas exploraron el prototipo y lo encontraron sencillo de aprender. Algunas personas mayores necesitaron un texto más grande. Seguiremos mejorando la lectura y evaluando la explicación con IA. El prototipo está en Figma y la documentación en GitLab. Gracias.»

## Links and submission check

- [Current Figma prototype](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=0-1)
- [Project repository](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design)
- [Current ten-screen high-fidelity annex](../surface/hi-fi-interfaces.pdf)
- [Current screenshots](../surface/screenshots/)
- [Participant feedback and limitations](usability-participant-feedback.md)
- [HAI self-audit and reinspection](hai-self-audit.md)

The two PDFs were exported from the specified Canva designs and verified (12 and 4 pages). Both contain Figma and GitLab hyperlinks; the displayed GitLab branch link is preserved for traceability and the clickable link opens the project. The latest Figma evidence is linked in the milestone documentation. Before presenting, rehearse with the PDFs, test the live Figma route and keep the distinction between exploratory participant feedback and the planned AI-specific evaluation.
