# 🌊 Navy Undersea Cable Repair & ROV Mission AI Agent

### AI-Powered Underwater Fault Intelligence | Autonomous Mission Planning Simulation | Human-in-the-Loop Safety

<p align="center">
  **Turning Undersea Cable Fault Signals into Safety-Reviewed ROV Mission Plans**
</p>

---

## 🚀 Project Vision

Undersea communication cables are critical infrastructure connecting countries, businesses, and digital services. Detecting cable faults and coordinating underwater inspection or repair missions requires careful analysis of sensor information, marine conditions, and remotely operated vehicle (ROV) readiness.

This project explores how **AI agents and workflow automation** can support that process.

Built with **n8n, Google Gemini, and JavaScript**, this system simulates an intelligent mission-support pipeline that receives fault alerts, validates operational information, evaluates safety conditions, generates mission-planning recommendations, and routes decisions for human review.

The goal is not simply to automate tasks, but to demonstrate how multiple intelligent and safety-focused workflow stages can work together.

## 🧠 Intelligence Behind the System

The workflow is organized into interconnected decision layers.

| Intelligence Layer | Responsibility |
|---|---|
| Fault Intelligence | Receives and interprets incoming cable fault alerts |
| Data Integrity | Checks sensor information for completeness |
| Marine Safety | Evaluates marine-zone status before planning |
| ROV Readiness | Checks battery, tether, and system status |
| Mission Intelligence | Uses Gemini to generate structured mission recommendations |
| Safety Critic | Reviews the proposed mission for missing information and risks |
| Human Oversight | Routes decisions for authorized human review |
| Mission Memory | Records mission decisions and workflow history |

## ⚙️ System Architecture

**01 — Fault Alert Intake**

Receives undersea cable fault information through an n8n webhook.

**02 — Sensor Validation**

Checks required fault data, including depth, cable marker, water pressure, and tracking information.

**03 — Marine Zone Guardrail**

Evaluates marine-zone status. Unknown or incomplete conditions are treated conservatively.

**04 — ROV Telemetry Assessment**

Evaluates ROV identification, battery level, tether status, and system readiness.

**05 — Mission Input Preparation**

Combines fault information and available marine telemetry into structured planning inputs.

**06 — AI Mission Planner**

Uses Google Gemini to generate a structured mission-planning proposal, including risk level, missing information, safety concerns, and recommended decisions.

**07 — Independent Safety Review**

A Safety Critic evaluates the AI-generated proposal and identifies conditions requiring additional review.

**08 — Human Approval & Revision**

Introduces a human review stage and a controlled mission revision process.

**09 — Mission Reporting & History**

Generates a mission report and records workflow history using Google Sheets.

## 🔄 Decision Pipeline

```text
UNDERSEA CABLE FAULT ALERT
            |
            v
     SENSOR VALIDATION
            |
            v
    MARINE ZONE CHECK
            |
            v
      ROV READINESS
            |
            v
   MISSION INPUT PREPARATION
            |
            v
    GEMINI AI MISSION PLANNER
            |
            v
       SAFETY CRITIC
            |
            v
      HUMAN REVIEW
            |
            v
   REVISION / FINAL DECISION
            |
            v
    MISSION REPORT & HISTORY
```

## 🛠️ Technology Stack

- **Workflow Orchestration:** n8n
- **AI Reasoning:** Google Gemini
- **Programming:** JavaScript
- **Data Exchange:** JSON and Webhooks
- **Mission History:** Google Sheets
- **Decision Processing:** IF nodes and Code nodes
- **Human-in-the-Loop:** Webhook-based review

## 🔐 Safety-First Design

Safety is a core design principle rather than an afterthought.

- Incomplete sensor data should not silently pass validation.
- Unknown marine-zone conditions should trigger a conservative decision.
- ROV readiness is checked before mission planning proceeds.
- AI-generated recommendations are subject to a separate safety review.
- Human oversight is included for decisions requiring approval.
- Mission history provides a record of workflow decisions.

**AI supports decision-making; it does not replace qualified marine engineers or operational authorities.**

## 🎯 What This Project Demonstrates

This project showcases practical experience with:

- Multi-stage AI agent workflow design
- Conditional decision-making and validation
- LLM integration with structured outputs
- Safety guardrails for AI-assisted systems
- Human-in-the-loop approval architecture
- Workflow state and mission history management
- Integration of automation with external services

## 📁 Repository Structure

```text
navy-undersea-cable-repair-rov-ai-agent/
│
├── README.md
├── workflow/
│   └── navy-undersea-cable-repair.json
│
└── docs/
    └── PROJECT_ARCHITECTURE.md
```

*The structure above is a suggested organization for the repository.*

## 🚧 Project Status

**Educational prototype — workflow simulation**

The system demonstrates an AI-assisted mission-support architecture. It does not connect to verified live subsea infrastructure or authorize real ROV operations.

Real-world deployment would require validated marine data, engineering verification, cybersecurity controls, qualified operators, and all applicable operational approvals.

---

## 🌐 The Bigger Idea

The future of critical infrastructure management will involve more than isolated AI models.

It will require intelligent systems that can:

**Observe → Validate → Reason → Evaluate → Escalate → Record**

This project is an exploration of that approach, combining AI reasoning, workflow automation, and human oversight to support complex underwater infrastructure operations.

---

*Designed and developed as an AI automation and mission-planning simulation project.*




## 📸 Workflow Screenshot

![Navy Undersea Cable Repair & ROV Mission AI Agent Workflow](navy-undersea-cable-repair-rov-mission-workflow.png)
