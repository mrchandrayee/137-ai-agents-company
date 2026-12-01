# 137 AI Agents — Company OS

A responsive React/Vite reconstruction of the dashboard shown in the supplied 47.7-second video.

## What the video visibly supports
- 137 AI agents arranged across seven departments: Sales (22), Deals (24), Marketing (23), Customer (14), Operations (19), Back Office (18), Intelligence (17).
- Connected inputs/tools shown include CRM, Calendar, Team chat, Payments and Calls.
- A human approval layer ("Needs your yes") for selected actions.
- Illustrative scoreboard values: $184k pipeline, $41.2k cash in, 212 tickets closed, 9 calls booked, 14 posts out, 3,906 agent runs.
- Agent activity feed and documented workflow files.
- The video shows workflow names such as list-building, fit-scoring, cold-email-drafting, meeting-booking, proposal-generation, forecasting, invoice-generation, collections and budget-tracking.

## Run locally
Requires Node.js 18+.
```bash
npm install
npm run dev
```
Open the local URL printed by Vite (normally http://localhost:5173).

## Production build
```bash
npm run build
npm run preview
```

## Implemented interactions
- Switch sidebar workspace views.
- Search the visible agent directory.
- Select an agent and inspect its description.
- Queue a demo manual run (updates activity feed).
- Pause/resume the orchestration status.
- Review simulated approval queue items.
- Expand the agent directory.

## Accuracy / limitations
This is a screen-based reconstruction, not extraction of the original source code. The video does not expose the original implementation, API contracts, database schema, real agent prompts, integrations or credentials. Dashboard metrics are labeled as illustrative and all agent activity is local demo state. Backend execution, persistent storage, authentication and live integrations are not implemented.
