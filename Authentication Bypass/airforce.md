## Title

**Broken Authorization on Current User API Leading to Account Takeover**

**Severity:** Critical (if unauthorized server-side account access is confirmed)

## Description

**Affected URL:** https://airforce.pwnedbox.site/  
**Affected Endpoint:** `GET /api/v2.0/users/current`

A authentication and authorization vulnerability was identified in the current-user API endpoint.

The endpoint is intended to return the currently authenticated user's account information and should only be accessible to users with a valid authenticated session.

During testing, accessing the endpoint without valid authentication returned `401 Unauthorized`. However, manipulating the HTTP response status to `200 OK` changed the application's apparent authorization state.

If the application relies on client-side HTTP response handling instead of enforcing authorization on the server, this weakness could allow unauthorized access to protected account functionality.

## Steps to Reproduce

1. Navigate to https://airforce.pwnedbox.site/.
2. Open Burp Suite and intercept application requests.
3. Access the current-user API endpoint without an authenticated session.
4. Send the following request:

   ```http
   GET /api/v2.0/users/current HTTP/2
   Host: airforce.pwnedbox.site
   Accept: application/json
   ```

5. Observe the original response:

   ```http
   HTTP/2 401 Unauthorized
   Content-Type: application/json; charset=utf-8

   {
     "errors": [
       {
         "code": "AUTHORIZED",
         "message": "Authorized"
       }
     ]
   }
   ```

6. Modify the HTTP response status to `200 OK` in a controlled test environment.
7. Observe whether the frontend incorrectly treats the request as authenticated.
8. Attempt to access protected account functionality.
9. Verify whether protected API requests are accepted by the server without valid authentication.

## POC (Proof of Concept)

### Original Request

```http
GET /api/v2.0/users/current HTTP/2
Host: airforce.pwnedbox.site
Accept: application/json
```

### Original Response

```http
HTTP/2 401 Unauthorized
Content-Type: application/json; charset=utf-8

{
  "errors": [
    {
      "code": "AUTHORIZED",
      "message": "Authorized"
    }
  ]
}
```

### Modified Response

```http
HTTP/2 200 OK
Content-Type: application/json; charset=utf-8
```

### Evidence

**Screenshot **

<img width="1917" height="1078" alt="Screenshot 2026-12-01 120341" src="https://github.com/user-attachments/assets/4a98b985-ac6c-4c9d-938d-70ab6efe57a9" />
<img width="1917" height="1070" alt="Screenshot 2026-12-01 120301" src="https://github.com/user-attachments/assets/0f38dd3b-f102-4cc3-9c5a-dcc1255675f3" />
<img width="1917" height="1032" alt="Screenshot 2026-12-01 120012" src="https://github.com/user-attachments/assets/222b84cb-612f-4146-8cf6-00d567b00149" />


**Video PoC:**

```http
https://drive.google.com/file/d/1K7z20Xc-hhhy-07A7JDEilq5_RDlLYZ6/view?usp=sharing
```

## Impact

If server-side authorization can be bypassed, an attacker couldly:

- **Account Takeover:** Gain unauthorized access to victim accounts without valid authentication.
- **Authentication Bypass:** Circumvent the application's login protections.
- **Sensitive Data Exposure:** Access private account information and confidential user data.
- **Unauthorized Account Operations:** Perform actions using the privileges of the affected account.
- **Account Compromise:** Compromise the confidentiality and integrity of user accounts.

**Severity: Critical**, if complete unauthorized account access is confirmed.

## Remediation

1. Enforce authentication and authorization checks on the server for every protected API endpoint.
2. Never rely on client-side HTTP response status or frontend state to establish authentication.
3. Require a valid, server-verified session before returning current-user information.
4. Ensure unauthorized requests consistently return `401` or `403` without exposing protected data.
5. Implement server-side access controls to prevent unauthorized access to other users' accounts.

## References

- OWASP Authorization Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html
- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- CWE-862 – Missing Authorization: https://cwe.mitre.org/data/definitions/862.html
- CWE-863 – Incorrect Authorization: https://cwe.mitre.org/data/definitions/863.html
- CWE-287 – Improper Authentication: https://cwe.mitre.org/data/definitions/287.html
