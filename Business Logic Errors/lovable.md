# Subscription Restriction Bypass Allows Unauthorized Access to Premium Features Through Magic Invite Links

## Description

**Affected URL:** https://lovable.pwnedbox.site/  
**Affected Endpoint:** `POST /index.php?action=magic-codes&project_id=7`

The application contains a business logic vulnerability in the magic invite link functionality that allows users to manipulate the access level assigned to invitation links.

The platform restricts certain project access features based on subscription plans. However, the access level parameter can be modified in the request, allowing users to generate invitation links with different permissions than those intended or permitted by their subscription.

During testing, I was able to manipulate the `access_level` parameter in the magic-code generation request and change the permissions associated with the generated invitation link.

This indicates that the application does not properly enforce subscription-based permission restrictions on the server side when generating magic invite links.

## Steps to Reproduce

1. Go to https://lovable.pwnedbox.site/ and Log in to the application using an account that does not have the Pro subscription.
2. Navigate to an existing project.
3. Open the magic invite link or project invitation functionality.
4. Attempt to generate an invitation link with a specific access level.
5. Intercept the request using Burp Suite.
6. Locate the `access_level` parameter in the JSON request body.
7. Modify the access level to another supported value, such as `read` or `edit`.
8. Forward the modified request to the server.
9. Observe that the application processes the request and generates a magic invite link with the manipulated access level.
10. Open the generated invitation link using another account or an unauthenticated browser session.
11. Verify that the invited user receives the permissions associated with the generated link.

## POC (Proof of Concept)

### 1. Original Request

```http
POST /index.php?action=magic-codes&project_id=7 HTTP/2
Host: lovable.pwnedbox.site
Content-Type: application/json

{"access_level":"edit"}
```

### 2. Modified Request

The access level was changed to:

```http
POST /index.php?action=magic-codes&project_id=7 HTTP/2
Host: lovable.pwnedbox.site
Content-Type: application/json

{"access_level":"read"}
```

### 3. Result

The server processes the modified access-level request, allowing the invitation permissions to be manipulated through a client-controlled parameter.

The generated invite link can then be used to access the project with the permission level associated with the modified request.

**Screenshot Evidence:**

<img width="1917" height="1078" alt="Screenshot 2026-12-01 161103" src="https://github.com/user-attachments/assets/9725d233-9020-4242-87a3-a12177e53df5" />
<img width="980" height="598" alt="Screenshot 2026-12-01 161047" src="https://github.com/user-attachments/assets/115e8881-7cdc-4ef0-8948-edf917dadc23" />
<img width="1917" height="550" alt="Screenshot 2026-12-01 160702" src="https://github.com/user-attachments/assets/7a04115e-7a57-45b7-920e-7687f8cd20e7" />
<img width="1917" height="1022" alt="Screenshot 2026-12-01 155148" src="https://github.com/user-attachments/assets/b71212d0-af6c-4d22-ae33-491e7b2645bf" />

**Video PoC:**  

```
https://drive.google.com/file/d/12IcdchrmGfT5o1WPw0-Kbpnlq0oYKyqN/view?usp=sharing
```

## Impact

This vulnerability may allow users to bypass subscription-based restrictions on project sharing and access permissions.

Potential impacts include:

- **Subscription Restriction Bypass:** Users may access or grant functionality that should be restricted to paid subscription plans.
- **Unauthorized Project Access:** Invitation links may grant permissions that were not intended or authorized by the project's owner or subscription tier.
- **Business Logic Manipulation:** Client-controlled access-level parameters can undermine the platform's subscription and permission enforcement.
- **Potential Data Exposure:** Depending on the generated link's permissions, unauthorized users may gain access to private project content.
- **Financial Impact:** Users may bypass paid plan limitations, reducing the platform's subscription revenue.

The issue affects the integrity of subscription-based authorization and project access controls.

## Remediation

1. Enforce subscription plan restrictions on the server side when generating magic invite links.
2. Never rely on client-submitted `access_level` values without validating them against the user's subscription and project permissions.
3. Determine the maximum permitted access level from server-side subscription entitlements.
4. Validate the requesting user's authorization to invite collaborators and grant the requested permissions.
5. Ensure magic invite links cannot grant permissions beyond those allowed by the project owner and subscription plan.
6. Revalidate permissions when an invite link is redeemed, rather than relying solely on the permissions stored during link generation.
7. Log invitation creation and permission changes for auditing and abuse detection.

## References

- [OWASP – Business Logic Security](https://owasp.org/www-community/attacks/Business_logic_vulnerability)
- [OWASP – Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP – Access Control](https://owasp.org/www-project-top-ten/)
