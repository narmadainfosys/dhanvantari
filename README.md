# Dhanvantari

Dhanvantari is a proposed AI/ML/LLM platform for healthcare in Nepal. The goal is to build a national health intelligence layer that can support the full healthcare system, from the smallest health posts and rural clinics to large hospitals, teaching hospitals, and research centers.

The name is inspired by **Dhanvantari**, the Hindu deity associated with healing, medicine, and Ayurveda. Among the names considered, Dhanvantari was chosen because it fits a broad, system-wide healthcare mission better than narrower scholarly or surgical associations such as Sushruta or Charaka.

## Vision

Build a healthcare AI platform for Nepal that can:

- support frontline health workers in small health posts
- assist clinics and hospitals with clinical decision support
- improve care coordination across the healthcare system
- help public health teams detect risk earlier
- support research, surveillance, and national health planning

## Why This Name

Several names were considered during early ideation:

- **Dhanvantari**: strongest fit for a national healing and healthcare platform
- **Sushruta**: strong medical and surgical scholar identity
- **Charaka**: strong diagnosis and physician-scholar identity
- **Ashwini**: modern and brandable, linked to divine healers

`Dhanvantari` was selected because the project is intended to serve the entire healthcare ecosystem of Nepal rather than a single specialty, institution type, or product module.

## Problem Statement

Nepal's healthcare system spans remote mountain communities, rural municipalities, urban clinics, district hospitals, tertiary hospitals, and teaching and research institutions. Clinical information is often fragmented, decision support is inconsistent, and predictive public health intelligence is limited.

An effective national healthcare AI platform should work across this spectrum, not only in advanced hospitals. It should be useful where connectivity is limited, staffing is thin, and early intervention matters most.

## Core Idea

Dhanvantari is envisioned as a healthcare intelligence platform that combines:

- AI for clinical assistance
- ML for forecasting and risk prediction
- LLM capabilities for workflow support, summarization, and question answering
- analytics for public health surveillance
- interoperability across health facilities and care levels

## Predictive Healthcare Scope

One of the key ambitions discussed for Dhanvantari is the ability to recommend what diseases or health risks are likely to emerge in the future.

This should be framed carefully as:

- clinical risk prediction
- disease trend forecasting
- public health early warning
- resource and demand forecasting

It should not be framed as magical future-telling. The system should generate evidence-based risk estimates and operational alerts.

## What Dhanvantari Could Predict

At the individual patient level:

- risk of disease progression
- maternal and child health risk
- risk of chronic disease complications
- likelihood of readmission or deterioration

At the facility and public health level:

- possible outbreak signals by district or municipality
- likely seasonal disease increases
- medicine demand
- bed and workforce demand
- referral load between facilities

Examples discussed include:

- dengue risk in a district over the next few weeks
- diarrheal disease spikes after rainfall events
- influenza-like illness trends
- asthma trends linked to environment and season
- diabetes complication risk over time
- malnutrition and maternal risk indicators

## Potential Data Inputs

To make this useful in Nepal, the platform may eventually combine:

- patient records from health posts, clinics, and hospitals
- lab results
- symptoms and diagnosis trends
- vaccination coverage
- local outbreak history
- geography and altitude
- weather, rainfall, and monsoon patterns
- sanitation and water access indicators
- medicine consumption and stock signals

## Intended Users

- health post staff
- nurses and community health workers
- clinic physicians
- hospital clinicians
- hospital administrators
- public health officials
- teaching hospitals
- researchers and policy teams

## Product Positioning

At a national level, Dhanvantari can be positioned as:

> Nepal's healthcare AI and health intelligence platform.

Conceptually, it could support multiple capabilities under one umbrella:

- national healthcare intelligence
- disease risk prediction
- clinical decision support
- public health surveillance
- research enablement

## Design Principles

- useful at the smallest health post, not only at tertiary centers
- multilingual and locally contextual for Nepal
- supportive to clinicians, not a replacement for them
- interoperable with existing healthcare systems
- privacy-aware and security-conscious
- evidence-based and measurable
- designed for low-resource and uneven-connectivity settings

## Early Module Ideas

- patient summary and clinical Q&A
- triage and referral support
- risk stratification
- district-level outbreak early warning
- medicine and capacity forecasting
- public health dashboarding
- research data support

## Infrastructure For 25 Million People

If Dhanvantari is intended to support healthcare for roughly 25 million people across Nepal, the infrastructure must be designed as national digital public infrastructure rather than as a single hospital application.

The right target is not "one giant server." The right target is a layered platform with:

- central national infrastructure for shared intelligence and model operations
- regional or provincial infrastructure for resilience and lower latency
- facility-level systems for capture, caching, and local workflows
- offline-capable tools for low-connectivity health posts

## Capacity Planning Assumptions

For planning purposes, the platform should assume:

- millions of longitudinal patient records over time
- thousands of concurrent users across facilities
- periodic national reporting and analytics bursts
- continuous ingestion of clinical, lab, pharmacy, and public health data
- mixed workloads including transaction processing, analytics, forecasting, and LLM inference

The infrastructure must therefore separate:

- operational healthcare transactions
- analytics and reporting
- ML training
- online model inference
- document and knowledge retrieval

## Recommended High-Level Architecture

### 1. Facility Layer

This is the layer used by health posts, clinics, and hospitals.

It should include:

- web and mobile applications for registration, triage, documentation, and decision support
- local cache or edge node for intermittent connectivity sites
- store-and-forward synchronization for remote areas
- basic local reporting and printing capability
- strong identity and audit controls for staff access

For many rural sites, this layer should continue operating even when internet connectivity is unstable.

### 2. Integration Layer

This layer moves data safely between facilities and national systems.

It should include:

- API gateway for all clients and partner systems
- interoperability services for standards such as HL7 FHIR where possible
- message queue or event bus for reliable asynchronous data exchange
- master patient identity and facility registry
- terminology services for diagnoses, labs, medicines, and coding

This is essential because a national healthcare platform will fail if every hospital and clinic integrates differently.

### 3. Core Data Layer

This is the long-term system of record and analytics foundation.

It should include:

- transactional database for operational workflows
- longitudinal patient data store
- data warehouse or lakehouse for analytics and forecasting
- object storage for documents, imaging metadata, model artifacts, and backups
- search index for fast retrieval across records and knowledge content

A realistic design uses different data stores for different purposes instead of forcing all workloads into one database.

### 4. Intelligence Layer

This layer provides AI, ML, and LLM capabilities.

It should include:

- feature store for model inputs
- training environment for predictive models
- inference services for real-time and batch predictions
- retrieval system for clinical and policy knowledge
- LLM serving stack for summarization, Q&A, and workflow assistance
- model registry, evaluation, and monitoring pipelines

This layer should be isolated from the core transaction path so heavy model activity does not slow facility operations.

### 5. National Public Health Layer

This layer supports surveillance, planning, and emergency response.

It should include:

- district and province dashboards
- outbreak early warning pipelines
- disease trend monitoring
- medicine demand forecasting
- hospital capacity and referral analytics
- research and policy workspaces with controlled de-identification

## Compute Requirements

At this scale, infrastructure should be split into three major compute classes:

- general application compute
- data and analytics compute
- GPU or accelerator compute for AI workloads

### General Application Compute

Needed for:

- APIs
- authentication
- workflow services
- integration services
- frontend delivery

This should run on containerized infrastructure such as Kubernetes or an equivalent managed orchestration platform.

### Data And Analytics Compute

Needed for:

- ETL and ELT pipelines
- dashboards and reporting
- batch risk scoring
- surveillance aggregation
- warehouse queries

This should run separately from user-facing clinical applications.

### GPU Compute

Needed for:

- LLM inference
- document understanding
- speech and language pipelines
- model fine-tuning
- selected training workloads

Not every workload needs GPUs. Most forecasting, tabular risk models, and operational analytics can run efficiently on CPU infrastructure. GPU resources should be reserved for LLM and advanced model workloads.

## Storage Requirements

A national healthcare AI platform should plan for:

- structured clinical records
- scanned forms and attachments
- laboratory and diagnostic results
- model features and training datasets
- audit logs
- backups and disaster recovery copies

The storage design should include:

- relational databases for core transactions
- object storage for large files and model artifacts
- warehouse or lakehouse storage for analytics
- encrypted backups across separate locations

## Networking Requirements

The network design must reflect Nepal's uneven connectivity.

Required characteristics:

- secure VPN or private connectivity for larger hospitals where possible
- TLS everywhere for public internet transport
- local buffering and retry for remote facilities
- CDN or edge delivery for static application assets
- network segmentation between clinical systems, analytics, and admin systems

The system should assume that some health posts will be partially offline for part of the day and design synchronization around that reality.

## Availability And Resilience

For national use, Dhanvantari should target high availability for core services and graceful degradation for remote sites.

This means:

- at least two production availability zones or data center locations
- active monitoring and automated alerting
- regular encrypted backups
- tested disaster recovery
- queuing and replay for failed data transfers
- local read/write fallback modes for low-connectivity facilities

The design goal should be: remote facilities can continue essential work locally, while national systems recover without data loss when links return.

## Security And Governance Infrastructure

Because this is healthcare infrastructure, security cannot be added later.

The platform should include:

- centralized identity and access management
- role-based and attribute-based access controls
- audit logging for every sensitive action
- encryption in transit and at rest
- secrets management
- security information and event monitoring
- data retention and deletion policies
- consent, privacy, and governance workflows

For research and policy analytics, separate de-identified environments should be used instead of exposing raw operational data broadly.

## Suggested Deployment Model

For Nepal, a pragmatic deployment model would be:

- national primary cloud or data center environment
- secondary disaster recovery environment in a separate location
- regional integration or cache nodes where justified
- local edge instances for selected hospitals and low-connectivity districts

This can be delivered in phases:

### Phase 1

- central platform
- pilot facilities
- basic API gateway
- operational database
- warehouse
- initial dashboards
- limited ML workloads

### Phase 2

- more hospitals and districts
- stronger interoperability
- batch risk prediction
- outbreak forecasting
- stronger audit and governance

### Phase 3

- nationwide onboarding
- edge support for remote facilities
- mature LLM services
- research environments
- national capacity planning and supply forecasting

## Team Infrastructure Needed

Infrastructure is not only hardware and cloud. A platform of this scale needs operating teams for:

- platform engineering
- site reliability engineering
- cybersecurity
- data engineering
- ML engineering
- interoperability and standards
- clinical informatics
- support and field deployment

Without this operating model, even good technical architecture will become unstable at national scale.

## Practical Recommendation

For 25 million people, start with infrastructure sized for:

- a strong national core platform
- a few high-volume pilot hospitals
- a district-level public health pipeline
- offline-first support for selected remote health posts

Then scale through measured phases, because the hard part is not only compute size. The hard part is interoperability, governance, data quality, reliability, and operational adoption across the healthcare system.

## Related Documents

- [Nepal Government Data Centers](docs/nepal-government-datacenters.md)
- [Infrastructure Blueprint](docs/infrastructure-blueprint.html)

## Initial README Purpose

This repository starts by capturing the project's founding idea:

Build `Dhanvantari`, a national AI/ML/LLM healthcare platform for Nepal that can support care delivery, prediction, surveillance, and system-wide health intelligence across every level of the healthcare system.

## Next Steps

- define the first concrete use case
- identify pilot partners in Nepal
- choose initial data standards and integration model
- define privacy, consent, and governance requirements
- decide MVP scope for health posts, clinics, and hospitals
- design the first predictive models and LLM workflows
