# Setup Guide

## Status

This setup guide is for the current work-in-progress phase of the project. Some steps are planned and documented before full implementation is complete.

## Overview

This project is being built as an AI-assisted call center backend using:

- FastAPI
- PostgreSQL
- Docker
- Ollama
- Qwen
- Kaggle smoke-test datasets
- InnoMedia MTA8328 ATA as the telephony edge device

## Planned environment

The initial development environment will use:

- Local development machine
- Docker Compose for service orchestration
- PostgreSQL for persistence
- FastAPI for API endpoints
- Ollama + Qwen for local LLM inference

## Setup steps

1. Clone the repository.
2. Create and configure the `.env` file.
3. Start PostgreSQL and related services with Docker Compose.
4. Start the FastAPI backend.
5. Download and prepare the smoke-test dataset from Kaggle.
6. Run the ingestion script to load test data into PostgreSQL.
7. Verify health endpoints and database connectivity.
8. Test note, disposition, and call-state workflows.

## Planned files

The following files will be added or expanded as implementation continues:

- `docker-compose.yml`
- `.env.example`
- `requirements.txt`
- `app/main.py`
- `scripts/ingest_kaggle.py`
- `docs/architecture.md`
- `docs/roadmap.md`

## Notes

The InnoMedia MTA8328 ATA is included in this project as the telephony edge device for analog phone to SIP/VoIP bridging. It is not the LLM host. 
Ollama and Qwen run on the development machine or server, while PostgreSQL stores persistent call and agent data.