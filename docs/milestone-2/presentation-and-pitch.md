# Milestone 2 presentation and pitch

**ICC612 · Tu Salud**  
Working branch: [`hito-2/tu-salud`](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design/-/tree/hito-2/tu-salud)

This run-of-show follows the Milestone 2 rubric: a final presentation in English of no more than 10 minutes, followed by a Spanish pitch of no more than 2 minutes. It uses the current Figma file and distinguishes the course scenario from user research. The team has not completed participant testing.

- [Canva · English final presentation](https://www.canva.com/d/M1MLgjUDjnIETQE)
- [Canva · Spanish two-minute pitch](https://www.canva.com/d/2-tlxC15enKtixD)

## Final presentation · English · 9:50

The three sections are nearly even. The main-flow demonstration takes priority over secondary response states. Use the current Figma prototype for Slide 6; the sign-in and AI behavior are simulations.

| Slides | Presenter | Time |
|---|---|---:|
| 1–4 | Joaquin Arriagada | 3:10 |
| 5–7 | Jonathan Chavez | 3:10 |
| 8–11 | Lucas Colomera | 3:30 |
| **Total** | **Three presenters** | **9:50** |

### Slide-by-slide script

#### 1 · Tu Salud · 0:20 · Joaquin

“Hello. We are Joaquin Arriagada, Jonathan Chavez, and Lucas Colomera. This is Tu Salud, our ICC612 project. It helps patients understand the information they receive while waiting for surgery.”

#### 2 · The questions patients need answered · 1:00 · Joaquin

“Our starting point is the course scenario of a long wait for surgery. It raises three practical questions: What stage is the case at? What should the patient do next? Does a date refer to an update, a document deadline, or a confirmed operation? We have not interviewed patients. These are design questions from the course scenario, not findings from field research.”

#### 3 · A focused solution for the wait · 1:00 · Joaquin

“Tu Salud brings together the stage reported by the institution, the latest update, the next action, requirement statuses, and a route to institutional help. The prototype focuses on administrative information during the wait. It does not give medical advice, predict a surgery date, or connect to a live hospital system. The case information shown in the prototype is fictional.”

#### 4 · How the route evolved · 0:50 · Joaquin

“The interface moved from paper sketches to low-fidelity wireframes and then to high fidelity. The sketches outlined the waiting case and the information a patient may need. The wireframes made access, status, and requirement details visible as screens. In the current HD flow, the patient reaches the waiting status directly after sign-in, and the next action stays visible.”

#### 5 · From the Inicio menu to the patient’s status · 1:00 · Jonathan

“This is one concrete change. In the low-fidelity route, sign-in opened Inicio. The patient then chose Mi cirugía or Mis documentos. In the HD flow, successful sign-in opens Mi espera quirúrgica directly, while Requisitos remains available in a tab. This removes a selection before the patient sees the reported status.”

#### 6 · The main patient flow · 1:10 · Jonathan

“I’ll walk through the current main flow in Figma: welcome, simulated ClaveÚnica sign-in, Mi espera quirúrgica, the requirements list, and the referral detail. The sign-in screen is a demonstration only; it does not authenticate with ClaveÚnica. In the prototype, each step leads to the information the patient needs for the next decision.”

**Demo order:** F01 Welcome → F02 Simulated sign-in → F03 Mi espera quirúrgica → F04 Requirements → F05 Referral detail. If the prototype interaction is unavailable during the presentation, use the five current screenshots in the repository’s high-fidelity annex.

#### 7 · The status screen shows what happens now · 1:00 · Jonathan

“The case is waiting to be scheduled. The screen shows the latest institutional update and separates it from the action requested of the patient. In this example, the patient must deliver a copy of the referral document by 30 October. That is a document deadline, not a confirmed surgery date. The dates and case are fictional demo data.”

#### 8 · Make each requirement clear · 1:00 · Lucas

“The requirement list separates three institutional states. Pending means the patient still needs to submit the item. Received, in review means the institution has received it but has not validated it. Validated means the institution has accepted it. The detail screen tells the patient what to bring, where to submit it, and the document deadline.”

#### 9 · An optional AI explanation · 1:00 · Lucas

“The patient chooses whether to request an explanation. This is a scripted Wizard of Oz simulation using fictional records, not a live AI model. It rephrases information already shown in the prototype; the institution remains the source of the official status. If the explanation fails, the official status stays available and the patient can retry.”

#### 10 · What we reviewed and what comes next · 1:00 · Lucas

“We documented preliminary heuristic and accessibility reviews and prepared a Wizard of Oz protocol. We have not run participant sessions, so we do not present usability results or claim accessibility conformance. One prototype issue remains: a return path can show an older record after an update. We will correct that before sessions. The evaluation will check whether people can find the status, understand the requirement labels, and identify their next action.”

#### 11 · Explore the prototype · 0:30 · Lucas

“The current design is in Figma, and the Hito 2 work is in the GitLab branch shown here. Thank you. We’re ready for your questions.”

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

«Partimos del escenario del curso: una espera prolongada para una cirugía. La persona puede no saber en qué etapa está su caso, qué documento debe preparar o si una fecha es una actualización, un plazo de entrega o una fecha de cirugía. Esto es una hipótesis de diseño; todavía no tenemos resultados de investigación con pacientes.»

#### 3 · Una ruta directa para consultar el estado · 0:45 · Lucas

«El flujo comienza en la bienvenida y continúa con un ingreso simulado. Después, el paciente llega directamente a Mi espera quirúrgica, revisa el estado y la próxima acción, consulta los requisitos y abre el detalle del documento pendiente. Este cambio elimina el menú Inicio que aparecía en los wireframes low-fi. La explicación con IA es opcional y guionada; usa datos ficticios y no se conecta a un sistema real.»

#### 4 · Qué queremos comprobar · 0:20 · Joaquin

«El siguiente paso es comprobar si las personas encuentran el estado y entienden qué deben hacer. La prueba con participantes sigue pendiente. El prototipo está en Figma y el trabajo del Hito 2 está en GitLab. Gracias.»

## Links and submission check

- [Current Figma prototype](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=0-1)
- [GitLab Hito 2 branch](https://gitlab.com/proyectos-dci/2026-2/icc612-ux-design/-/tree/hito-2/tu-salud)
- [Current ten-screen high-fidelity annex](../surface/hi-fi-interfaces.pdf)
- [Current screenshots](../surface/screenshots/)

Before presenting, rehearse to stay under the time limits, open the Figma main-flow page, and export both Canva decks as PDFs. Confirm that the presentation PDF contains the current Figma and GitLab branch links. Keep the disclosures about simulated sign-in, fictional records, scripted AI responses, and pending participant testing.
