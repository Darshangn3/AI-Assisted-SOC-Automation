# SOC IOC Enrichment & Alert Triage – Architecture

## 1. Overview

This project automates SOC alert investigation by integrating Splunk, n8n, threat intelligence APIs, and an LLM.

## 2. Architecture Flow

Splunk → n8n → IOC Extraction → VirusTotal & AbuseIPDB → Merge Results → Risk Scoring → Conditional Check → OpenRouter LLM → Email Alert

## 3. Component Explanation

- **Splunk:** Retrieves security events and suspicious IP addresses.
- **n8n:** Orchestrates the complete automation workflow.
- **VirusTotal:** Checks IP reputation and detection results.
- **AbuseIPDB:** Provides IP abuse confidence scores and report counts.
- **Merge:** Combines threat intelligence results.
- **Risk Scoring:** Calculates a risk score based on enrichment results.
- **If Node:** Checks whether the risk score meets the configured threshold.
- **OpenRouter LLM:** Generates an AI-assisted SOC investigation summary.
- **Email:** Sends the generated security alert.

## 4. Expected Output

The system generates a security alert containing the suspicious IP address, risk score, threat intelligence findings, and AI-generated analysis.

## 5. Security Considerations

- API keys are stored using n8n Credentials.
- Sensitive information is not committed to GitHub.
- The workflow is intended for authorized security testing and educational use.