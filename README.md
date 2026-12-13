# Operation Access Control
![Operation Access Control: Keycloak IAM lab](./Operation-Access-Control-Thumbnail.jpg)
I built a local Keycloak lab to test how employee access should change when someone joins, transfers, and leaves. The people, approvals, and business roles are fictional. I made the changes myself and verified them against Keycloak's account views and event logs.

## What I owned

I configured a separate realm, enabled admin and sign-in event logging, created two department groups, and handled three mock access requests for one non-admin user. I used direct group memberships to model department access. I did not connect this lab to a work tenant, an HR system, or a production application.

**Environment:** Keycloak 26.8.2 on Docker Desktop for Windows, bound to localhost. Test realm: `access-control-lab`. The account used for validation was `jordan.lee`.

## Three access requests

Times below are from the lab on December 8, 2026, Central Time. Approvals are scenario inputs, not events recorded by Keycloak.

| Ticket | Who requested or approved the change | What I did and why | What I verified |
| --- | --- | --- | --- |
| IAM-001 · Onboard | Maya Chen, fictional Support manager | Created Jordan's account and granted `Lab-Support` only. Jordan needed Support membership for the new role; Finance was out of scope. | At 5:27 p.m., the admin log recorded the membership grant. Jordan's only direct group was Support. At 5:34 p.m., Jordan signed in to the Account Console. |
| IAM-002 · Transfer | Fictional Finance manager | Removed `Lab-Support` before adding `Lab-Finance`. The transfer called for replacing the old membership, not accumulating access from both departments. | The admin log showed removal at 5:45 p.m. and the new grant at 5:47 p.m. The Groups view showed no memberships in between and Finance as the only direct membership afterward. |
| IAM-003 · Offboard | Fictional HR representative | Disabled the account, explicitly logged out its existing session, and removed the remaining Finance membership. I kept the account record rather than deleting it so its audit trail could still be reviewed. | At 5:49 p.m., the account was updated. A session was still listed after disabling. After the 5:51 p.m. logout action, Jordan's Sessions view showed none. The 5:52 p.m. membership removal left no groups, and a fresh login at 5:52 p.m. was denied with `LOGIN_ERROR` / `user_disabled`. |

## Illustrated walkthrough

### 1. Onboard Jordan

I granted Support access only. This check confirms that Jordan received the approved group without inheriting Finance access.

![Jordan’s Groups view shows only Support](./evidence/01-support-only.png)

### 2. Replace access after the transfer

I removed Support before adding Finance so Jordan would not keep both sets of permissions. The final Groups view shows Finance only.

![Jordan’s Groups view shows only Finance](./evidence/02-finance-only.png)

### 3. End sessions and remove remaining access

Disabling the account still left a session listed. I explicitly signed out the session, checked that the session list was empty, and removed the remaining group membership.

![No active sessions listed after logout](./evidence/03-no-active-sessions.png)

![No group memberships after offboarding](./evidence/04-no-groups-after-offboarding.png)

### 4. Test a new sign-in

I tried a fresh Account Console sign-in separately. Keycloak denied the attempt because the account was disabled.

![Fresh Account Console sign-in denied](./evidence/05-sign-in-denied.png)

## What I found

The most useful checkpoint came during offboarding: **after I disabled the account, Keycloak still listed the existing Account Console session**. I did not assume the session still worked, or that it was already gone. I ran the logout action, checked that the session list was empty, and then separately verified that a new sign-in was denied. Those are two different checks.

## Evidence and scope

See [the sanitized event timeline and screenshot index](evidence/timeline.md). The public package excludes raw audit screenshots with internal user and group IDs, IP addresses, and login-code identifiers. The evidence verifies group membership changes, Keycloak session removal, and denial of a new Account Console sign-in. It does not establish access to or revocation from a downstream application, or the behavior of tokens already issued to one.
