# AI-Assisted SOC IOC Enrichment & Alert Triage

## Overview

This project automates Security Operations Center (SOC) alert investigation using n8n, Splunk, threat intelligence APIs, and an LLM.

The workflow extracts Indicators of Compromise (IOCs), enriches them using external threat intelligence sources, calculates risk scores, and generates AI-assisted incident summaries to help SOC analysts prioritize suspicious activity.

## Architecture

Splunk SIEM → n8n Automation → IOC Extraction → VirusTotal & AbuseIPDB → Risk Scoring → OpenRouter LLM → Email Notification

## Technologies Used

- **n8n** – Workflow automation
- **Splunk** – Security event monitoring
- **VirusTotal** – Threat intelligence
- **AbuseIPDB** – IP reputation analysis
- **OpenRouter** – LLM integration
- **REST APIs** – API communication
- **Gmail** – Alert notifications

## Workflow

1. Splunk retrieves security events.
2. n8n extracts suspicious IP addresses.
3. VirusTotal and AbuseIPDB enrich the IOCs.
4. A risk-scoring mechanism evaluates suspicious activity.
5. The LLM generates an investigation summary based on the available evidence.
6. Gmail sends an alert notification.

## Repository Structure

```text
AI-Assisted-SOC-Automation/
├── workflows/
│   └── SOC - Splunk IOC Enrichment.json
├── screenshots/
│   ├── 01-SOC-Workflow-Architecture.png
│   └── 02-SOC-Security-Alert.png
├── docs/
│   └── architecture.md
├── README.md
└── .gitignore
```

## Security Considerations

- No actual API keys or passwords are included in this repository.
- Sensitive information is replaced with placeholders.
- API credentials should be stored securely in n8n.
- AI-generated findings should be validated by a SOC analyst before taking action.

## Disclaimer

This project is developed for educational and defensive cybersecurity lab purposes. It is intended for authorized security monitoring and investigation.
