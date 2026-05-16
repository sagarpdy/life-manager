<!--
SYNC IMPACT REPORT
Version change: 1.0.0 -> 1.1.0
Modified principles:
  - I. Free-Tier & Low-Code Priority (Refined)
  - II. User-Sovereign Storage (Refined)
  - III. Multi-Channel via Ecosystems (Refined)
  - IV. Clean Architecture for Portability (Refined)
  - V. TDD/BDD First (Refined)
Added sections: Technical Constraints, Development Workflow, Governance
Removed sections: none
Templates updated:
  - ✅ .specify/templates/plan-template.md
  - ✅ .specify/templates/tasks-template.md
  - ✅ GEMINI.md
Follow-up TODOs: none
-->

# LifeManager Constitution
<!-- Project Name: LifeManager - A tool to manage personal life using free/cheap resources. -->

## Core Principles

### I. Free-Tier & Low-Code Priority
All architectural and implementation decisions MUST prioritize the use of free resource tiers (Google Cloud Free, Streamlit Cloud). Implementation SHOULD prefer "low-code" frameworks (Streamlit) while maintaining high modularity.

### II. User-Sovereign Storage
User data MUST be stored in the user's private Google account (Google Sheets/Drive) via OAuth2. The application MUST NOT store personal data in a central database; it acts only as a processor and interface for user-owned storage.

### III. Multi-Channel via Ecosystems
The system SHOULD leverage existing ecosystem notification engines (Google Tasks, Google Calendar) to provide cross-platform reminders without building custom push infrastructure.

### IV. Clean Architecture for Portability
Core logic (habit streaks, data validation, AI processing) MUST be decoupled from the UI layer. All logic MUST be implemented in modular Python functions/classes to facilitate a future transition to React/TypeScript if desired.

### V. TDD/BDD First
Implementation MUST follow a Test-Driven Development (TDD) and Behavior-Driven Development (BDD) approach. Tests MUST be written for core logic before implementation to ensure reliability and facilitate agent-led development.

## Technical Constraints
*   **Language**: Python 3.11+ (Modular implementation).
*   **Frontend**: Streamlit (Dashboard).
*   **Primary Storage**: Google Sheets (Logs) and Google Drive (Config).
*   **Hosting**: Streamlit Cloud (Free tier).
*   **Notifications**: Google Tasks API.
*   **Testing**: pytest (Unit/Integration) and behave (BDD).

## Development Workflow
*   **Research-First**: Every feature starts with a research phase to identify free/cheap resource alternatives.
*   **Validation**: All implementations must be validated against the "Free-Tier Priority" principle before merging.
*   **Automated Testing**: Essential logic for data storage and habit tracking must have >80% test coverage.

## Governance
This constitution is the foundational document for the LifeManager project. It supersedes all other technical or procedural documentation.
*   **Amendments**: Changes to principles require a MAJOR version bump. Clarifications or procedural updates require a MINOR or PATCH bump.
*   **Compliance**: Every Pull Request and design document must explicitly reference which principles it satisfies.
*   **Guidance**: Use `.specify/templates/plan-template.md` and `GEMINI.md` for specific implementation guidance aligned with these principles.

**Version**: 1.1.0 | **Ratified**: 2026-05-16 | **Last Amended**: 2026-05-16
