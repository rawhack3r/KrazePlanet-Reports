# Title
**Race Condition in Team Invitations Allows Duplicate Invitations to Existing Members**

## Description
**Affected URL:** https://condition.pwnedbox.site/

The team invitation functionality is vulnerable to a race condition that allows users to bypass the duplicate invitation restriction.

Normally, when attempting to invite a user who has already been invited or is already a member of the team, the application displays the following message:

> Member Already Exists  
> This user has already been invited or is an active member of this team.

However, this restriction can be bypassed by sending multiple invitation requests simultaneously. When several requests are processed concurrently, the application fails to properly check and enforce the existing membership or invitation status before processing each request.

As a result, multiple invitation emails can be sent to the same email address, even though the application is designed to prevent duplicate invitations.

During testing, sending concurrent requests resulted in approximately 9–10 duplicate invitation emails being sent to the same recipient.

## Steps to Reproduce

1. Go to https://condition.pwnedbox.site and Log in to the application with a valid account.
2. Navigate to the team membership or invitation section.
3. Enter an email address to invite a new member.
4. Send the invitation normally.
5. Attempt to invite the same email address again.
6. Observe that the application displays the **"Member Already Exists"** message and prevents another invitation.
7. Capture the invitation request using Burp Suite.
8. Duplicate the request across multiple Repeater tabs.
9. Send the requests simultaneously using parallel request execution.
10. Observe that the duplicate invitation restriction is bypassed when the requests are processed concurrently.
11. Check the recipient's inbox.
12. Observe that multiple invitation emails have been sent to the same recipient.

## POC (Proof of Concept)

**Endpoint:**

`POST /team/memberships.php`

**Host:**

`condition.pwnedbox.site`

**Request:**

```http
POST /team/memberships.php HTTP/2
Host: condition.pwnedbox.site
Cookie: PHPSESSID=e2d6ee05339a0623ba552daa831aece3
Content-Type: application/x-www-form-urlencoded

authenticity_token=c39a81f08e92a1789b91c7849e7&email=iamppreet%40gmail.com22211&membership%5Badmin%5D=0&membership%5Badmin%5D=1&membership%5Btechnical%5D=0&membership%5Btechnical%5D=1&commit=Send+invitation
```

**Testing method:**

The same invitation request was duplicated across multiple Burp Suite Repeater tabs and sent concurrently.

Due to the race condition, multiple requests passed the duplicate invitation check before the application updated the membership or invitation records.

**Observed result:**

- The application normally prevents inviting an existing member or previously invited user.
- Concurrent requests bypassed this restriction.
- Approximately 9–10 invitation emails were sent to the same recipient.
- The duplicate invitation protection was not consistently enforced under concurrent execution.

**Screenshot:**

<img width="1917" height="1078" alt="Screenshot 2026-12-01 165740" src="https://github.com/user-attachments/assets/9df9ebf8-12c5-4ed8-b7aa-4084773799c6" />
<img width="1915" height="1005" alt="Screenshot 2026-12-01 170205" src="https://github.com/user-attachments/assets/e2573741-f6a4-428d-ad24-b3b2245d8c40" />
<img width="690" height="1000" alt="Screenshot 2026-12-01 170214" src="https://github.com/user-attachments/assets/790f0217-01da-492e-9f52-558e66dc52f3" />


**Video POC:**

```
https://drive.google.com/file/d/1CxL0aqpk_8D8BllxZukT75ePWyLE8t7i/view?usp=sharing
```

## Impact

This vulnerability allows users to bypass the application's duplicate invitation restriction and trigger multiple invitation emails for the same recipient.

Potential impacts include:

- **Email Spam:** A recipient can receive multiple unwanted invitation emails from the same team.
- **Invitation Abuse:** The invitation mechanism can be abused to generate repeated emails without authorization for repeated invitations.
- **Resource Consumption:** Repeated requests may consume application resources and email delivery quota.
- **Reputation Damage:** Abuse of the invitation feature may negatively affect email sender reputation and deliverability.
- **Business Logic Bypass:** The application's duplicate invitation restriction is not reliably enforced during concurrent requests.

## Remediation

1. Enforce duplicate invitation and membership checks on the server side.
2. Perform the duplicate check and invitation record creation atomically within a database transaction.
3. Add a unique database constraint for the combination of team ID and normalized email address for pending invitations and memberships, where appropriate.
4. Ensure concurrent requests cannot create multiple pending invitations for the same recipient and team.
5. Implement idempotency for the invitation submission endpoint.
6. Apply rate limiting to invitation requests.
7. Queue invitation emails only after the invitation record has been successfully created.
8. Log and monitor repeated invitation attempts to identify abuse.

## References

- OWASP – Business Logic Vulnerabilities: https://owasp.org/www-community/attacks/Business_logic_vulnerability
- OWASP – Race Conditions: https://owasp.org/www-community/pages/attacks/race_conditions
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
