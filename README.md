# BriefReady — Fork in the Brief

A React + Vite frontend prototype for turning unclear client requests into evidence-backed project briefs.

## Run locally

1. Install Node.js LTS.
2. Open this folder in VS Code.
3. Open Terminal in the project folder and run:

   ```bash
   npm install
   npm run dev
   ```

4. Open the localhost URL printed by Vite.

## Included

- Login / sign-up demo screen and logout
- Dashboard and project creation
- Rule-based ambiguity detection and highlighted source phrases
- Multiple interpretations per phrase and custom interpretations
- Evidence-required confirmation for ambiguous requirements
- Deliverable checklist generated from confirmed forks
- Client clarification message generator and clipboard copy
- Final brief preview, copy and text-file export
- Local browser storage for demo user and projects
- Responsive layout and animated UI

## Important prototype note

Authentication is a local demo flow, not production account security. Project data is stored in the current browser's localStorage. The analyzer uses a small editable dictionary of vague phrases and simple missing-detail checks; it does not call an external AI service or send client text anywhere.
