# Tu Salud

**ICC612 - User Experience Design | 2026/2**

Tu Salud is a mobile application concept that supports adult patients and authorized caregivers during a prolonged surgical waiting period in Chile. The project focuses on helping people understand the information provided by their healthcare institution, keep track of pending requirements, and recognize when they need to act or continue waiting.

This repository documents the current UX design work: the project introduction, Value Proposition Canvas, three Persona Canvases, a competitive benchmark, a proposed Customer Journey Map, a navigation flow, and ten low-fidelity mobile wireframes.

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
  - [2.3 Structure Plane](#23-structure-plane)
    - [2.3.1 Navigation Flow](#231-navigation-flow)
  - [2.4 Skeleton Plane](#24-skeleton-plane)
    - [2.4.1 Low-fidelity Wireframes](#241-low-fidelity-wireframes)
    - [2.4.2 Interface Evolution](#242-interface-evolution)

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

- Joaquin Arriagada
- Jonathan Chavez
- Lucas Colomera

Team roles have yet to be defined.

## 2. UXD design process

The current documentation covers the **Strategy Plane**, the **Scope Plane**, the **Structure Plane**, and the **Skeleton Plane**. The Value Proposition Canvas, Persona Canvases, and competitive benchmark establish the initial design priorities. The proposed Customer Journey Map describes the experience across the waiting period, the navigation flow connects the main consultation routes, and the low-fidelity wireframes define screen layouts and actions.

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

### 2.3 Structure Plane

#### 2.3.1 Navigation Flow

The navigation flow connects access through ClaveÚnica with the main menu and the two main consultation routes: **Mi cirugía** and **Mis documentos**. It also shows sign-in help, alternative access outcomes, and the path from requirement details to institutional support and contact options.

![Tu Salud navigation flow: welcome, external ClaveÚnica identification, main menu, surgery status, document requirements, and institutional help and contact options](docs/Navigation_Flow.png)

### 2.4 Skeleton Plane

The Skeleton Plane defines how information, navigation, and interface elements are arranged to support the proposed tasks. For Tu Salud, we developed mobile wireframes to explore how a patient could access their own surgical process, understand its current stage, and review the requirements communicated by their healthcare institution.

#### 2.4.1 Low-fidelity wireframes

The **low-fidelity wireframes** explore the mobile application's screen structure, information hierarchy, and navigation. Their grayscale presentation emphasizes the placement of content, buttons, status indicators, and instructions for the patient's main tasks. Rectangles with a diagonal X stand in for illustrations and pictorial icons, following the updated reference; navigation controls and status indicators retain their functional symbols.

The complete set contains ten mobile views covering access to Tu Salud, the surgical waiting process, preparation requirements, and institutional support. Interface text is in Spanish, and the screens use sample data:

| Use case | Related views | Design focus |
|---|---|---|
| **CU-01 - Sign in with ClaveÚnica** | Welcome; simulated external identification | Present the application, represent the external identification step with fictional data, and offer options to continue, cancel, or consult sign-in help. |
| **CU-02 - Consult my surgical waiting status** | My surgery; detailed surgery status | Summarize the surgical case, identify the current stage, and explain recorded institutional updates and postponements. |
| **CU-03 - Consult my surgery requirements** | Preparation; requirement details | Distinguish pending, received, and validated requirements, and explain what to provide, how to deliver it, and the reported deadline. |
| **Consult institutional support** | Institutional help; contact channels; in-person attention | Identify the available contact channels and consult reported location and opening hours before visiting the hospital. |

The **home screen** connects the two consultation paths through **Mi cirugía** and **Mis documentos**. Contextual action buttons, back controls, and help links guide the patient between summaries, details, preparation information, and institutional support.

**Access and home**

![Mobile wireframes showing welcome with ClaveÚnica access, simulated external identification, and home with surgery and document consultation options](docs/wireframes/01-access-and-menu.png)

The access sequence runs from **Bienvenida** to **ClaveÚnica simulada** and **Inicio**. The external identification view represents an academic simulation using fictional data and provides **Continuar** and **Volver** actions; it does not request real credentials. The home view presents the two main consultation options.

**Surgical overview and waiting history**

![Surgery wireframes showing the procedure summary, current waiting stage, and detailed timeline with admission, postponement, institutional review, and information still to be reported](docs/wireframes/02-surgery-status.png)

**Mi cirugía** summarizes the procedure, specialty, reference hospital, and admission date, followed by a waiting-record overview. **Ver Detalles** opens **Estado de mi cirugía**, which expands the record into a timeline of institutional events, including the reason for a registered postponement and the next communicated action. **Ver Pendientes** connects the detailed status with preparation requirements.

**Preparation and requirement instructions**

![Preparation list with pending, received, and validated requirements, alongside a validated prior evaluation with no new delivery or deadline reported](docs/wireframes/03-preparation-and-requirement.png)

**Preparación** lists documents and requirements with their status and latest update. **Detalles** opens a requirement's instructions. The preparation list is read-only; its symbols communicate institutional status. **Detalle del requisito** explains what is needed, where or how to submit it, and the deadline when reported. The validated example confirms that the hospital accepted the requirement, without confirming full clinical preparation or a surgery date. It also indicates that no new delivery is required and that the institution has not reported a deadline.

**Institutional help and contact options**

![Institutional support wireframes showing hospital help, phone, email and in-person contact options, and in-person attention with unavailable address, map and opening hours](docs/wireframes/04-institutional-support.png)

**Ayuda institucional** introduces support for questions about the waiting process and requirements. **¿Cómo quieres contactarnos?** presents phone, email, and in-person channels. **Atención presencial** shows the location and opening hours when reported by the institution; the illustrated state identifies unavailable information, disables the map action, and asks the patient to confirm the details before travelling.

To see all ten screens, open the [complete wireframes document (PDF)](docs/wireframes.pdf). It includes simulated ClaveÚnica identification, the main menu, surgery summaries and detailed status, preparation and requirement details, institutional help, contact options, and in-person attention.

**View the low-fidelity wireframes in Figma**

These wireframes use sample information to document the proposed screen structure and consultation experience.

#### 2.4.2 Interface Evolution

The interface design evolved from **hand-drawn sketches** into **low-fidelity wireframes in Figma**. The sketches explored two core journeys: reviewing the surgical waiting process and consulting the documents and requirements needed for preparation. The digital versions refine the information hierarchy, status labels, and actions connecting each summary with its detail.

**Surgical overview and waiting status**

The initial sketch placed a large surgical illustration beside boxes for the specialty and elapsed waiting time, followed by a horizontal process overview. In the Figma wireframes, the case information is grouped into a compact card containing the procedure, specialty, reference hospital, and admission date. The waiting-record overview identifies the current stage and provides access to the detailed status. The existing surgery export below shows both views together.

<table>
  <tr>
    <th>Hand-drawn sketch</th>
    <th>Evolution</th>
    <th>Low-fidelity wireframes in Figma</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/wireframes/sketch-surgery-status.jpg" alt="Initial paper sketch of the My surgery summary and the detailed surgical status timeline" width="400">
    </td>
    <td align="center">→</td>
    <td align="center" width="50%">
      <a href="docs/wireframes/02-surgery-status.png"><img src="docs/wireframes/02-surgery-status.png" alt="Figma low-fidelity surgery summary and detailed waiting timeline with institutional events and next-step actions" width="400"></a>
    </td>
  </tr>
</table>

The vertical timeline proposed in the sketch is retained in **Estado de mi cirugía**. Its digital version adds explicit event names, dates, a postponement reason, and the next communicated action. The summary and detailed history remain separate views, connected through **Ver Detalles**. **Ver Pendientes** leads to preparation requirements, where the patient can open a requirement's detail and consult help.

**Preparation and requirement details**

The preparation sketch introduced a document list with checkbox-style indicators and a separate detail view. The Figma version makes the meaning of these indicators explicit through **Pendiente**, **Recibido**, and **Validado** labels, together with an update date for each item. The list displays institutional status, while **Detalles** provides access to the requirement instructions.

<table>
  <tr>
    <th>Hand-drawn sketch</th>
    <th>Evolution</th>
    <th>Low-fidelity wireframes in Figma</th>
  </tr>
  <tr>
    <td align="center" width="50%">
      <img src="docs/wireframes/sketch-preparation-requirements.jpg" alt="Initial paper sketch of the preparation document list and requirement detail with what is needed, location, and important information" width="400">
    </td>
    <td align="center">→</td>
    <td align="center" width="50%">
      <img src="docs/wireframes/03-preparation-and-requirement.png" alt="Figma low-fidelity preparation list with explicit document states and the detail of a validated evaluation" width="400">
    </td>
  </tr>
</table>

The detail view develops the sketch's **¿Qué necesito?** and **¿Dónde?** areas into labeled information about the requirement, its delivery channel, and its deadline. The illustrated validated evaluation explains that the hospital accepted the requirement, that no new delivery is needed, and that a deadline has not been reported. Return and help buttons complete the route between the document list and its instructions.
