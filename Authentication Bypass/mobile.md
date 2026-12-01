## OTP Verification Bypass Leading to Account Takeover

## Description

**Affected URL:** `https://mobile.pwnedbox.site/`

**Affected Functionality:** Login / OTP Verification

The login functionality contains an OTP verification bypass that allows authentication to proceed without entering a valid OTP.

When an incorrect OTP is submitted, the application returns `"verify": false`. However, modifying the response to `"verify": true` causes the application to treat the OTP verification as successful.

This behavior allows an attacker to bypass the OTP verification step and potentially gain unauthorized access to user accounts.

## Steps to Reproduce

1. Navigate to `https://mobile.pwnedbox.site/`.
2. Initiate the login process using a registered phone number.
3. Proceed to the OTP verification page.
4. Intercept the OTP verification request using Burp Suite.
5. Submit an incorrect OTP, for example `111111`.

**Request:**
```http
POST /?action=verify HTTP/2
Host: mobile.pwnedbox.site
Content-Type: application/json

{"phone":"+919876543212","otp":"111111"}
```

6. Observe that the server responds with an unsuccessful verification status.

**Response:**
```json
{
  "verify": false,
  "message": "Incorrect OTP. Please try again."
}
```

7. Intercept the server response and modify the JSON response from `"verify": false` to `"verify": true`.
8. Forward the modified response to the browser.
9. Observe that the application treats the OTP verification as successful and proceeds with the login flow.
10. Verify whether authenticated account functionality and protected endpoints are accessible without a valid OTP.

## POC (Proof of Concept)

** Screenshot**

<img width="1917" height="1078" alt="Screenshot 2026-12-01 093156" src="https://github.com/user-attachments/assets/7f76f88a-18d5-4072-8c0b-d409380e29e3" />
<img width="1901" height="1022" alt="Screenshot 2026-12-01 093055" src="https://github.com/user-attachments/assets/2265f9dc-83f4-40b7-96f8-87c8fe3b244e" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 092914" src="https://github.com/user-attachments/assets/95faefac-e091-4631-bbb7-9b7f0f0c61d3" />


**. Video Demonstration**

```json

https://drive.google.com/file/d/1qwOJtrgjRS024uHDtOvjcVk9i8bZ43-i/view?usp=sharing

```

## Impact

An attacker may be able to bypass OTP-based authentication and gain unauthorized access to user accounts.

Potential security consequences include:

- Account takeover through OTP verification bypass.
- Unauthorized access to victim accounts.
- Exposure of sensitive personal and account information.
- Unauthorized access to wallet information and other account functionality.
- Potential financial impact if wallet or payment operations are accessible.

**Severity:** Critical (subject to confirmation of server-side authenticated access).

## Remediation

1. Enforce OTP verification entirely on the server side.
2. Never rely on client-controlled authentication flags or modified HTTP responses.
3. Create authenticated sessions only after successful server-side OTP validation.
4. Require valid session tokens for all protected API endpoints.
5. Implement OTP expiration, single-use enforcement, and rate limiting.

## References

- https://owasp.org/www-project-web-security-testing-guide/
- https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html
