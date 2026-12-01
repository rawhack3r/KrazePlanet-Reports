## OTP Verification Bypass via Response Manipulation

## Description

**Severity:** High  
**Affected URL:** `https://verify.pwnedbox.site/`  
**Affected Endpoint:** `POST /?action=verify`  
**Affected Functionality:** Account Registration, Email OTP Verification and Login

The application allows an attacker to bypass email OTP verification by manipulating the verification response through an intercepting proxy such as Burp Suite.

During testing, an invalid OTP was submitted to the verification endpoint. The server initially returned:

```json
{
  "verify": false,
  "message": "Invalid OTP. Please try again."
}
```

By modifying the response to:

```json
{
  "verify": true
}
```

the application accepted the verification as successful.


## Steps to Reproduce

1. Navigate to `https://verify.pwnedbox.site/`.
2. Register a new account using an email address you control.
3. Retrieve the OTP sent to the registered email address.
4. Open Burp Suite and enable Proxy Intercept.
5. Submit an incorrect OTP through the verification form.
6. Intercept the request:

```http
POST /?action=verify HTTP/2
Host: verify.pwnedbox.site
Content-Type: application/json

{"email":"karan@gmail.com112","otp":"082199"}
```

7. Observe the original server response:

```json
{
  "verify": false,
  "message": "Invalid OTP. Please try again."
}
```

8. Modify the intercepted response body to:

```json
{
  "verify": true
}
```

9. Forward the modified response to the browser.
10. Observe that the application accepts the verification as successful.
11. Proceed with the login process using the account credentials.
12. Observe that login succeeds despite the incorrect OTP.

## POC (Proof of Concept)

### 1. Original Request

```http
POST /?action=verify HTTP/2
Host: verify.pwnedbox.site
Content-Type: application/json

{"email":"karan@gmail.com112","otp":"082199"}
```

### 2. Original Response — Invalid OTP

```http
HTTP/2 200 OK
Content-Type: application/json

{
  "verify": false,
  "message": "Invalid OTP. Please try again."
}
```

### 3. Modified Response — Verification Accepted

The response was modified in Burp Suite:

```http
HTTP/2 200 OK
Content-Type: application/json

{
  "verify": true
}
```

### 4. Actual Result

After modifying the response, the application accepted the verification process, and I successfully logged in using the account credentials despite submitting an incorrect OTP.

### Screenshots

<img width="1727" height="877" alt="Screenshot 2026-12-01 085850" src="https://github.com/user-attachments/assets/ffa64f06-a861-419c-8c96-8b3689d9b558" />
<img width="1892" height="1017" alt="Screenshot 2026-12-01 085514" src="https://github.com/user-attachments/assets/0347b2f3-e8ad-46ec-b8ec-374c4f790055" />
<img width="1917" height="1022" alt="Screenshot 2026-12-01 085304" src="https://github.com/user-attachments/assets/a79a19d9-e213-4134-9167-1db199bd5a6c" />


### Video PoC

```html
https://drive.google.com/file/d/1uvgozeu6Wm3P9Oj29gXbh5MwUlWsZQKv/view?usp=sharing
```


The video demonstrates the complete reproduction process, including submitting an incorrect OTP, modifying the response in Burp Suite, and successfully logging into the account.

## Impact

This vulnerability completely undermines the application's email OTP verification mechanism.

An attacker can bypass the email verification process by manipulating the verification response, allowing account verification and successful authentication without providing the correct OTP.

Security consequences include:

- **Email Verification Bypass:** Accounts can be verified without proving ownership of the registered email address.
- **Unauthorized Account Registration:** Attackers can complete registration without possessing the corresponding email verification code.
- **Authentication Control Bypass:** The application accepts authentication following an unsuccessful OTP verification.
- **Account Integrity Compromise:** The application's email ownership verification mechanism becomes ineffective.



## Remediation

**Primary Fix: Enforce OTP Verification Exclusively on the Server Side.**

1. Validate OTPs on the backend and never trust client-side verification responses.
2. Update the account's verified status in the database only after successful server-side OTP validation.
3. Ensure login and all protected endpoints independently enforce the server-side email verification status.


## References

1. OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
2. OWASP Application Security Verification Standard (ASVS): https://owasp.org/www-project-application-security-verification-standard/
