# prereq.me

## Pitch

Self-directed learning is hard, in part because you don't know what you don't know. Even worse, when you find something to learn, it often relies on other ideas you don't understand, making it hard to know where to begin. prereq.me provides guidance: concepts you can learn are organized into a graph, allowing you to clearly see what there is to learn and progressively expand the boundaries of your knowledge.

(Note: the purpose of prereq.me is not to store *explanations* of concepts; it's just to show what concepts are out there and how they're related. It might recommend ways to learn those concepts, but it's mainly a way to organize and scaffold self-directed learning.)

## Team Members
- Matthew Bailey
- Austin Beckstead
- Jordan Johns
- Shayla McMillan
- Andrew Slade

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

## Requirements

### Phase 1: Prototype Demo

* **Static Rendering:** Render a pre-defined, hard-coded knowledge tree structure.
* **Data Architecture:** Define and document the core data model.
* **Visual Design:** Establish basic visual hierarchy and layout.


### Phase 2: Work-in-Progress Demo

* **Dynamic Rendering:** Generate tree structures from data inputs.
* **Node Management:** Implement "Add Node" functionality with parent-child relationships.
* **Relationship Mapping:** Create forward edges between nodes to represent dependencies/prerequisites.
* **Interactivity:**
    * Basic node selection and visual highlighting.
    * Simple navigation between tree levels.


### Phase 3: Final Demo

* **Polished UI:**
* **Advanced Graph Logic:** Implementation of back and side edges
* **Data Searching:**
    * Global search across all node titles.
    * Filtering and sorting capabilities based on node properties.


### Future Potential

* **Persistence:** User authentication and persistent accounts to save progress.
* **Personalization:** Create and manage personal subgraphs or custom views.
* **Insights:** Analytics on learning paths and completion rates.
* **AI Integration:** AI-suggested learning paths based on user goals.
* **Ecosystem:** * Integration with external learning resources.
    * Import/export functionality (JSON/Markdown).
    * Version history or undo/redo
* **Features for Taking Over the World**


### Omissions

* Multi-user collaboration features.
* Sharing personal graphs with other users.
* Dumb features

## Charts
- [Gantt Chart](https://docs.google.com/spreadsheets/d/1FydvWiDn6UE_P3r6Iz5LA2uHNu1LX28mVkeg68KqOYc/edit?usp=sharing)
- PERT Chart 
![PERT Chart](https://github.com/user-attachments/assets/a0facbf8-ff34-4270-a512-078e21bfe6eb)
<br> (Units: team hours)

## Architecture
- [Arch & Design Document](https://docs.google.com/document/d/1rmqEatOEtBXy3PHaXjQyTJzCYz8RtdoGr0EWDHX7hIY/edit?usp=sharing)

## Test/SQA
- [Test plan and spec](https://docs.google.com/document/d/1BVZXEOhEWQ_wfVONArBl0TunPu-LujslV88vdqKbWTg/edit?usp=sharing)

## Status Reports 
- Status Report 1 - dropped
- [Status Report 2](https://byu-my.sharepoint.com/:x:/g/personal/austi314_byu_edu/IQAY7norRLmsQ6jX_B1q2QnHAXsimpTtkZtG7ZWavLZEak4?e=hFgLAv)
- [Status Report 3](https://1drv.ms/x/c/db851d98839634b6/IQBUpQ2y85RNRpR99LMeXISgAZMglrMQwgdJkJvBrl933K4)
- [Status Report 4](https://1drv.ms/x/c/db851d98839634b6/IQASmos1ezvLRpXsTkd4SpD-AcXYyJ7_NVIg4sIcxxcHOo4)
- [Status Report 5](https://1drv.ms/x/c/db851d98839634b6/IQCqE32ya9GTQ7Q9sf53pkXaAQUSUblY7YbgQYdOv34MdFo)
- [Status Report 6](https://1drv.ms/x/c/db851d98839634b6/IQCE0lhdLtSHRL9ER_hO7NV9AVCJ0Oa1GpzonqgEEjqtYbI)
- [Status Report 7](https://1drv.ms/x/c/db851d98839634b6/IQAFCMrD_RCCQpdYmqFqErknAa4Fk9XarzbXalj2kCn71VU)
- [Status Report 8](https://1drv.ms/x/c/db851d98839634b6/IQCrpbpb-GoCR7CA9so68NBLARelOtOU6SlNjAO78yzwCdA)
- [Status Report 9](https://1drv.ms/x/c/db851d98839634b6/IQB1r5fctIhtS5Ob3HfU-gZHARnFyz2LLbMfVao9SFNTfKE)
- [Status Report 10](https://1drv.ms/x/c/db851d98839634b6/IQBsQFWnEU5rSYFaP0e0woZtAVl9iBZTmAbpkgzjg8534Sw)