# Automated SOC Detection & Incident Response Pipeline

An end-to-end open-source **SOAR / SOC automation lab** hosted on AWS EC2 that detects credential-dumping activity (**Mimikatz**) in real time, enriches file hashes with **VirusTotal**, creates structured alerts in **TheHive 5**, and dispatches email notifications via **Shuffle**.

## Architecture

```mermaid
flowchart LR
    A[Windows 11 Endpoint<br/>Sysmon + Wazuh Agent] -->|Event Logs| B[Wazuh Manager<br/>Rule 100002]
    B -->|Webhook Trigger| C[Shuffle SOAR<br/>Orchestration]
    C -->|Regex Hash Extract| D[VirusTotal v3 API<br/>SHA-256 Enrichment]
    D -->|HTTP POST /api/v1/alert| E[TheHive 5<br/>reda-soc-automation]
    E -->|201 Created| F[Email Notification<br/>Real-Time Alert]
