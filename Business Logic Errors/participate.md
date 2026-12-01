## Titel
2FA Requirement Bypass Through Report Collaboration

## Description

**Affected URL:** https://participate.pwnedbox.site/

The application allows users to collaborate on reports submitted to programs that require Two-Factor Authentication (2FA). However, I found that the 2FA requirement is not properly enforced for collaborators.

A user with 2FA enabled can create and submit a report to a program that requires 2FA and allows collaboration, then invite another account that does not have 2FA enabled as a collaborator.

After the invited user accepts the collaboration invitation, they are able to access the report even though their account does not meet the program's 2FA requirement.

This allows users without 2FA enabled to access reports protected by a program-level 2FA requirement through the collaboration feature, effectively bypassing the intended security restriction.

## Steps to Reproduce

- Open https://participate.pwnedbox.site/ and sign in 

1. Create two accounts:
   - **Account A:** 2FA enabled.
   - **Account B:** 2FA disabled.

2. Log in using Account A.

3. Select a program that requires 2FA and allows report collaboration.

4. Create a report using Account A.

5. Add Account B as a collaborator on the report.

6. Submit the report.

7. Observe that the collaboration invitation is sent successfully to Account B.

8. Log in using Account B and accept the collaboration invitation.

9. Open the shared report.

10. Observe that Account B can access the report despite not having 2FA enabled.

## POC (Proof of Concept)

### Accounts Used

- **Account A:** `@karan777` — 2FA enabled
- **Account B:** `@karan77` — 2FA disabled

### Demonstration

1. A report is created and submitted by Account A, which has 2FA enabled.
2. Account B, which does not have 2FA enabled, is added as a collaborator.
3. The collaboration invitation is successfully sent.
4. Account B accepts the invitation.
5. Account B can access the report without enabling 2FA.

### Screenshot Evidence

<img width="952" height="956" alt="Screenshot 2026-12-01 152728" src="https://github.com/user-attachments/assets/fbefb1b7-36c2-4c5e-af2f-87a60012e7f9" />

## Impact

This vulnerability allows users who do not have Two-Factor Authentication enabled to access reports belonging to programs that explicitly require 2FA.

Potential impacts include:

- **2FA Enforcement Bypass:** Users can access protected reports without meeting the program's mandatory 2FA requirement.
- **Sensitive Information Exposure:** Reports may contain vulnerability details, proof-of-concept code, affected endpoints, and other confidential security information.
- **Increased Risk of Data Breaches:** If a collaborator's password is compromised, the absence of 2FA removes an additional layer of account protection for accessing shared reports.
- **Security Policy Violation:** Program-level security requirements can be bypassed through the collaboration functionality.
- **Unauthorized Access to Report Data:** Collaborators who do not satisfy the required security controls can still view sensitive report contents.

The vulnerability defeats the purpose of requiring 2FA for accessing reports by allowing the collaboration workflow to grant access without verifying the invited user's 2FA status.

## Remediation

1. Enforce the program's 2FA requirement for every user accessing a report, including collaborators.
2. Validate the invited collaborator's 2FA status before sending or accepting collaboration invitations.
3. Prevent users without 2FA enabled from being added to reports belonging to programs that require 2FA.
4. Revalidate 2FA requirements when the invitation is accepted and whenever the report is accessed.
5. Do not rely solely on the report creator's 2FA status to protect shared reports.
6. Apply the same security requirements consistently across report creation, submission, collaboration, invitation acceptance, and report viewing.

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Multi-Factor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)
- [OWASP Access Control Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Access_Control_Cheat_Sheet.html)
