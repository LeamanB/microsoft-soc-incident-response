# Playbook: Impossible Travel (PLB-001)

1. Validate alert in Sentinel (user, IPs, countries).
2. Query SigninLogs, OfficeActivity, DeviceProcessEvents.
3. Decide compromise likelihood.
4. Contain: disable user, revoke tokens, reset password, enforce MFA.
5. Remove inbox rules, revoke OAuth consents.
6. Isolate endpoint, kill processes.
7. Recover: apply CA policies, re-enable user.
8. Document and map to ATT&CK.

