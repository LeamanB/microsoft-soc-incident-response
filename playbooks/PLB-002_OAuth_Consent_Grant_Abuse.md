# Playbook: OAuth Consent Grant Abuse (PLB-002)

1. Validate alert: AuditLogs “consent to app” with risky scopes.
2. Pivot: ServicePrincipalSignInLogs + OfficeActivity.
3. Contain: revoke consent, disable app sign-ins, reset user creds.
4. Eradicate: review/remove risky apps.
5. Harden: enable admin consent workflow, restrict user consent.
6. Document evidence, map ATT&CK.

