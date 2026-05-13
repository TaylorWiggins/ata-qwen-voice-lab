# Architecture

## Status

This architecture is for the current work-in-progress phase of the project. Some components are planned and documented before full implementation is complete.

## Overview

ATA Qwen Voice Lab is an AI-assisted call center backend built around FastAPI, PostgreSQL, Docker, and Ollama/Qwen.

The system is designed so that telephony hardware and AI processing remain separate:

- The **InnoMedia MTA8328 ATA** acts as the telephony edge device.
- A traditional **analog phone** connects to the ATA.
- The ATA bridges the call into a SIP/VoIP-style workflow.
- The backend services handle persistence, orchestration, note storage, and AI-assisted processing.

## Core components

### 1. InnoMedia MTA8328 ATA

The InnoMedia MTA8328-series ATA is used to connect an analog phone into the IP-based call workflow. It is not intended to run the LLM or act as the main application host. Its role in this project is to function as the telephony edge device.

### 2. Analog phone

The analog phone is the user-facing call device connected to the ATA. It allows the lab to simulate or test agent and call workflows from a real telephony endpoint.

### 3. FastAPI backend

FastAPI is the main application layer. It will expose APIs for:

- agent state
- queue events
- notes
- call records
- dispositions
- summaries
- smoke-test workflows

### 4. PostgreSQL database

PostgreSQL is the persistent storage layer. It is intended to store:

- agents
- calls
- notes
- dispositions
- callbacks
- transcripts
- call-state history

This allows agent state and notes to survive service restarts.

### 5. Ollama + Qwen

Ollama runs the local LLM service, and Qwen is the model used for AI-assisted features. This layer is intended to support:

- note generation
- call summarization
- suggested dispositions
- next-step recommendations

### 6. Docker

Docker Compose is used to orchestrate the local services, making it easier to run the API, database, and model runtime together in a repeatable environment.

## High-level flow

```text
Analog Phone
   ->
InnoMedia ATA
   ->
SIP / VoIP Layer
   ->
FastAPI Backend
   ->
PostgreSQL
   ->
Ollama / Qwen
```

## Intended data flow

1. A call enters the queue or workflow.
2. The agent state is updated in the backend.
3. Call events are stored in PostgreSQL.
4. Notes and dispositions are created or updated.
5. AI-assisted summaries are generated through Ollama/Qwen.
6. Final notes and call state are saved in PostgreSQL.

## Planned application layers

- **Telephony layer** — ATA, analog phone, SIP/PBX integration
- **API layer** — FastAPI services and endpoints
- **Persistence layer** — PostgreSQL tables and event history
- **AI layer** — Ollama + Qwen inference and summarization
- **Documentation layer** — diagrams, setup instructions, roadmap, and architecture notes

## Future planned additions

- Asterisk or PBX queue integration
- Kaggle dataset ingestion pipeline
- persistent call-state transitions
- dashboard or agent workspace
- reporting and analytics
- more formal evaluation workflows for summaries and notes

## Notes

The ATA is included as part of the telephony side of the project, but the main application logic lives in the backend services. 
The overall design keeps the hardware role narrow and uses the software stack for orchestration, storage, and AI functionality.