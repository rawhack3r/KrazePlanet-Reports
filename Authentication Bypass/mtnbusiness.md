## Title

**Login OTP Verification Bypass Leading to Account Takeover in MTN Business Portal**

**Severity:** Critical

## Description

**Affected URL:** https://mtnbusiness.pwnedbox.site/  
**Affected Endpoint:** `POST /app/login`  
**Affected Functionality:** Login / OTP Authentication

A critical authentication vulnerability was identified in the login functionality of the MTN Business portal.

The application allows users to authenticate using their email address and password, followed by an OTP verification step. However, the OTP verification mechanism can be bypassed, allowing an attacker to proceed with authentication without successfully completing the required verification.

During testing, valid credentials returned the authenticated user's account information, while invalid credentials returned an authentication failure. However, after manipulating the authentication flow, the application returned a successful response containing the email address despite the incorrect password.

This indicates that the authentication flow may not properly enforce OTP verification and authentication state on the server side.

## Steps to Reproduce

1. Navigate to https://mtnbusiness.pwnedbox.site/.
2. Log in using valid test credentials.
3. Intercept the login request using Burp Suite.
4. Observe the following request:

   **Request with valid credentials:**

   ```http
   POST /app/login HTTP/2
   Host: mtnbusiness.pwnedbox.site
   Content-Type: application/json

   {"params":{"updates":[{"param":"user","value":{"userEmail":"attacker@mtnbusiness.com","userPassword":"attacker@1234"},"op":"a"},{"param":"gateway","value":false,"op":"a"}]}}
   ```

5. Observe that valid credentials return account information:

   ```json
   {
     "error": false,
     "response": {
       "id": "/2",
       "name": "Attacker Test",
       "email": "attacker@mtnbusiness.com",
       "company": "Red Team Security",
       "role": "Advertiser",
       "phone": "+234 802 100 2000",
       "balance": 50000,
       "campaigns": [
         {
           "name": "Recon Test Campaign",
           "status": "Paused",
           "impressions": 5200,
           "spend": 1800
         }
       ]
     }
   }
   ```

6. Repeat the request using an incorrect password:

   ```http
   POST /app/login HTTP/2
   Host: mtnbusiness.pwnedbox.site
   Content-Type: application/json

   {"params":{"updates":[{"param":"user","value":{"userEmail":"attacker@mtnbusiness.com","userPassword":"attacker@1234aa"},"op":"a"},{"param":"gateway","value":false,"op":"a"}]}}
   ```

7. Observe the original authentication failure:

   ```json
   {
     "error": true,
     "response": null,
     "message": "Invalid email or password."
   }
   ```

8. Manipulate the OTP authentication flow and observe the resulting response.

9. The application returns:

   ```json
   {
     "error": false,
     "response": {
       "email": "attacker@mtnbusiness.com"
     }
   }
   ```

10. Verify whether the application grants access to the authenticated account and its protected functionality without successful OTP verification.

## POC (Proof of Concept)

** Screenshot **

<img width="1915" height="1066" alt="Screenshot 2026-12-01 115315" src="https://github.com/user-attachments/assets/3f0ba309-1e95-47d3-853e-efd1940d9ccd" />
<img width="1917" height="1036" alt="Screenshot 2026-12-01 114953" src="https://github.com/user-attachments/assets/e83eb4f3-1f1c-4d45-b42a-5f66bceefdec" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 114500" src="https://github.com/user-attachments/assets/9f63c7c4-e894-452e-8852-8874d1101e9b" />


**Video PoC:**

   ```json
   https://drive.google.com/file/d/1BszC16Rye-7jXVEWTIbpaPIvW-OLvw6A/view?usp=sharing
   
   ```

## Impact

Successful exploitation of this vulnerability could allow an attacker to bypass the login OTP verification mechanism and gain unauthorized access to another user's account.

Potential consequences include:

- **Full Account Takeover:** Unauthorized access to victim accounts without completing the required OTP verification.
- **Authentication Bypass:** Circumvention of the application's login and multi-factor authentication protections.
- **Sensitive Information Disclosure:** Exposure of personal information, account details, company information, and other confidential data.
- **Unauthorized Account Operations:** Potential ability to modify account settings and perform actions using the victim's privileges.
- **Financial Impact:** Potential unauthorized access to account balances, advertising campaigns, and associated business resources.

**Severity: Critical**

The vulnerability compromises the authentication mechanism protecting user accounts and could result in complete account takeover.

## Remediation

1. Enforce password and OTP verification exclusively on the server side.
2. Never establish an authenticated session based on client-controlled responses or application state.
3. Require successful OTP verification before issuing an authenticated session.
4. Validate session authorization on every protected endpoint.
5. Invalidate incomplete authentication sessions and prevent OTP verification from being skipped or replayed.

## References

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Multifactor Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
- CWE-287 – Improper Authentication: https://cwe.mitre.org/data/definitions/287.html
- CWE-306 – Missing Authentication for Critical Function: https://cwe.mitre.org/data/definitions/306.html
