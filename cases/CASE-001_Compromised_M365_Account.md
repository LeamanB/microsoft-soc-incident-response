# CASE-001: Compromised Microsoft 365 Account

**Alert:** Impossible travel + inbox forwarding rule + suspicious PowerShell  
**Severity:** High

## Triage
- Query `SigninLogs` for geo anomalies.
- Check `OfficeActivity` for inbox rules.
- Pull `DeviceProcessEvents` for PowerShell with -EncodedCommand.

## Response
- Disable account, revoke tokens, reset password, enforce MFA.
- Remove inbox rules, block external forwarding.
- Isolate device, kill malicious processes.

## Lessons Learned
- Enable CA to block legacy auth.
- Add detection for inbox rules with external forward.
- Automate token revocation on impossible travel + inbox rule combo.

**ATT&CK:** T1566.002, T1078, T1110, T1059.001, T1114.003
