# Nepal Government Data Centers

This document summarizes the current publicly visible status of Nepal government-owned data center infrastructure and its implications for Dhanvantari.

Date of research: April 25, 2026

## Scope

This note focuses on:

- current government-owned data center entities
- ownership and institutional status
- signs of active operation
- publicly visible reliability and maintenance signals
- implications for hosting a national healthcare AI platform

## Executive Summary

As of April 25, 2026, Nepal appears to have two core government-run facilities in this stack:

- **Integrated Data Management Center (IDMC), Singha Durbar, Kathmandu**
- **Disaster Recovery Office (DRO), Hetauda, Makwanpur**

The official picture from government sources is that:

- IDMC is the primary government data center
- DRO is the disaster recovery and backup site for that primary center
- both are now operated under the **Department of Information Technology (DoIT)**
- the previous **National Information Technology Center (NITC)** structure has been abolished and functionally replaced by the current arrangement

Both facilities appear operational based on their official websites, published services, and recent procurement notices. However, publicly visible notices and historical outage reporting suggest that Dhanvantari should treat this environment as a possible sovereign hosting base, not as automatically sufficient for a health-grade national AI platform without further expansion and hardening.

## Current Government-Owned Facilities

### 1. Integrated Data Management Center

Official name:

- **Integrated Data Management Center (National Information Technology Center)** / **एकीकृत डाटा व्यवस्थापन केन्द्र (राष्ट्रिय सूचना प्रविधि केन्द्र)**

Location:

- **Singha Durbar, Kathmandu**

Official role:

- main official government data center for ministries, departments, and agencies

Official source:

- https://idmc.gov.np/pages/introduction/

Additional site:

- https://idmc.gov.np/

### 2. Disaster Recovery Office

Official name:

- **Disaster Recovery Office** / **डिजास्टर रिकभरी कार्यालय**

Location:

- **Hetauda, Makwanpur**

Official role:

- backup and disaster recovery site for the Singha Durbar government data center

Official source:

- https://www.dro.gov.np/pages/introduction/

Additional site:

- https://dro.gov.np/

## Ownership And Institutional Status

This institutional arrangement changed recently.

According to the official introduction pages for IDMC and DRO:

- the old **NITC** structure was abolished
- its functions were moved under the **Department of Information Technology**
- the current **IDMC** and **DRO** structures operate under DoIT
- the change took effect from **1 Shrawan 2081** under the relevant Cabinet decisions described on the official pages

Sources:

- https://idmc.gov.np/pages/introduction/
- https://www.dro.gov.np/pages/introduction/
- https://doit.gov.np/

## Evidence That The Facilities Are Active

The official sites indicate active operations rather than dormant infrastructure.

### IDMC service signals

IDMC publicly lists the following services:

- domain registration
- internet
- VM / VPS
- server colocation
- backup and replication
- Singha Durbar network

Source:

- https://idmc.gov.np/

### DRO service signals

DRO publicly lists:

- backup and recovery
- server colocation

Source:

- https://dro.gov.np/

## Maintenance And Procurement Signals

Recent official notices suggest ongoing maintenance and infrastructure support activity.

Examples visible on official government pages include:

- core firewall subscription and license renewal
- backup and replication software renewal using Veeam
- centralized email system procurement
- email security gateway procurement
- UPS, batteries, and BMS procurement
- HVAC and electromechanical spare parts procurement
- fire detection and fire suppression strengthening

These are meaningful because they imply:

- the facilities are active enough to require continued license and hardware maintenance
- there is visible dependence on backup, power, cooling, and perimeter security infrastructure
- the government stack is still being maintained and upgraded in parts

Sources:

- https://idmc.gov.np/
- https://www.idmc.gov.np/category/notices/

## Public Reliability Signals

The official position is that the data center stack is active and in service. However, the public record also shows caution signals.

### Current caution signals from official sites

DoIT currently displays a notice about technical issues affecting systems it operates.

Source:

- https://doit.gov.np/

IDMC has also published service-unavailability notices, including a notice stating that the Integrated Office Management System would remain unavailable.

Source:

- https://idmc.gov.np/content/13249/notice-related-to-an-integrated-office-management/

These do not prove systemic failure, but they do show that production instability and service interruptions are real operational concerns.

### Historical outage reporting

Public reporting has documented earlier failures affecting government-hosted systems.

#### July 2020 outage

Reporting from July 27, 2020 stated that the main NITC server at Singha Durbar went down after a nearby transformer failure and that the Hetauda recovery side was not successfully taking over at that time.

Source:

- https://ictframe.com/primary-server-of-nitc-goes-down/

#### June 2023 outage

Reporting in June 2023 described a transformer blast affecting the Singha Durbar side and taking down many government sites for a period.

Source:

- https://www.nepalitelecom.com/2023/06/all-nepal-government-websites-restored-after-short-outage.html

These are not official uptime metrics, but they are relevant when thinking about national health infrastructure.

## What This Means For Dhanvantari

For Dhanvantari, the current government data center environment should be viewed in a balanced way.

### What is positive

- Nepal already has official sovereign government data center infrastructure
- there is a central primary site and a recognized disaster recovery site
- the environment is tied to the official government IT apparatus
- there are active support and maintenance signals
- this creates a plausible path for regulatory alignment and national-system integration

### What is not yet enough to assume

Publicly visible information does not show that the existing environment is already sufficient for:

- a national healthcare transaction platform
- a sensitive health data lakehouse
- high-scale ML pipelines
- LLM inference infrastructure
- health-grade uptime and continuity requirements
- large-scale GPU-backed AI workloads

That does not mean it cannot be made sufficient. It means Dhanvantari should not assume readiness without deeper technical and institutional validation.

## Recommended Interpretation

For planning purposes, Dhanvantari should treat the current Nepal government data center stack as:

- a possible sovereign hosting anchor
- a possible integration and policy base
- a possible disaster recovery alignment partner

But not yet as:

- the only environment needed for national healthcare AI

## Recommended Next Questions

Before deciding whether Dhanvantari should run fully or partly on this stack, the next due-diligence questions should be:

- What are the actual uptime and incident metrics for IDMC and DRO?
- Is tested failover between Singha Durbar and Hetauda working today?
- What data classification rules would apply to health data?
- Is there an approved government cloud model for sensitive sector systems?
- What dedicated compute, storage, and network isolation can be reserved for healthcare?
- Is there any current GPU capacity or approved path to provision it?
- What backup recovery point objective and recovery time objective are currently achievable?
- What security controls, audits, and certifications are in place?
- Can health systems be isolated from general government workloads?
- What is the realistic support model for 24/7 health operations?

## Bottom-Line Recommendation

For Dhanvantari, the best planning stance today is:

- use Nepal's current government data center landscape as a serious strategic input
- do not assume it is already enough for a 25 million population healthcare AI platform
- design Dhanvantari as a health-grade platform that may run on top of, alongside, or in partnership with the government stack, but only after specific capacity, security, and resilience validation

## Sources

- IDMC introduction: https://idmc.gov.np/pages/introduction/
- IDMC home: https://idmc.gov.np/
- IDMC notices: https://www.idmc.gov.np/category/notices/
- DRO introduction: https://www.dro.gov.np/pages/introduction/
- DRO home: https://dro.gov.np/
- DoIT home: https://doit.gov.np/
- DoIT directives: https://doit.gov.np/content/12100/data-center-and-cloud-service--operation-and/
- IDMC service outage notice: https://idmc.gov.np/content/13249/notice-related-to-an-integrated-office-management/
- Historical 2020 outage reporting: https://ictframe.com/primary-server-of-nitc-goes-down/
- Historical 2023 outage reporting: https://www.nepalitelecom.com/2023/06/all-nepal-government-websites-restored-after-short-outage.html
