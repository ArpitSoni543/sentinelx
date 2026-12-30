# SentinelX

**Intelligent Infrastructure & Cybersecurity Command Centre**

SentinelX combines two complementary engines in one responsive dashboard:

- **AccessShift 2.0:** campus digital-twin view, accessible route monitoring, infrastructure status, disruption simulation, and constrained classroom/resource reallocation concepts.
- **AgentShield:** cybersecurity risk signals, suspicious-activity triage, explainable alerts, and incident evidence workflows.
- **Unified command centre:** shared incident queue, priority activity, status metrics, and a common detect → assess → recommend → verify workflow.

## Run locally
Open `index.html` in a modern browser. No build step or dependencies are required.

## Publish with GitHub Pages
1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select **main** and **/(root)**, then save.
4. Wait for GitHub Pages to publish the site. The URL will be shown in the Pages settings.

## Prototype limitations
This repository currently contains a front-end demonstration with fictional sample data. The map, metrics, alerts, and simulation are illustrative. It does not connect to live campus infrastructure, banking systems, or security telemetry. Production use requires authenticated data integrations, a backend API, access controls, audit logging, validated models, and human approval for consequential actions.

## Stack
Vanilla HTML, CSS, and JavaScript for a lightweight static GitHub Pages prototype. A future backend can use FastAPI, PostgreSQL, NetworkX, and an optimization solver for routing and room allocation.
