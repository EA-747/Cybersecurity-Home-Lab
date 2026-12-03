# Project #003 — Splunk Security Monitoring & Automated Reporting

## 1. Project Overview

This project explores how security event data can be collected, analysed and used to automate security reporting.

I developed a workflow using Splunk Cloud, the HTTP Event Collector (HEC), Splunk Search Processing Language (SPL), Make.com and Google Docs.

The objective was to reduce repetitive security reporting tasks and develop practical experience with SIEM technologies and security automation.

## 2. Technologies Used

| Technology | Purpose |
|---|---|
| Splunk Cloud | Security event collection and analysis |
| Splunk HEC | HTTP-based event ingestion |
| SPL | Searching and analysing log data |
| Make.com | Workflow automation |
| Google Docs | Report generation |
| curl | Testing HTTP event ingestion |

## 3. Project Architecture

The workflow consisted of two main processes.

### Event Collection and Analysis

Test authentication events were submitted to Splunk Cloud through the HTTP Event Collector.

The collected events could then be searched and analysed using SPL.

### Automated Reporting

Splunk search results were incorporated into a Make.com workflow to support the creation of security reports in Google Docs.

The project demonstrates how log analysis and external automation platforms can be combined to produce repeatable reporting outputs.

## 4. Implementation

### Step 1 — Configure Event Ingestion

Configured Splunk Cloud HEC to accept test event data through HTTP requests.

Used curl to test event ingestion and verify that Splunk accepted the submitted events.

**Purpose:** Understand how applications and systems can forward security-relevant information to a SIEM.

### Step 2 — Analyse Authentication Events

Used Splunk Search Processing Language to examine authentication activity.

The analysis focused on identifying and summarising failed sign-in attempts.

**Purpose:** Develop practical log analysis skills and explore how authentication failures can be investigated.

### Step 3 — Develop Reporting Workflow

Used Make.com and HTTP integrations to connect security analysis with an automated reporting process.

Created reporting outputs in Google Docs based on the analysed information.

**Purpose:** Explore how automation can reduce repetitive reporting activities.

## 5. Security Applications

Authentication logs can provide useful evidence during security investigations.

Repeated authentication failures may indicate:

- Incorrect credentials
- Account configuration problems
- Automated login attempts
- Potential password attacks

However, failed authentication events alone do not establish malicious activity. Additional context is required before determining whether an event represents a security incident.

## 6. Verification

During development, I tested the HTTP event-ingestion process and used Splunk searches to examine collected test events.

The reporting workflow demonstrated how security data could be incorporated into automated documentation.

This project was developed as a learning environment, not as a production security monitoring service.

## 7. Skills Demonstrated

- Splunk Cloud
- SIEM fundamentals
- Security log analysis
- Authentication event investigation
- Splunk Search Processing Language
- HTTP APIs and integrations
- Workflow automation
- Technical reporting
- Security operations fundamentals

## 8. Lessons Learned

This project strengthened my understanding of how security events move from collection to analysis and reporting.

It also demonstrated the importance of structured event data, meaningful queries and accurate interpretation of security findings.

Automated reporting can improve efficiency, but human analysis remains necessary when determining whether suspicious activity represents a genuine threat.

## 9. Future Improvements

- Develop and document additional SPL detection queries.
- Create dashboards for authentication monitoring.
- Introduce alert thresholds and incident triage procedures.
- Add sanitised screenshots of searches and reporting outputs.
- Investigate additional log sources such as Windows security events.

## 10. Security Considerations

This repository documents the workflow without publishing authentication tokens, API keys, HEC credentials or sensitive account information.

All demonstrations should use synthetic or appropriately sanitised data.
