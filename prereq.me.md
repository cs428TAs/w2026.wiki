# prereq.me

## Pitch

Self-directed learning is hard, in part because you don't know what you don't know. Even worse, when you find something to learn, it often relies on other ideas you don't understand, making it hard to know where to begin. prereq.me provides guidance: concepts you can learn are organized into a graph, allowing you to clearly see what there is to learn and progressively expand the boundaries of your knowledge.

(Note: the purpose of prereq.me is not to store *explanations* of concepts; it's just to show what concepts are out there and how they're related. It might recommend ways to learn those concepts, but it's mainly a way to organize and scaffold self-directed learning.)

## Team Members
- Andrew Slade
- Austin Beckstead
- Jordan Johns
- Matthew Bailey
- Shayla McMillan

## Organization Chart
<img width="720" height="596" alt="Screenshot 2026-01-27 at 10 33 46 PM" src="https://github.com/user-attachments/assets/4fe78722-d817-459e-960e-42489e77ee8c" />

## Responsibilities
| Role | Activites / Deliverables | Gatekeeper Authority | Management / Communication Lines |
| :--- | :--- | :--- | :--- |
| Project Manager | <ul><li>Create project timeline </li> <li> Divide high-level goals into tasks </li><li> Identify blockers </li><li> Complete progress reports </li><li> Assist other roles </li> | <ul><li> Final approval on feature completions and product deployments </li></ul> | <ul><li> Chief Architect: Align design with timeline, ensure design consistency </li><li> Engineers: Set task priorities and track progress </li><li> QA/DevOps: Coordinate releases </li> |
| Chief Architect | <ul><li>Design and document overall architecture</li><li>Perform code and architecture review</li><li>Support engineers with implementation</li></ul> | <ul><li>Authority to determine tech stack</li><li>Authority to make and reject architectural decisions</li></ul> | <ul><li>Project Manager: Communicate technical constraints and effort estimates</li><li>Engineers: Communicate architecture, coordinate frontend and backend, contribute code</li><li>QA/DevOps: Propose deployment architecture and infrastructure requirements</li></ul> |
| QA/DevOps | <ul><li> Maintains CI/CD pipelines, testing frameworks, and cloud infrastructure </li><li> Executes manual and automated regression tests </li></ul> | <ul><li> Authority to block releases due to quality issues or failing tests </li></ul> | <ul><li>Project Manager: Reports on bug metrics, testing progress, and release readiness</li><li>Chief Architect: Collaborates to validate security requirements</li><li>Frontend/Backend Engineers: Logs defects for resolution and troubleshoots build/deployment failures</li></ul> |
| Frontend Engineer |<ul><li>Develops and maintains frontend code</li></ul> | <ul><li>Makes decisions about frontend implementation</li></ul> | <ul><li>Project Manager: Updates PM on priorities and progress</li><li>Chief Architect: Collaborates to meet design and architectural specs</li><li>QA/DevOps: Coordinates to verify functionality, resolve issues, and support deployment</li><li>Backend Engineer: Communicates to connect frontend and backend code</li></ul>|
| Backend Engineer |<ul><li>Builds and maintains backend services and APIs</li></ul> | <ul><li>Decides backend design and data models</li></ul> | <ul><li>Project Manager: Shares progress and priorities</li><li>Chief Architect: Aligns with architecture</li><li>QA/DevOps: Supports testing and deployment</li><li>Frontend Engineer: Coordinates API and data needs</li></ul>|