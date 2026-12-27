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

```

## Demo & Screenshots

> **Note:** All public IP addresses shown in the demo/screenshots belong to temporary AWS EC2 lab instances that were terminated post-demo. API keys and personal credentials have been rotated or omitted.

### 1. Shuffle SOAR Workflow Execution
End-to-end orchestration from Wazuh webhook trigger → SHA-256 regex extraction → VirusTotal v3 enrichment → TheHive 5 alert creation (`201 Created`) → Email notification.

![Shuffle SOAR Workflow](assets/shuffle_canvas.jpg)

### 2. Wazuh Discover Telemetry
Windows 11 Sysmon telemetry (`originalFileName: mimikatz.exe`) triggering custom Rule `100002` (`T1003` — OS Credential Dumping).

![Wazuh Discover Telemetry](assets/wazuh_dashboard.jpg)

### 3. TheHive 5 Automated Alert
Structured `HIGH` severity alert created automatically by the `soar` service account with endpoint path and file hashes (`MD5`, `SHA-256`, `IMPHASH`).

![TheHive 5 Alert](assets/thehive_alert.jpg)
    
