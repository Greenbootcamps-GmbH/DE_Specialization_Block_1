# Data Engineering Specialisation - Block 1: Local Core Pipelines

Green Bootcamps Data Engineering specialisation, **Block 1 of 3**. This block builds the local, containerised foundation of a modern data pipeline: ingesting from REST APIs, designing partitioned storage, packaging work in Docker, and orchestrating a multi-container relational stack with Docker Compose.


## The Programme at a Glance

The full specialisation follows a **4-4-4 framework** across 12 days:

| Block | Days | Focus |
|-------|------|-------|
| **Block 1: Local Core Pipelines** | 1-4 | Open-source local ingestion, storage, and containerisation (this repo) |
| Block 2: Azure Cloud Fundamentals | 5-8 | Mandatory AZ-900 theory mapped onto the Block 1 architecture |
| Block 3: Distributed Cloud Scaling | 9-12 | Spark, Databricks, Delta Lake, Airflow, and Streamlit |

**Key tools in Block 1:** Python, FastAPI, Docker, Docker Compose, PostgreSQL.

## The Golden Thread: Retail Pulse

The specialisation is built around a single **continuous capstone project, "Retail Pulse"**, rather than disposable daily exercises. Students grow one cohesive code repository across all 12 days. In Block 1 they build the local baseline: a containerised ingestion pipeline that streams mock retail events, lands them in partitioned storage, and writes them into an indexed PostgreSQL database.

## Daily Rhythm

Each day follows the same 4-hour structure, reflected in the day's materials:

1. **Hour 1 - Core Theory & Architecture** (`.pptx` lecture deck): foundational concepts, trade-offs, and instructor code-alongs.
2. **Hours 2-3 - Guided Lab** (guided lab `.pdf`): hands-on implementation that extends the Retail Pulse capstone.
3. **Hour 4 - Scenario Challenge & QA Clinic** (scenario worksheet `.pdf`): a production-style failure drill and troubleshooting exercise.

## Contents

### Day 1 - REST API Ecosystems
Anatomy of REST APIs, HTTP verbs, JSON payloads, authorisation, and rate limiting. Students build a FastAPI service mocking a retail cash register and a resilient client with retry logic and exponential backoff.
- `Day1_REST_API_Ecosystems_GreenBootcamps.pptx` - Lecture slides
- `Day 1 - Guided Lab Retail Pulse.pdf` - Guided lab
- `Day 1 - Scenario Worksheet.pdf` - Scenario worksheet

### Day 2 - Storage & Partitioning
Moving from flat files to data-lake concepts: medallion tiers (Bronze/Silver/Gold) and high-performance directory partitioning. Students land raw payloads into partitioned directories and handle historical backfills.
- `Day2_Storage_Partitioning_GreenBootcamps.pptx` - Lecture slides
- `Day 2 Guided Lab.pdf` - Guided lab
- `Day 2 - Scenario Worksheet.pdf` - Scenario worksheet

### Day 3 - Docker Foundations
OS-level virtualisation vs. hypervisors, image layers, build caching, and persistent volumes. Students write a multi-stage Dockerfile to package the ingestion app and verify it runs identically across environments.
- `Day3_Docker_Foundations_GreenBootcamps.pptx` - Lecture slides
- `Day3 Guided Lab.pdf` - Guided lab
- `Day 3 - Scenario Worksheet.pdf` - Scenario worksheet

### Day 4 - Multi-Container & Relational Databases
Orchestrating interconnected services with Docker Compose, container networking and dependencies, and relational indexing with PostgreSQL. Students compose their app with a Postgres instance and resolve startup race conditions.
- `Day4_MultiContainer_Relational_GreenBootcamps.pptx` - Lecture slides
- `Day 4 - Guided Lab Retail Pulse.pdf` - Guided lab
- `Day 4 - Scenario Worksheet.pdf` - Scenario worksheet

## How to Use This Block

1. Open the day's **slide deck** (`.pptx`) to cover the core concepts.
2. Work through the **guided lab** (`.pdf`) to extend your Retail Pulse pipeline hands-on.
3. Tackle the **scenario worksheet** (`.pdf`) to test your understanding against a production-style failure.

Carry the same repository forward each day. By the end of Block 1 you will have a fully containerised local ingestion pipeline streaming data into an indexed relational store, ready to be lifted into the cloud in Blocks 2 and 3.

## Repository Layout

```
DE_Specialization_Block_1/
├── Day 1 - REST API Ecosystems/
├── Day 2 - Storage Partitioning/
├── Day 3 - Docker Foundations/
└── Day 4 - MultiContainer Relational/
```

The curriculum proposal PDF at the repository root documents the full 12-day specialisation and the reasoning behind the 4-4-4 structure.
