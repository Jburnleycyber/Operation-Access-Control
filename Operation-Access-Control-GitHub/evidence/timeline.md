# Sanitized Keycloak event timeline

These entries were transcribed from the lab screenshots. Identifiers and internal network values are omitted. Group names and user context come from the corresponding administrator views. The table is not a raw log export.

| Time (CT), December 8, 2026 | Keycloak record or screen | What it corroborates |
| --- | --- | --- |
| 5:27 p.m. | Admin: `USER / CREATE`, `GROUP_MEMBERSHIP / CREATE` | Created the fictional account and granted Support membership. |
| 5:34 p.m. | User: `LOGIN` for `account-console` | Established successful sign-in before offboarding. |
| 5:45 p.m. | Admin: `GROUP_MEMBERSHIP / DELETE` | Removed Support. The Groups view briefly showed no groups. |
| 5:47 p.m. | Admin: `GROUP_MEMBERSHIP / CREATE` | Granted Finance. The Groups view showed Finance only. |
| 5:49 p.m. | Admin: `USER / UPDATE` | The account was disabled; the subsequent Sessions view still listed one session. |
| 5:51 p.m. | Admin: `USER / ACTION` | The logout action was corroborated by the Sessions view showing no sessions. |
| 5:52 p.m. | Admin: `GROUP_MEMBERSHIP / DELETE` | Removed Finance; the Groups view showed no groups. |
| 5:52 p.m. | User: `LOGIN_ERROR`, reason `user_disabled` | A new Account Console sign-in was denied because the account was disabled. |

The time column shows minute-level precision. The `USER / ACTION` row does not itself name the operation in the visible audit table; the before-and-after Sessions screenshots supply that context.

## Screenshot index

1. [Support membership after onboarding](01-support-only.png)
2. [Finance membership after transfer](02-finance-only.png)
3. [No active Keycloak sessions after logout](03-no-active-sessions.png)
4. [Disabled account with no remaining group memberships](04-no-groups-after-offboarding.png)
5. [Fresh sign-in denied because the account is disabled](05-sign-in-denied.png)

The screenshots above show the fictional account only. The timeline stands in for raw admin and sign-in logs containing internal identifiers.
