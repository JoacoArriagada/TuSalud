# Tu Salud

**ICC612 - User Experience Design | 2026/2**

Tu Salud is a mobile application concept that supports adult patients and authorized caregivers during a prolonged surgical waiting period in Chile. The project focuses on helping people understand the information provided by their healthcare institution, keep track of pending requirements, and recognize when they need to act or continue waiting.

This repository documents the current UX design work: the project introduction, Value Proposition Canvas, and three Persona Canvases.

## Index

- [1. Introduction](#1-introduction)
  - [1.1 The problem](#11-the-problem)
  - [1.2 Our solution](#12-our-solution)
  - [1.3 Team and roles](#13-team-and-roles)
- [2. UXD design process](#2-uxd-design-process)
  - [2.1 Strategy Plane](#21-strategy-plane)
    - [2.1.1 Value Proposition Canvas](#211-value-proposition-canvas)
    - [2.1.2 Persona Canvas](#212-persona-canvas)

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

The current documentation focuses on the **Strategy Plane**, where the team connects the intended value of Tu Salud with the needs, difficulties, and contexts of its users. The Value Proposition Canvas and Persona Canvases provide the initial foundation for these design decisions.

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

![Tu Salud Value Proposition Canvas: user jobs, pains and gains connected with proposed features, pain relievers and gain creators](docs/value-proposition-canvas.png)

*Value Proposition Canvas for Tu Salud. The original visual artifact is in Spanish.*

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

![Persona Canvas 1: Gesvan Nualart, an older patient with very basic mobile skills who needs clear status and requirement information](docs/persona-canvas-01.png)

**Persona 2 - Camila Soto**

Camila represents the coordination needs of an authorized family caregiver. Her canvas highlights balancing work with support for her mother, following pending tasks, and seeking clarification from the hospital when a problem remains unresolved.

![Persona Canvas 2: Camila Soto, an authorized caregiver who coordinates information, documents, appointments and transport for her mother](docs/persona-canvas-02.png)

**Persona 3 - Mario Choquehuanca**

Mario represents a patient whose waiting experience is affected by work commitments and the cost of obtaining unclear information. His canvas focuses on preparing requirements, retaining orders and results, and arranging work leave when an appointment is confirmed.

![Persona Canvas 3: Mario Choquehuanca, a working patient who needs confirmed information to prepare requirements and organize work leave](docs/persona-canvas-03.png)

*The Persona Canvases are preserved in their original Spanish-language exports.*

Together, the profiles guide Tu Salud toward a clear and accessible experience: patients need to understand their own situation, caregivers need to coordinate support with authorization, and working users need reliable information to plan their next action.
