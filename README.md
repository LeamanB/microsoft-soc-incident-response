# Microsoft SOC Incident Response (Microsoft 365 + Sentinel)

Simulation of Incident Response workflows in Microsoft 365 + Sentinel.  
Purpose: show end-to-end SOC capability: detection, triage, containment, hardening.

## Structure
- `/cases/` → documented IR case studies with logs & screenshots
- `/playbooks/` → step-by-step triage/response guides
- `/detections/` → Sentinel KQL queries
- `/assets/` → your exported logs & screenshots

## Cases & Playbooks

| ID        | Title                                    | Trigger                               | ATT&CK Techniques                     |
|-----------|------------------------------------------|---------------------------------------|---------------------------------------|
| CASE-001  | Compromised M365 Account                 | Impossible travel + inbox rule        | T1566.002, T1078, T1110, T1059.001, T1114.003 |
| CASE-002  | OAuth Consent Grant Abuse (Malicious App)| Suspicious enterprise app consent     | T1566.002, T1078, T1528, T1114, T1098.003 |
| PLB-001   | Playbook: Impossible Travel Triage       | Anomalous sign-in                     | T1078, T1110                          |
| PLB-002   | Playbook: OAuth Consent Grant Abuse      | Entra Audit “consent to app” event    | T1528, T1098.003, T1114               |

## Assets placeholders
- `/assets/case-001/` → signinlogs.csv, inboxrule.png, sentinel_alert.png
- `/assets/case-002/` → auditlogs.png, serviceprincipal_signins.csv


