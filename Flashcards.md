# Flashcards
## Pitch

Quizlet doesn't let you upload images without a subscription, AnkiWeb is too minimal, I tried Knowt once a year ago and they're still sending me annoying emails. This is a simple flashcard application that allows image uploads alongside terms and definitions.

## Features
- Manage decks (create, read, update, delete)
- Practice flash cards (progress, shuffle, flip, next, previous)

## Potential Features
- Saving decks to your account
- Sharing decks via URL
- Save deck usage and progress

## Team Members
- Mark Brede
- Maxwell Prisbrey
- Jacob Stevenson
- Mona Ueno
- Landon Whitaker

# Source Code
[repository](https://github.com/MaxThePrisberry/flashcards)

# Status reports
- [Weekly Status Report 2 (2/7)](https://docs.google.com/spreadsheets/d/1ky6mtBWv7KRABKhE9XdZ_YXCzFUL30wH/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 3 (2/14)](https://docs.google.com/spreadsheets/d/1z7RDPm3hVmznI-8m8iPVlmrFmRoaC737/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 4 (2/21)](https://docs.google.com/spreadsheets/d/1YTegegPi8p5LLDvvxHmOxHHF8z5_HQI-/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 5 (2/28)](https://docs.google.com/spreadsheets/d/1E_-Eua5L6cWA5ToQ6d3v5LjElzOeBBE8/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 6 (3/7)](https://docs.google.com/spreadsheets/d/1Z0nwGAkNv9WTlwCPzqVNoe6-TLfB1sDL/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 7 (3/14)](https://docs.google.com/spreadsheets/d/1RsOuKkILXnQh4YLpwZ1FCRfxqemBZq9v/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 8 (3/21)](https://docs.google.com/spreadsheets/d/18D_Axv3FmfkWFv5_3Af1FKglH-fkeaYs/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 9 (3/28)](https://docs.google.com/spreadsheets/d/1jKYCoG-SRXHBn1cznSG5JwKiBwcra7vs/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)
- [Weekly Status Report 10 (4/14)](https://docs.google.com/spreadsheets/d/1IqX9OtkiU68EI7XSnEwvnrmVTuzcDQMK/edit?usp=sharing&ouid=101267733408981208877&rtpof=true&sd=true)

# Deliverables
## Deliverable 1 - Wiki setup
Done

## Deliverable 2 - Org Chart
<img width="680" height="557" alt="Org Chart" src="https://github.com/user-attachments/assets/99ef1d50-38ef-4f71-a2bf-fd0307601241" />

### Project Manager: Landon
* Project Planning & Execution
* Big picture plans and requirements (Deliverables 3 and 4), adjusting scheduling demands/features as needed.
* Responsible for performing Demos (Deliverables 7, 8, 9)
* Establishing user stories/tasks for all team members
* Manage Status Reports and ensure all team members are contributing
* Serve as the primary point of contact for all team members (Architect, DB, Frontend, Backend).
* Facilitate regular team meetings (e.g., stand-ups, retrospectives).
### Chief Architect: Max
* Technical Design & Standards
* Responsible for Deliverables 5 & 6 (architecture, design, testing, and SQA)
* Define the overall architecture for the application, ensuring it supports image uploads and the required CRUD operations for decks.
* Make high-level design choices regarding the integration of Next.js for the frontend and AWS for hosting/services.
* Set technical standards for code quality, security, and performance across the entire application stack.
* System Integration
* Oversee the design of the APIs and how the Frontend, Backend, and DB systems interact to manage flashcard and image data.
* Has approval authority over changes to the chosen technology stack.
### Database Administrator/Developer: Jacob
* Design & Implementation
* Design the relational database schema to efficiently store flashcard terms, definitions, associated images, and user progress/usage data.
* Implement and maintain the database system on the chosen platform.
* Data management and security - store user data, sensitive or otherwise, properly.
* Ensure security and consistency for all flashcard content, especially image uploads.
* Optimize database queries for fast loading and management of decks during the practice mode (shuffle, flip, next/previous).
* Facilitate ease-of-transition, if needed, between database structures. Encourage database agnosticism in code. 
### Frontend Engineer: Mark
* User Interface (UI) Development
* Develop the client-side application using Next.js.
* Build intuitive interfaces for deck management (create, update, delete) and the flashcard practice mode (shuffle, flip, progress tracking).
* Implement the user experience for image uploads alongside terms and definitions.
* Client-Side Logic
* Handle user interactions and state management for the front end.
* Communicate with the Backend APIs to fetch and send deck and flashcard data.
* Implement the shuffle algorithm and track user progress through card sets
### Backend Engineer: Mona
* Server-Side Logic & APIs
* Build and maintain the REST API endpoints that the frontend will call
* Handle requests for creating, reading, updating, and deleting flashcard decks
* Service Integration
* Work with Jacob to design how data flows between the application and database
* Write the logic that saves and retrieves decks, cards, and user progress
* Handle image uploads and storage (probably using something like AWS S3 or similar cloud storage)
* Connect all the pieces between the frontend and database
* Deliverables responsible: API docs for Deliverable #5 (architecture/design documents), Test suite for Deliverable #6 (test plan), Working API for Deliverables #7, #8, and #9 (the demos)

## Deliverable 3 - Requirements

[Requirements](https://docs.google.com/document/d/1Lnfcwtinm1hFLiDn4v-ZGyKFxAcIDW67vCxvcb3Gndk/edit?usp=sharing)
## Deliverable 4 - Pert/Gantt Charts

[Pert Chart](https://drive.google.com/file/d/1YxShDT8gU9vvh3yFxl5A3S1Y79f-yKLU/view?usp=sharing)

[Gantt Chart](https://drive.google.com/file/d/1auvKZgKecWSJVRezf4CLn-cSOP1M16rv/view?usp=sharing)

## Deliverable 5 - Architecture and Design

[Arch & Design Document](https://docs.google.com/document/d/1C1J1YSXySkhPaRIXPdxmAy2S5yHyhJED/view?usp=sharing)

## Deiverable 6 - Test Plan and SQA

[Test/SQA Document](https://docs.google.com/document/d/12uL0WJN6rMU9gG07UhBpm8aj-OZleh4k/view?usp=sharing)