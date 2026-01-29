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

# Source Code
[TODO]
# Deliverables
## Deliverable 1 - Wiki setup
Done

## Deliverable 2 - Org Chart
<img width="680" height="557" alt="Org Chart" src="https://github.com/user-attachments/assets/99ef1d50-38ef-4f71-a2bf-fd0307601241" />

### Project Manager: Landon
* Project Planning & Execution
* Develop and maintain the project plan for the flashcard application, including the timeline for implementing core features (deck management, practice mode) and potential features (user accounts, sharing).
* Track project progress against milestones and adjust the schedule as necessary, especially for the image upload and storage implementation.
* Manage the project budget and resource allocation.
* Coordination & Stakeholder Management
* Serve as the primary point of contact for all team members (Architect, DB, Frontend, Backend).
* Facilitate regular team meetings (e.g., stand-ups, retrospectives).
* Coordinate with stakeholders to ensure the final product meets the simple, user-friendly flashcard app objective.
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
* Design the relational database schema to efficiently store flashcard terms, definitions, associated images, and user progress/usage data (for potential features).
* Implement and maintain the database system on the chosen platform (likely within AWS ecosystem).
* Data Management
* Ensure data integrity and security for all flashcard content, especially image uploads.
* Optimize database queries for fast loading and management of decks during the practice mode (shuffle, flip, next/previous).
### Frontend Engineer: Mark
* User Interface (UI) Development
* Develop the client-side application using Next.js.
* Build intuitive interfaces for deck management (create, update, delete) and the flashcard practice mode (shuffle, flip, progress tracking).
* Implement the user experience for image uploads alongside terms and definitions.
* Client-Side Logic
* Handle user interactions and state management for the front end.
* Communicate with the Backend APIs to fetch and send deck and flashcard data.
### Backend Engineer: Mona
* Server-Side Logic & APIs
* Develop the core server-side logic and RESTful APIs to handle all application requests.
* Implement the business logic for managing decks (CRUD) and the practice features (progress, shuffling).
* Service Integration
* Manage the file storage and retrieval mechanism for image uploads (likely using an AWS service like S3).
* Interact with the database to persist and retrieve all application data.
* Implement user authentication and deck sharing logic for potential features.
