# SOC, Security Engineering & IT Support Lab (Jira + Splunk)

Demonstrates cross-role operational workflows across:
- **IT / Tech Support:** Ticket intake, MFA/VPN/hardware triage (`HELP-1` to `HELP-3`).
- **SOC Analyst:** Phishing & RDP alert triage (`SOC-1`, `SOC-2`) and formal Tier 2 / SecEng escalation handoffs.
- **Security Engineer:** Jira REST API v3 payload modeling, credential hygiene, and edge/DNS troubleshooting.

## Artifacts
- Escalation handoff on `SOC-1` (`screenshots/12-soc-escalation-handoff.png`)
- Sanitized Splunk-to-Jira ingestion contract (`integrations/splunk-to-jira/`)
- Postmortem on Windows DNS timeouts and edge WAF `400` responses (`docs/api-troubleshooting-postmortem.md`)
- API troubleshooting screenshot: PowerShell 5.1 DNS workaround & HTTP `400` response (`screenshots/jira-splunk-powershell.png`)
