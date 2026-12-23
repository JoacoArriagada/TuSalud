# Tu Salud

**ICC612 - User Experience Design | 2026/2**

Tu Salud is a mobile application concept that supports adult patients and authorized caregivers during a prolonged surgical waiting period in Chile. The project focuses on helping people understand the information provided by their healthcare institution, keep track of pending requirements, and recognize when they need to act or continue waiting.

This repository documents the project introduction, Value Proposition Canvas, three Persona Canvases, a competitive benchmark, a proposed Customer Journey Map, a navigation flow, ten low-fidelity mobile wireframes, the evolution of the main interfaces, and the high-fidelity interfaces.

## Index

- [1. Introduction](#1-introduction)
  - [1.1 The problem](#11-the-problem)
  - [1.2 Our solution](#12-our-solution)
  - [1.3 Team and roles](#13-team-and-roles)
- [2. UXD design process](#2-uxd-design-process)
  - [2.1 Strategy Plane](#21-strategy-plane)
    - [2.1.1 Value Proposition Canvas](#211-value-proposition-canvas)
    - [2.1.2 Persona Canvas](#212-persona-canvas)
    - [2.1.3 Competitive Benchmark](#213-competitive-benchmark)
  - [2.2 Scope Plane](#22-scope-plane)
    - [2.2.1 Customer Journey Map](#221-customer-journey-map)
    - [2.2.2 Milestone 1 user flows](#222-milestone-1-user-flows)
  - [2.3 Structure Plane](#23-structure-plane)
    - [2.3.1 Navigation Flow](#231-navigation-flow)
  - [2.4 Skeleton Plane](#24-skeleton-plane)
    - [2.4.1 Low-fidelity Wireframes](#241-low-fidelity-wireframes)
    - [2.4.2 Interface Evolution](#242-interface-evolution)
  - [2.5 Surface Plane](#25-surface-plane)
    - [2.5.1 High-fidelity Interfaces](#251-high-fidelity-interfaces)
- [3. AI Usage Log](#3-ai-usage-log)
- [4. Milestone 2](#4-milestone-2)

## 1. Introduction

### 1.1 The problem

Patients on a surgical waiting list may spend long periods without clearly understanding the current stage of their case, which examinations or documents are still required, or what they should do before receiving a confirmed appointment. Information can be difficult to interpret or spread across calls, documents, and visits to the healthcare institution.

This uncertainty can make preparation and everyday planning harder. A patient with limited digital experience may need family support to understand the available information. An authorized caregiver may need to coordinate documents, examinations, and transportation while working. Other patients may need to arrange leave from work and avoid travelling to the hospital solely to ask about their case.

The project therefore addresses a communication need throughout the waiting period: helping patients and caregivers understand what is confirmed, what remains pending, and when an action is required. Its initial problem definition and user profiles are design hypotheses that still require validation with patients, caregivers, and healthcare staff.

### 1.2 Our solution

**Tu Salud** proposes an accessible mobile experience that brings together understandable, institution-confirmed information about the surgical waiting process. Its intended value is to support preparation and reduce uncertainty, time spent seeking clarification, and unnecessary travel to request information.

The proposed experience would allow users to:

- **Understand their current stage:** consult the stage reported by the healthcare institution, its meaning, the information source, and the date of the latest review.
- **Identify the next step:** see the action communicated by the hospital and understand when there are no pending actions and they should continue waiting.
- **Review pending requirements:** identify examinations and documents requested for their case and consult guidance on how to complete them.
- **Keep track of confirmed appointments and reminders:** distinguish appointments assigned by the institution from personal reminders.
- **Find answers and contact information:** consult frequently asked questions and identify the appropriate channel for clarification or support.

The proposal also considers caregivers who assist a patient with their authorization, while respecting the patient's autonomy. Surgical dates would only be presented when confirmed by the institution. The source and maintenance of case information still need to be defined with the participating healthcare institution.

### 1.3 Team and roles

| Team member | Role | Responsibilities |
|---|---|---|
| Joaquin Arriagada | Project Lead | Coordinates visits and presentations and oversees project planning and team coordination. |
| Jonathan Chavez | Analyst | Leads interviews, records findings, and translates them into user needs. |
| Lucas Colomera | Designer | Produces the formal design deliverables and maintains the team's AI Usage Log. |

## 2. UXD design process

The current documentation covers the **Strategy Plane**, the **Scope Plane**, the **Structure Plane**, the **Skeleton Plane**, and the **Surface Plane**. The Value Proposition Canvas, Persona Canvases, and competitive benchmark establish the initial design priorities. The proposed Customer Journey Map describes the experience across the waiting period, the navigation flow connects the main consultation routes, and the low-fidelity wireframes define screen layouts and actions. The Surface Plane contains the high-fidelity screens and Figma links.

### 2.1 Strategy Plane

The strategy centers on **adult patients on a surgical waiting list in Chile and the authorized caregivers who support them**. The aim is to make institutional information understandable and useful throughout the waiting period, including periods when the case has no new updates.

The initial design priorities are:

- Explain the current stage and the meaning of the information available.
- Make pending requirements and the next communicated action easy to identify.
- Distinguish confirmed information from details that are not yet available.
- Support people with different levels of digital confidence and family assistance.
- Provide clear guidance and contact options for questions that require clarification.

These priorities are represented in the following artifacts. Expected benefits remain objectives to evaluate through subsequent research.

#### 2.1.1 Value Proposition Canvas

The **Value Proposition Canvas** connects the jobs, pains, and gains of the target users with the proposed features, pain relievers, and gain creators of Tu Salud.

The user profile identifies three central jobs: understanding the current stage of the surgical wait, knowing when to act and whom to contact, and keeping the requested requirements up to date. Its main pains are uncertainty about the case, unfamiliarity with the prerequisites, and travelling solely to request a status update. The expected gains are greater peace of mind, less time spent asking for information, and lower travel expenses.

The value map responds through clear explanations of the reported stage, case-specific pending requirements, information with a source and review date, notices that explain a change and the next action, a consultable history of changes, and guidance for resolving questions remotely.

![Tu Salud Value Proposition Canvas: user jobs, pains and gains connected with proposed features, pain relievers and gain creators](docs/Value_Proposition_Canva.png)

The canvas guides the proposal toward understandable status information, preparation, and support. Clear communication must remain useful even when the patient is still waiting and no surgical date has been confirmed.

#### 2.1.2 Persona Canvas

The three **Persona Canvases** describe different contexts of use rather than a single average user. They capture demographic context, technology use, personal circumstances, motivations, goals, scenarios, and actions relevant to the project.

At this stage, these profiles are **working personas based on design assumptions**, pending validation through user research. They help the team consider differences in digital confidence, caregiver responsibilities, and work constraints.

| Persona | Context | Main need | Initial design implication |
|---|---|---|---|
| **Gesvan Nualart** | A 74-year-old retired patient in Temuco with very basic mobile phone skills and close family contact. | Understand the stage of her surgical case and the documents she needs to prepare from home. | Use clear language, few steps, readable information, and accessible support. |
| **Camila Soto** | A 35-year-old administrative worker in Padre Las Casas, and her mother's authorized caregiver. She works full time and coordinates appointments, documents, and transport. | Support the surgical process without losing information or overlooking pending tasks, while respecting her mother's autonomy. | Make the patient's case, pending actions, confirmed appointments, and contact options easy to recognize. |
| **Mario Choquehuanca** | A 52-year-old academic in Temuco with a strict work schedule and responsibility for supporting his household. | Understand his waiting stage and prerequisites so he can organize examinations and work leave. | Distinguish confirmed actions from information that is not yet available, and provide guidance before unnecessary travel. |

**Persona 1 - Gesvan Nualart**

Gesvan represents a patient who needs understandable information and support for using a mobile service. Her canvas emphasizes checking the process from home and identifying the documentation needed for surgery.

![Persona Canvas 1: Gesvan Nualart, an older patient with very basic mobile skills who needs clear status and requirement information](docs/UX_Person.png)

**Persona 2 - Camila Soto**

Camila represents the coordination needs of an authorized family caregiver. Her canvas highlights balancing work with support for her mother, following pending tasks, and seeking clarification from the hospital when a problem remains unresolved.

![Persona Canvas 2: Camila Soto, an authorized caregiver who coordinates information, documents, appointments and transport for her mother](docs/UX_Person2.png)

**Persona 3 - Mario Choquehuanca**

Mario represents a patient whose waiting experience is affected by work commitments and the cost of obtaining unclear information. His canvas focuses on preparing requirements, retaining orders and results, and arranging work leave when an appointment is confirmed.

![Persona Canvas 3: Mario Choquehuanca, a working patient who needs confirmed information to prepare requirements and organize work leave](docs/UX_Person3.png)

Together, the profiles guide Tu Salud toward a clear and accessible experience: patients need to understand their own situation, caregivers need to coordinate support with authorization, and working users need reliable information to plan their next action.

#### 2.1.3 Competitive Benchmark

To identify relevant practices and opportunities for Tu Salud, we conducted a **competitive benchmark** of services related to the project's context. The comparison focuses on how these services present information, support users, and help them complete tasks. It is an exploratory design analysis based on available references, not a usability test or a complete evaluation of each service.

We considered three references:

- **Hospital en tus Manos** — a partial direct competitor: a public hospital service in Antofagasta that offers remote services, but does not cover the surgical waiting-list stage addressed by Tu Salud.
- **TrackSalud** — an analogous service for managing health documents, appointments, and reminders; it does not provide official institutional case status.
- **PEPID** — a design reference for professional clinical information and search, rather than a patient waiting-list service.

We organized the findings using a four-action framework:

- **Increase** — make the official case status and latest update visible, explain changes and next steps, and organize information with clear categories and readable labels.
- **Include** — show hospital-defined requirements by status, offer remote guidance and travel instructions, and provide contextual reminders after case updates.
- **Reduce** — replace clinical jargon with plain language, avoid duplicate reminders, and use a single sign-in and registration path.
- **Exclude** — keep clinical records, appointment management, clinical decision support, and unconfirmed surgery dates outside the project's scope.

The benchmark informs design decisions for Tu Salud. Competitor markers in the canvas identify the reference associated with a finding; actions without a marker are proposed for Tu Salud or define its scope.

![Tu Salud competitive benchmark comparing Hospital en tus Manos, TrackSalud, and PEPID through increase, include, reduce, and out-of-scope actions](docs/Benchmark.png)

### 2.2 Scope Plane

The Scope Plane translates the strategy and user research into the experience and features the project proposes to address. The following Customer Journey Map describes a proposed journey for a patient waiting for surgery, from finding reliable information to receiving updates and support. It is a design hypothesis to guide the scope and requires validation with patients, caregivers, and healthcare staff.

#### 2.2.1 Customer Journey Map

After defining the personas and the proposed functionalities, we created a **Customer Journey Map** to describe how a patient may interact with Tu Salud throughout the surgical waiting period. It maps five stages—awareness and discovery, consideration and first contact, decision and access, use and preparation, and ongoing support and follow-up—and records the patient's goals, actions, touchpoints, channels, experience, pains and gains, and improvement opportunities at each stage.

The map highlights the need to help patients find reliable information, understand how the service works, access their case securely, prepare hospital-defined requirements, and stay informed while they wait. It also makes the emotional experience and service channels visible, including hospital staff, phone support, mobile access, and authorized caregiver assistance.

The journey is a **proposed experience, not a validated account of all patients' behavior**. Its assumptions—especially access to case information, hospital-defined requirements, notification practices, and assisted access—must be checked with users and the participating healthcare institution.

![Proposed Tu Salud customer journey map for a patient awaiting surgery, including stages, goals, actions, touchpoints, channels, experience, pains and gains, and opportunities](docs/Customer_Journey.png)

#### 2.2.2 Milestone 1 user flows

The high-fidelity mobile prototype covers one primary flow and two secondary flows. Simulated ClaveÚnica sign-in (CU-01) is the shared entry point. After a successful sign-in, the patient lands directly on **Mi espera quirúrgica**.

| Flow | Screen sequence | Patient goal |
|---|---|---|
| **Primary — Check surgical waiting status (CU-02)** | **Bienvenida** → **Identificación externa** → **Mi espera quirúrgica**. The optional **Cambios** action opens **Cambios registrados**. | Understand the current stage and last update, check whether to act or keep waiting, and review the history if needed. |
| **Secondary — Review surgical requirements (CU-03)** | **Mi espera quirúrgica** → **Requisitos** or **Ver requisitos** → **Requisitos de mi cirugía** → select a requirement to see its detail. | Identify which items are pending, under review, or validated, and read the institution’s instructions for each item. |
| **Secondary — Find institutional help** | **Mi espera quirúrgica** → **Ayuda** → **Ayuda de la institución** or **Contacto no disponible**, depending on whether the institution has provided a channel. | Find the available contact channel or understand that the institution has yet to provide one. |

The prototype includes alternate states within these flows, such as canceled sign-in, an expired session, a lost connection, and unavailable requirement information.

| Out of scope for Milestone 1 | Reason |
|---|---|
| Real authentication and delegated caregiver access | The prototype uses a demo identity. Both features require identity integration and rules for granting access to patient information. |
| Booking, rescheduling, and estimated surgery dates | The healthcare institution manages scheduling. The prototype presents information the institution has confirmed. |
| Uploading documents or changing requirement statuses | Document submission follows the institution’s instructions. The institution reviews and validates requirements. |
| Automated reminders and in-app messaging | The prototype supports checking recorded updates and finding the institution’s contact channel. Reminders and messaging require separate delivery and support processes. |

### 2.3 Structure Plane

#### 2.3.1 Navigation Flow

The [Milestone 1 user flows](#222-milestone-1-user-flows) describe the current HD navigation using **Estado**, **Requisitos**, and **Ayuda**. The diagram below shows the earlier low-fidelity navigation, which used a main menu with **Mi cirugía** and **Mis documentos**.

![Earlier low-fidelity navigation flow showing the main menu after ClaveÚnica sign-in](docs/Navigation_Flow.png)

### 2.4 Skeleton Plane

#### 2.4.1 Low-fidelity Wireframes

Based on the navigation flow, we created ten low-fidelity mobile wireframes to define the layout of information, navigation, and actions. The three main screens shown below represent **sign-in**, **Mi cirugía**, and **Mis documentos**. Simple shapes and image placeholders keep the focus on content hierarchy. Interface text is in Spanish, and the screens use sample data.

<p align="center">
  <img src="docs/wireframes/main-sign-in.png" alt="Inicio de sesión: bienvenida e ingreso con ClaveÚnica" width="250" />
  <img src="docs/wireframes/main-my-surgery.png" alt="Mi cirugía: procedimiento y registros de la espera quirúrgica" width="250" />
  <img src="docs/wireframes/main-my-documents.png" alt="Mis documentos: preparación y requisitos pendientes, recibidos y validados" width="250" />
</p>

To see all ten screens, open the [complete wireframes document (PDF)](docs/wireframes.pdf). It includes the simulated ClaveÚnica identification, main menu, detailed surgery status, requirement details, institutional help, contact options, and in-person attention.

#### 2.4.2 Interface Evolution

The classroom sketches explored how patients could understand their current surgical waiting stage and check what they needed to prepare. The digital low-fi wireframes turned each sketch into a pair of linked screens. The high-fidelity prototype brings the hospital-reported status and the next action into the same consultation flow.

- **Surgical waiting status (CU-02).** The paper sketch paired a progress overview with a detailed timeline. The low-fi kept those views separate and linked the timeline to pending requirements. In HD, **Mi espera quirúrgica** shows the reported stage, the latest update, and the next action together. **Cambios** keeps the dated events available for patients who want to understand what changed.
- **Preparation and requirements (CU-03).** The paper sketch linked the checklist to instructions for a single item. The low-fi made the **Pendiente**, **Recibido**, and **Validado** states explicit. In HD, opening the pending **Documento de derivación** shows what to bring and where to submit it in the demo case. The labels help patients tell which items still require action.

See the [interface evolution appendix (PDF)](docs/interface-evolution.pdf) for the digitized sketches, low-fi wireframes, HD screens, and the Hito 2 correction map. The [current Figma main-flow prototype](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=5-2) shows the five-screen consultation path.

### 2.5 Surface Plane

#### 2.5.1 High-fidelity Interfaces

The high-fidelity prototype covers the mobile experience. The [interface evolution appendix](docs/interface-evolution.pdf) shows the progression from paper sketches and low-fidelity wireframes to these screens.

- [Figma design file](https://www.figma.com/design/iRcdMm1hPWzEE3d0hUqB4n/Tu-Salud?node-id=0-1)
- [Interactive main-flow prototype](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=5-2)
- [AI-assisted flow prototype](https://www.figma.com/proto/iRcdMm1hPWzEE3d0hUqB4n?node-id=7-352) — simulated explanations and recovery states.
- [High-fidelity interface annex (PDF)](docs/surface/hi-fi-interfaces.pdf) — 10 screens: five main-flow frames (F01–F05) and five complementary screens, across three pages.
**CU-01 · Access and session**

<p align="center">
  <a href="docs/surface/screenshots/CU01-Movil-Bienvenida.jpg"><img src="docs/surface/screenshots/CU01-Movil-Bienvenida.jpg" alt="Welcome screen with ClaveÚnica sign-in and account help" width="240" /></a>
  <a href="docs/surface/screenshots/CU01-Movil-ClaveUnica-Simulada.jpg"><img src="docs/surface/screenshots/CU01-Movil-ClaveUnica-Simulada.jpg" alt="Simulated ClaveÚnica sign-in with a demo patient" width="240" /></a>
</p>

**CU-02 · Surgical waiting status**

<p align="center">
  <a href="docs/surface/screenshots/CU02-Movil-Estado.jpg"><img src="docs/surface/screenshots/CU02-Movil-Estado.jpg" alt="Hospital-reported surgical waiting stage, update date, and next action" width="240" /></a>
</p>

**CU-03 · Surgery requirements**

<p align="center">
  <a href="docs/surface/screenshots/CU03-Movil-Requisitos.jpg"><img src="docs/surface/screenshots/CU03-Movil-Requisitos.jpg" alt="Surgery requirements list showing pending, received, and validated items" width="240" /></a>
  <a href="docs/surface/screenshots/CU03-Movil-Detalle-Pendiente.jpg"><img src="docs/surface/screenshots/CU03-Movil-Detalle-Pendiente.jpg" alt="Pending referral document with submission instructions" width="240" /></a>
</p>

**Five complementary screens** — history, stage explanation, institutional help, a received requirement, and waiting without pending tasks.

<p align="center">
  <a href="docs/surface/screenshots/CU02-Movil-Cambios.jpg"><img src="docs/surface/screenshots/CU02-Movil-Cambios.jpg" alt="Recorded changes in the surgical waiting case" width="175" /></a>
  <a href="docs/surface/screenshots/CU02-Movil-Significado-Etapa.jpg"><img src="docs/surface/screenshots/CU02-Movil-Significado-Etapa.jpg" alt="Explanation of the reported surgical waiting stage" width="175" /></a>
  <a href="docs/surface/screenshots/CU02-Movil-Ayuda-Institucion.jpg"><img src="docs/surface/screenshots/CU02-Movil-Ayuda-Institucion.jpg" alt="Institutional guidance and place for inquiries" width="175" /></a>
  <a href="docs/surface/screenshots/CU03-Movil-Requisito-Recibido.jpg"><img src="docs/surface/screenshots/CU03-Movil-Requisito-Recibido.jpg" alt="Received preoperative examination under review" width="175" /></a>
  <a href="docs/surface/screenshots/CU02-Movil-Espera-Sin-Tareas.jpg"><img src="docs/surface/screenshots/CU02-Movil-Espera-Sin-Tareas.jpg" alt="Waiting state with no pending action" width="175" /></a>
</p>

## 3. AI Usage Log

The Milestone 1 log records how the team used ChatGPT/Codex. It includes the prompts, the team's HD design decisions and their rationale, and links to the screens that illustrate them.

[Read the Milestone 1 AI Usage Log](docs/AI_USAGE_LOG.md)

## 4. Milestone 2

*Explícame mi espera* is the selected AI feature for Milestone 2. It provides an optional explanation of the institution-reported status and next step. The [Milestone 2 documentation](docs/milestone-2/README.md) records the feedback, revised mobile screens, AI design, HAI self-audit, evaluation plan, and exploratory participant feedback.

- [Final presentation in English (PDF)](docs/milestone-2/presentacion-hito-2.pdf)
- [Two-minute pitch in Spanish (PDF)](docs/milestone-2/pitch-hito-2.pdf)
- [Timed presentation and pitch script](docs/milestone-2/presentation-and-pitch.md)
- [Participant feedback](docs/milestone-2/usability-participant-feedback.md)
