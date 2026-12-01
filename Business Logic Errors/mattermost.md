# Email OTP Verification Bypass Through Client-Side Response Manipulation

## Description

**Affected URL:** https://mattermost.pwnedbox.site/  
**Affected Endpoint:** `POST /api/v1/users/verify-email-complete`

The email verification process can be bypassed through client-side response manipulation.

During testing, I observed that the application correctly rejects an invalid OTP and returns `"ok": false` along with an error message. However, by intercepting the server's response using Burp Suite and modifying the response value from `"ok": false` to `"ok": true`, the frontend treats the verification process as successful.

This suggests that the frontend may be relying on the API response to determine whether email verification was successful, without properly enforcing the verification state on the server side.

As a result, an attacker may be able to bypass the email verification flow at the client side without providing a valid OTP.

## Steps to Reproduce

1. Navigate to https://mattermost.pwnedbox.site/
2. Register a new account using an email address that requires verification.
3. Reach the email OTP verification page.
4. Enter an incorrect OTP.
5. Intercept the `POST /api/v1/users/verify-email-complete` request using Burp Suite.
6. Forward the request and observe that the server returns an unsuccessful verification response.
7. Intercept the server response in Burp Suite.
8. Modify the JSON response from `"ok": false` to `"ok": true`, including the account object if necessary to match the successful response format.
9. Forward the modified response to the browser.
10. Observe that the frontend treats the email verification as successful and proceeds to the next step.

## POC (Proof of Concept)

### 1. Request With a Valid OTP

```http
POST /api/v1/users/verify-email-complete HTTP/2
Host: mattermost.pwnedbox.site
Content-Type: application/json

{"email":"karan@gmail.comm1","token":"965535"}
```

**Response:**

```json
{
  "ok": true,
  "account": {
    "email": "karan@gmail.comm1",
    "name": "karan@gmail.comm",
    "company": "karan@gmail.comm"
  }
}
```

### 2. Request With an Invalid OTP

```http
POST /api/v1/users/verify-email-complete HTTP/2
Host: mattermost.pwnedbox.site
Content-Type: application/json

{"email":"karan@gmail.comm77","token":"777777"}
```

**Original server response:**

```json
{
  "ok": false,
  "message": "The verification code is incorrect or has expired."
}
```

The server correctly identifies the submitted OTP as invalid.

### 3. Modified Response

Intercept the invalid OTP response and modify the JSON response to:

```json
{
  "ok": true,
  "account": {
    "email": "karan@gmail.comm77",
    "name": "karan@gmail.comm77",
    "company": "karan@gmail.comm77"
  }
}
```

Forward the modified response to the browser.

### 4. Observed Result

The frontend treats the verification attempt as successful after receiving the modified response, despite the OTP being incorrect.

**Screenshot Evidence:**

<img width="1917" height="917" alt="Screenshot 2026-12-01 154053" src="https://github.com/user-attachments/assets/7ca86720-7de4-408b-835d-66690ff4cea7" />
<img width="1917" height="940" alt="Screenshot 2026-12-01 153835" src="https://github.com/user-attachments/assets/b72e870c-8fc9-48f5-9319-1c950b7584c4" />
<img width="1917" height="878" alt="Screenshot 2026-12-01 153821" src="https://github.com/user-attachments/assets/17334cf6-79e3-4448-9699-bcd87a0e619d" />


**Video PoC:**  

```
https://drive.google.com/file/d/1OBW_iVPtwd-udB9_AIDYw7LP8FbJD5gZ/view?usp=sharing
```

## Impact

This issue may allow an attacker to bypass the email verification interface by manipulating responses received by their own browser.

Potential impacts include:

- **Email Verification UI Bypass:** The frontend may allow users to proceed without entering a valid OTP.
- **Unverified Account Workflow:** Users may be able to continue account setup using an email address they have not verified.
- **Potential Access Control Weakness:** If backend endpoints rely on client-side verification state, unverified accounts may potentially access functionality intended only for verified users.
- **Account Integrity Risks:** Email verification may no longer reliably establish ownership of the email address if subsequent backend operations do not independently enforce verification.

The demonstrated proof of concept confirms client-side behavior can be manipulated. A server-side verification bypass should be confirmed separately by checking whether the account is actually marked as verified on the backend or whether protected actions remain accessible after the manipulation.

## Remediation

1. Treat email verification as a server-side security state, not a frontend-controlled flag.
2. Never rely on client-side response values to establish that an email address has been verified.
3. Validate the OTP on the server and update the account's verified status only after successful validation.
4. Require backend verification status for all protected operations, including account activation and sensitive account functionality.
5. Use server-side session or account state to determine whether verification has been completed.
6. Ensure that modifying an HTTP response in the browser cannot grant access to protected server-side functionality.
7. Implement OTP expiration, attempt limits, and rate limiting to prevent brute-force attempts.

## References

- [OWASP Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html)
- [OWASP Authorization Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP ASVS – Authentication and Verification](https://owasp.org/www-project-application-security-verification-standard/)
