# PROJECTINTEL / TITAN v0.6

### IT Project Command Centre | Simulation Lab & Decision Assurance

An independent software development project exploring AI-assisted IT project management, delivery monitoring, analytical reporting, and evidence-based decision support.

PROJECTINTEL TITAN is a locally running project management simulation and evaluation environment. It brings together project delivery concepts, analytical tools, risk management, and governance controls in one dashboard.

**Project status:** Local learning and evaluation build — not a production-ready project management system.

---

## 1. Project Overview

TITAN uses a fictional CRM transformation scenario to explore how project teams can organise, monitor, and assess complex IT delivery environments.

The simulation generates a structured project environment containing 100 synthetic work items.

### Demonstration project data

| Project component | Quantity |
|---|---:|
| Project epics | 7 |
| Delivery tasks | 58 |
| Risks | 20 |
| Change requests | 5 |
| Milestones | 10 |
| **Total work items** | **100** |

Defaults:
- Configurable synthetic budget: £1.25 million
- Planning horizon: 12 months
- Offline simulation, SVG donut and vertical column charts, and deterministic benchmark checks
![Dashboard Overview](dashboard-overview.png)

![Simulation Lab](Simulation%20Lab.png)

![Risk and Decisions](Risk%20%26%20Decisions.png)

---

## 2. Quick Start & Tests

```bash
# Windows launcher
START.cmd

# Or run directly
py -3 dashboard.py

# Run unit tests (120 tests in v0.6)
py -3 -m unittest discover -v
