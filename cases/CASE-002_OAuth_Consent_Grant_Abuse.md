# CASE-002: OAuth Consent Grant Abuse

**Alert:** Entra AuditLogs → "Consent to application granted" with risky scopes  
**Severity:** High

## Triage
- AuditLogs → who consented, which app, which permissions.
- ServicePrincipalSignInLogs → evidence of token use.
- OfficeActivity → mailbox/file access.

## Response
- Revoke consent, disable service principal.
- Reset user creds, enforce MFA, revoke sessions.
- Review enterprise apps for other risky consents.

## Lessons Learned
- Require admin approval workflow for app consents.
- Detection for risky scopes (Mail.Read, Files.Read.All).
- Educate users about consent prompts.

**ATT&CK:** T1528, T1098.003, T1114, T1078, T1566.002
