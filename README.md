# PROJECTINTEL TITAN v0.6 
### Simulation Lab + Evidence and Decision Assurance Edition

**An independent IT project management simulation, delivery intelligence and decision assurance platform.**

PROJECTINTEL TITAN is a locally operated project management learning and evaluation environment designed to explore project delivery, schedule analysis, risk management, governance, evidence validation and controlled Jira actions.

It combines synthetic enterprise project scenarios with deterministic analysis, configurable governance controls and optional AI-assisted decision support.

> **Project disclaimer:** PROJECTINTEL TITAN is an independently developed learning and evaluation project. It is not commissioned, sponsored, approved or endorsed by JERA or any other organisation. References to enterprise project scenarios are illustrative. All demonstration project data is synthetic.

---

## 1. Project Overview

PROJECTINTEL TITAN v0.6 provides a simulated enterprise project environment for exploring how project information can be assessed, monitored and translated into structured delivery decisions.

The platform focuses on three core principles:

- **Evidence-based delivery:** decisions should be supported by identifiable project information.
- **Controlled project actions:** proposed changes should be reviewed and authorised before execution.
- **Transparent analysis:** calculations, assumptions, limitations and recommendations should be distinguishable.

The application is designed for local learning, experimentation and software development. It is not a replacement for a production project management platform.

## 2. System Architecture

The following diagram illustrates the conceptual architecture and main functional relationships of PROJECTINTEL TITAN.

![PROJECTINTEL TITAN Architecture](https://raw.githubusercontent.com/arsalkahn/PROJECTINTEL-TITAN/main/titan-architecture.png)

*Conceptual architecture illustration based on the documented project capabilities. It is not a verified source-code dependency or deployment diagram.*

## 3. Dashboard Screenshots

The following screenshots show the local PROJECTINTEL TITAN v0.6 simulation environment.

### 3.1 Dashboard Overview

The main project command centre, presenting project metrics, delivery findings and management information.

![PROJECTINTEL TITAN Dashboard Overview](https://raw.githubusercontent.com/arsalkahn/PROJECTINTEL-TITAN/main/dashboard-overview.png)

### 3.2 Simulation Lab

The synthetic project simulation and evaluation environment, supporting scenario generation and benchmark analysis.

![PROJECTINTEL TITAN Simulation Lab](https://raw.githubusercontent.com/arsalkahn/PROJECTINTEL-TITAN/main/Simulation%20Lab.png)

### 3.3 Risk and Decisions

The risk and decision management interface for reviewing project risks, responses and recorded decisions.

![PROJECTINTEL TITAN Risk and Decisions](https://raw.githubusercontent.com/arsalkahn/PROJECTINTEL-TITAN/main/Risk%20%26%20Decisions.png)

---

## 4. Key Capabilities

### 4.1 Project Overview

Provides a central dashboard for reviewing project information, including:

- Visible project issues.
- Completed and open work.
- Overdue items.
- Open blocking links.
- Missing due dates.
- Delivery findings.
- Changes between available snapshots.

The Overview also includes graphical summaries of delivery status, delivery health and issue status distribution.

### 4.2 Simulation Lab

Provides a synthetic project simulation environment for generating and evaluating project scenarios.

The documented demonstration scenario includes:

| Component | Synthetic quantity |
|---|---:|
| Work items | 100 |
| Epics | 7 |
| Delivery tasks | 58 |
| Risks | 20 |
| Change requests | 5 |
| Milestones | 10 |
| Illustrative project budget | £1.25 million |
| Illustrative duration | 12 months |

The scenario is configurable and intended for controlled experimentation.

### 4.3 Delivery Planner

Supports structured delivery planning and the generation of proposed project tasks.

It provides a way to explore how project objectives can be translated into delivery activities and potential work items.

### 4.4 Critical Path and Scenario Analysis

Supports schedule analysis and scenario comparison.

The documented functionality includes:

- Activity duration analysis.
- Early and late schedule calculations.
- Float analysis.
- Critical activity identification.
- Scenario comparisons.
- Schedule impact assessment.

Results depend on the supplied activity relationships, durations and assumptions.

### 4.5 Risk and Decision Management

Provides structured risk and decision records.

Capabilities include:

- Risk descriptions and ownership.
- Likelihood and impact assessment.
- Risk scoring.
- Response planning.
- Trigger identification.
- Decision rationale.
- Decision ownership.

### 4.6 AI Specialists

Provides an interface for AI-assisted project review and decision support.

AI-generated outputs are advisory and should not be treated as independently verified project facts or automatic authorisations.

Deterministic analysis and fallback behaviour are available for supported review functions.

### 4.7 Jira Actions

Includes an optional Jira integration for controlled project actions.

Documented capabilities include:

- Proposed issue creation.
- Issue linking using Blocks relationships.
- Approval-controlled action execution.
- Role-based authorisation checks.
- Action previews.
- Evidence and confirmation requirements.

The integration is deliberately restricted in scope. It does not provide unrestricted Jira administration, project creation, user creation or workflow creation.

### 4.8 Earned Value Management

Includes synthetic earned value calculations using supplied project inputs.

The module supports exploration of:

- Planned Value (PV).
- Earned Value (EV).
- Actual Cost (AC).
- Budget at Completion (BAC).
- Cost and schedule performance indicators.

Results depend on the quality and completeness of the supplied inputs.

### 4.9 Knowledge

Provides a project knowledge interface for retrieving relevant information within the local application environment.

### 4.10 Authority and Controls

Provides local governance controls designed to demonstrate controlled project actions.

Documented controls include:

- Role-based action permissions.
- Approval requirements.
- Daily write limits.
- Protected issue settings.
- Allowed assignees and priorities.
- Emergency stop controls.
- Action records and audit-style history.

These controls are local application safeguards, not an enterprise identity management or independently authenticated approval service.

### 4.11 Connection

Provides the interface for configuring the optional Jira connection and accessing the available project data.

---

## 5. Evidence and Decision Assurance

Evidence and decision assurance is a central design principle of PROJECTINTEL TITAN.

The platform explores how project findings and proposed actions can be separated into identifiable stages:

1. **Data retrieval:** obtain the available project information.
2. **Evidence assessment:** assess the supplied information using defined checks.
3. **Analysis:** identify potential delivery, schedule and risk concerns.
4. **Recommendation:** present findings and proposed responses.
5. **Authorisation:** apply the configured approval requirements.
6. **Execution:** perform supported actions only after the required controls.
7. **Review:** inspect the available action records and updated project information.

The platform is intended to encourage traceable and controlled project decision-making.

---

## 6. Technical Environment

PROJECTINTEL TITAN is a locally operated web application.

The documented technology components include:

| Component | Technology |
|---|---|
| Application backend | Python |
| User interface | HTML |
| Styling | CSS |
| Client-side functionality | JavaScript |
| Data storage | Local database |
| Optional external integration | Jira REST API |
| AI-assisted review | Optional AI integration |

The application is designed to run locally through a browser connected to the Python application.

---

## 7. Running the Application

### Prerequisites

- Python installed on your computer.
- The PROJECTINTEL TITAN project files.
- A supported desktop web browser.

### Launch

1. Download or clone the repository.
2. Extract the project files if downloaded as a ZIP archive.
3. Open the project directory.
4. Follow the applicable dependency installation instructions.
5. Start the Python dashboard application.

The main application entry point is:

`dashboard.py`

The local dashboard is accessed through the address displayed by the application when it starts, typically a localhost address.

**Note:** Optional integrations may require additional configuration and credentials. Never publish API tokens, passwords or private access codes in a public repository.

---

## 8. Testing and Evaluation

The project includes a synthetic evaluation environment and deterministic benchmark checks.

The documented benchmark approach compares expected synthetic issue keys and relationships with the results of defined analysis checks.

The evaluation environment also supports synthetic schedule and financial calculations using supplied inputs.

Some integration testing has been conducted using mocked Jira responses.

**Testing limitations:**

- Mocked integration testing is not equivalent to validation against a live Jira tenant.
- Synthetic benchmark results do not demonstrate performance on real enterprise project data.
- No independent enterprise deployment or production acceptance has been established.
- No claim of production readiness is made.

---

## 9. Security, Governance and Limitations

PROJECTINTEL TITAN v0.6 is a local learning and evaluation build.

Important limitations include:

- It is not a production-ready enterprise project management system.
- Local role-code protection is
