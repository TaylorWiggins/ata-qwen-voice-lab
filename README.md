# ATA Qwen Voice Lab

![Status](https://img.shields.io/badge/status-in%20progress-orange)
![Backend](https://img.shields.io/badge/backend-FastAPI-009688)
![Database](https://img.shields.io/badge/database-PostgreSQL-336791)
![LLM](https://img.shields.io/badge/LLM-Ollama%20%2B%20Qwen-7c3aed)

This repository is a public **work-in-progress** project for building an AI-assisted call center backend using FastAPI, PostgreSQL, Docker, and Ollama/Qwen.

The project also uses an **InnoMedia MTA8328-series ATA** as the telephony edge device. The ATA connects a traditional analog phone into a SIP/VoIP workflow, while the backend handles orchestration, persistence, queue state, notes, and AI-generated summaries.

## Project purpose

The goal of this project is to create a call-center-style backend that can:

- track call and agent state
- persist notes and dispositions in PostgreSQL
- support AI-generated summaries and next-step recommendations
- serve as a PBX / telephony lab for future voice integrations

## Current status

This project is still in progress.

Current focus:
- PostgreSQL schema and persistence layer
- FastAPI backend scaffolding
- Kaggle smoke-test dataset ingestion
- queue and wrap-up workflow planning
- AI note and summary pipeline design

## Tech stack

- FastAPI
- PostgreSQL
- SQLAlchemy
- Docker Compose
- Ollama
- Qwen
- Python
- Kaggle datasets for smoke testing

## Hardware used

- **InnoMedia MTA8328 ATA** — telephony edge device for analog phone to SIP/VoIP bridging
- **Analog phone** — used for call flow testing
- **Router / switch** — connects ATA and backend services on the local network
- **Development machine** — runs Docker, FastAPI, PostgreSQL, and Ollama

## Current features

- project architecture planning
- call-state diagram planning
- persistent database design
- GitHub project structure
- queue / wrap-up workflow concept
- smoke-test dataset research

## Planned features

- FastAPI API endpoints for calls, notes, and dispositions
- PostgreSQL-backed persistent agent and call state
- Kaggle dataset ingestion scripts
- AI-generated post-call notes
- AI-generated summaries
- PBX / Asterisk integration
- dashboard and reporting views

## Repository structure

```text
ata-qwen-voice-lab/
├── README.md
├── docs/
├── diagrams/
├── app/
├── scripts/
├── data/
└── tests/
```

## Quick start

This repo is currently being built. Initial setup will use:

1. PostgreSQL for persistent storage
2. FastAPI for the backend API
3. Ollama + Qwen for local AI inference
4. Kaggle customer support data for smoke testing

## Roadmap

- Phase 1: GitHub repo and documentation
- Phase 2: PostgreSQL schema and FastAPI setup
- Phase 3: Kaggle data ingestion
- Phase 4: AI summary and note generation
- Phase 5: PBX / telephony integration
- Phase 6: UI and reporting

## License

MIT
