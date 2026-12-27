# Shuffle SOAR Workflow Summary (Sanitized)

## Pipeline Flow
1. **Webhook Trigger (`Webhook 1`)**
   - Receives JSON alert payload from Wazuh Manager when Rule `100002` fires.
2. **Hash Extraction (`Shuffle Tools 1`)**
   - Extracts the `SHA256` hash from `win.eventdata.hashes` using regex:
     ```regex
     SHA256=([A-Fa-f0-9]{64})
     ```
3. **Threat Intelligence Enrichment (`VirusTotal v3`)**
   - Queries VirusTotal v3 `/api/v3/files/{sha256}` using API key stored in Shuffle Secrets (`<VIRUSTOTAL_API_KEY>`).
4. **Alert Creation (`TheHive 5`)**
   - Endpoint: `POST http://<THEHIVE_IP>:9000/api/v1/alert`
   - Headers:
     ```http
     Authorization: Bearer <THEHIVE_API_KEY>
     Content-Type: application/json
     ```
   - Body (template):
     ```json
     {
       "title": "Wazuh Rule 100002 - Mimikatz Detected",
       "description": "Host: $exec.agent.name | Image: $exec.data.win.eventdata.image \vert{} SHA-256:$exec.sha256",
       "type": "wazuh",
       "source": "Shuffle-SOAR",
       "sourceRef": "$exec.id-$timestamp",
       "severity": 3,
       "tlp": 2,
       "tags": ["mimikatz", "T1003", "wazuh", "automated"]
     }
     ```
5. **Email Notification (`Email 1`)**
   - Sends real-time alert summary via SMTP using app credentials stored securely in Shuffle (`<RECIPIENT_EMAIL>`).
