# Reasoning Agents Challenge

# 🏗️ EventForge IQ: The AI Operating System for Developer Events

**EventForge IQ** is a multi-agent orchestration platform that transforms a simple natural language brief into a mathematically optimized, conflict-free operational blueprint for technical events.

It replaces the chaotic, error-prone workflows of spreadsheets, late-night messages, and manual scheduling by utilizing a swarm of AI agents to solve constrained optimization problems in real-time.

---

## ⚠️ Synthetic Data Disclaimer

**This project uses 100% synthetic data.** All participant profiles, sponsor contracts, venue capacities, volunteer burnout metrics, and logistical constraints (e.g., hardware prize shipping logs) are entirely fictional and generated for demonstration purposes. **No personally identifiable information (PII), real customer data, or live credentials are used in this repository.**

---

## 🎯 The Problem

Managing a 130+ person technical event requires balancing conflicting variables:

* **Space:** Fitting attendees, sponsors, and mentors into finite venue rooms.
* **Compliance:** Honoring strict sponsor contracts (e.g., unopposed keynote times).
* **Human Capital:** Scheduling volunteer shifts without inducing burnout.
* **Logistics:** Tracking milestone deadlines, like ensuring high-value hardware prizes clear customs before the closing ceremony.

When a variable changes—like rescheduling an event to the 5th of the month or a sponsor dropping out—human organizers struggle to calculate the cascading logistical impacts.

## 💡 The Solution

EventForge IQ operates on a **Planner-Executor-Critic** architecture. Specialized agents negotiate with one another, utilizing Microsoft's core intelligence layers (Foundry IQ, Fabric IQ, Work IQ) to generate, verify, and automatically repair event blueprints.

### Key Features

* **Constrained Optimization Engine:** Balances budget, physical space, and human availability.
* **Real-Time Scenario Simulator:** Simulates catastrophic event failures (e.g., "Platinum Sponsor Withdraws") and watches the agents collaboratively re-route the schedule.
* **Intelligent Team Formation:** Groups participants based on synthesized skill tags to ensure no team is missing critical technical roles (e.g., balancing Frontend, Backend, and Cloud skills).
* **Evaluation & Telemetry Layer:** Scores every generated blueprint against an internal rubric before presenting it to the user.

---

## 🧠 Multi-Agent Architecture & Microsoft IQ Integration

The system runs on five specialized agents built with the **Microsoft Agent Framework**, each grounded by a distinct Microsoft intelligence layer.

1. **The Architect Agent (Planner) — Powered by Fabric IQ**
* **Role:** The spatial and temporal engine.
* **IQ Integration:** Uses a Fabric IQ semantic ontology to map the mathematical relationships between `Venue Capacity`, `Attendee Volume`, and `Session Duration`.


2. **The Compliance Agent (Executor) — Powered by Foundry IQ**
* **Role:** The legal and financial guardrail.
* **IQ Integration:** Agentically retrieves guidelines from synthetic PDFs (contracts, fire codes) via Foundry IQ to ensure the Architect doesn't violate sponsor agreements or budget caps.


3. **The Operations Commander (Executor) — Powered by Work IQ**
* **Role:** The human capital manager.
* **IQ Integration:** Analyzes synthetic Work IQ signals (historical burnout scores, focus hours, previous shift fatigue) to assign volunteer roles responsibly.


4. **The Risk Verifier (Critic) — The Safety Loop**
* **Role:** Stress-tests the drafted plan by simulating real-world failures (e.g., WiFi bandwidth overload, registration bottlenecks) and forces the Architect to revise the plan.


5. **The Evaluation Agent (Telemetry)**
* **Role:** Grades the final blueprint on a 1-100 scale for Sponsor ROI, Volunteer Utilization, and Schedule Efficiency.



### 🗺️ System Flow Diagram

```mermaid
graph TD
    User([User Prompt: "Plan a 24hr Hackathon for 130 students on the 5th"]) --> Orchestrator
    
    subgraph Phase 1: Planning & Constraints
        Orchestrator --> Architect[Architect Agent]
        Architect <--> FabricIQ[(Fabric IQ: Semantic Models)]
        Architect --> Compliance[Compliance Agent]
        Compliance <--> FoundryIQ[(Foundry IQ: Synthetic Rulebooks)]
    end
    
    subgraph Phase 2: Execution & Human Capital
        Compliance --> Commander[Operations Commander]
        Commander <--> WorkIQ[(Work IQ: Burnout & Shifts)]
        Commander --> TeamBuilder[Team Formation Agent]
    end
    
    subgraph Phase 3: The Critic Loop
        TeamBuilder --> Verifier[Risk & Verifier Agent]
        Verifier -- "Risk Detected: Hardware Shipment Delay" --> Architect
        Verifier -- "Plan Clean" --> Evaluator[Evaluation Agent]
    end
    
    Evaluator --> UI[Live Orchestration Dashboard]

```

---

## 📂 Repository Structure

```text
EventForge-IQ/
├── agents/                     # Core agent logic
│   ├── architect_agent.py      # Spatial & temporal planner
│   ├── compliance_agent.py     # Rule and budget enforcement
│   ├── commander_agent.py      # Volunteer & engagement mapping
│   ├── verifier_agent.py       # The Critic loop
│   └── evaluator_agent.py      # Scoring and telemetry
├── data/                       # Grounding Data (100% Synthetic)
│   ├── fabric_ontology/        # JSON: Venue spaces, team structures
│   ├── foundry_knowledge/      # PDFs/Markdown: Sponsor contracts, rulebooks
│   └── work_iq_signals/        # JSON: Volunteer burnout scores, focus windows
├── orchestrator/               # Multi-agent workflow execution
│   └── workflow_engine.py      # Microsoft Agent Framework group chat logic
├── ui/                         # Frontend Dashboard
│   └── app.py                  # Streamlit or Next.js interface
├── .env.example                # Template for Azure credentials
├── requirements.txt            # Python dependencies
└── README.md                   

```

---

## 🛠️ Setup & Installation

**Prerequisites:**

* Python 3.10+
* An active Azure Subscription (for Azure AI Foundry & Azure OpenAI)
* GitHub Copilot (used extensively for AI-assisted development of this repository)

**1. Clone the repository:**

```bash
git clone https://github.com/yourusername/EventForge-IQ.git
cd EventForge-IQ

```

**2. Initialize the Virtual Environment:**

```bash
# Windows
python -m venv .venv
.venv\Scripts\activate

# macOS/Linux
python3 -m venv .venv
source .venv/bin/activate

```

**3. Install Dependencies:**

```bash
pip install -r requirements.txt

```

**4. Configure Environment Variables:**
Create a `.env` file in the root directory based on `.env.example`.

```env
AZURE_AI_PROJECT_ENDPOINT="your-endpoint-here"
AZURE_AI_MODEL_DEPLOYMENT="gpt-4o"

```

*(Note: Ensure `.env` is listed in your `.gitignore`. Never commit secrets.)*

**5. Run the System:**

```bash
python ui/app.py

```

---

## 🚀 How to Run the Demo

To evaluate this project, follow this exact flow in the UI:

1. **Initialize the Brief:** Enter: *"Generate an event blueprint for a 130-person AI event taking place on the 5th. Include 3 sponsors, 15 volunteers, and a hardware prize pool."*
2. **Observe the Orchestration:** Watch the Live Orchestration Terminal as the agents retrieve synthetic data and negotiate the timeline.
3. **Trigger the Simulator:** Click the **[Simulate Crisis: Main Venue WiFi Failure]** button.
4. **Watch the Critic Loop:** Observe the Risk Verifier flag the issue, prompting the Architect to dynamically split the attendees into three smaller breakout rooms, while the Compliance agent ensures no sponsor sessions overlap in the new configuration.

---

## 📊 Alignment with Evaluation Criteria

* **Accuracy & Relevance (25%):** Solves a real-world, highly complex enterprise operations problem without generating hallucinations, grounded entirely by Foundry IQ.
* **Reasoning & Multi-step Thinking (25%):** Employs the Planner-Executor-Critic pattern. Agents do not just answer questions; they argue constraints, verify logic, and automatically repair flawed plans.
* **Reliability & Safety (20%):** Utilizes strict evaluation loops. No blueprint is output to the user unless it clears the Evaluation Agent's 90% threshold for safety and budget compliance.
* **Creativity & Originality (15%):** Pivots away from standard "chatbot" entries to create a scalable, autonomous event operating system.
* **User Experience (15%):** Exposes the "thought process" of the AI swarm cleanly via a live terminal UI, making the reasoning visible and easily understandable.

---

*Built for the Microsoft Agents League Hackathon 2026*