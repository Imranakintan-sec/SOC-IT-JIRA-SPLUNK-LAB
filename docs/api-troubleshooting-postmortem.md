# Postmortem: Windows DNS Timeout & Jira API `400 Bad Request`

## Summary
While testing a simulated Splunk-to-Jira webhook ingestion call from Windows PowerShell 5.1 against `holysec.atlassian.net`, the request failed across three distinct layers before returning to a clean webhook contract.

## Timeline & Root Causes

### 1. Local DNS Timeout (`ERROR_TIMEOUT`)
- **Symptom:** `Resolve-DnsName holysec.atlassian.net` and `Invoke-RestMethod` failed to resolve the host, even though the same site loaded normally in Chrome.
- **Verification:** Querying public resolvers (`1.1.1.1` and `8.8.8.8`) returned valid IP records immediately, confirming the Atlassian domain was healthy and the timeout was local to the Windows default DNS resolver.

### 2. Edge WAF / SNI Rejection (`400 Bad Request`)
- **Symptom:** Sending `POST /rest/api/3/issue` directly to the resolved IP address with a manual `Host: holysec.atlassian.net` header returned `400 Bad Request`—even with a minimal Jira issue payload.
- **Root Cause:** Cloud platforms behind shared CDNs/WAFs rely on proper name-based TLS **SNI** (Server Name Indication) and edge routing. Raw-IP requests with a manual `Host` header are routinely dropped before reaching the application layer.

### 3. PowerShell 5.1 Error Handling
- **Symptom:** `Invoke-WebRequest` threw a terminating exception on HTTP 400 responses even with `-ErrorAction SilentlyContinue`, hiding the response body unless explicitly read via `try/catch` stream handling.

## Remediation & Security Hygiene
- Avoid raw-IP workarounds against cloud-hosted APIs; run production integrations from a host with healthy DNS or a standard webhook runner (e.g., Python `requests`, PowerShell 7+, or Splunk Alert Actions).
- Immediately revoked the temporary API token (`splunk-test-temp`) after testing and added `.env` / `*.token` / `*.key` to `.gitignore`.
