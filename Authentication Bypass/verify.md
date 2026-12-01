# Email Verification Bypass Through Modified Response

**Severity:** Medium  
**Affected URL:** `https://verify.pwnedbox.site/`  
**Affected Functionality:** SecureApp account registration and email OTP verification  

## 1. Vulnerability Description

The email verification endpoint returns a JSON response containing a `verify` Boolean. A successful OTP submission returns `{"verify":true}`, while an invalid OTP returns `{"verify":false}`.

During testing, the response was modified in Burp Suite from an unsuccessful verification result to a response containing `{"verify":true}`. This demonstrates that the browser can be made to receive a success-shaped response.


## 2. Steps to Reproduce

1. Open `https://verify.pwnedbox.site/` and register a test account using an email address you control.
2. Retrieve the OTP sent to that email address.
3. Submit the OTP through the verification form while capturing traffic in Burp Suite.
4. Observe the request to `POST /?action=verify`.
5. Submit an invalid OTP and note the application's JSON response.
6. In Burp Suite, intercept the response and change the response body to `{"verify":true}`.
7. Forward the modified response.
8. You will be redirect to home page as login.


## 3. Original Request and Responses

### 3.1 Verification request

The following request was captured for the OTP submission:

```http
POST /?action=verify HTTP/2
Host: verify.pwnedbox.site
Content-Length: 45
Sec-Ch-Ua-Platform: "Windows"
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:134.0) Gecko/20100101 Firefox/134.0
Sec-Ch-Ua: "Chromium";v="157", "Not.A.Brand";v="99"
Content-Type: application/json
Sec-Ch-Ua-Mobile: ?0
Accept: */*
Origin: https://verify.pwnedbox.site
Sec-Fetch-Site: same-origin
Sec-Fetch-Mode: cors
Sec-Fetch-Dest: empty
Referer: https://verify.pwnedbox.site/
Accept-Encoding: gzip, deflate, br
Accept-Language: en-US,en;q=0.9
Priority: u=1, i

{"email":"karan@gmail.com112","otp":"082199"}
```

### 3.2 Response for the accepted OTP

```http
HTTP/2 200 OK
Content-Type: application/json

{
  "verify": true,
  "message": "Email verified successfully.",
  "name": "karan@gmail.com",
  "role": "user"
}
```

### 3.3 Response for an invalid OTP

```http
HTTP/2 200 OK
Content-Type: application/json

{
  "verify": false,
  "message": "Invalid OTP. Please try again."
}
```

The endpoint uses HTTP `200 OK` for both outcomes. The application-level `verify` value distinguishes success from failure; the HTTP status alone does not establish that verification succeeded.

## 4. Modified Response

While testing the invalid-OTP flow, the response was modified in Burp Suite to return a success-shaped JSON body:

```http
HTTP/2 200 OK
Content-Type: application/json

{
  "verify": true
}
```

## 5. Expected Secure Behaviour vs. Observed Behaviour

### Expected behaviour if the application is secure

- An invalid or expired OTP must be rejected by the server.
- Changing the response in the browser's proxy must not change the account's verification status on the server.
- Protected endpoints must independently check the server-side verification state.
- A client-side success message or altered JavaScript state must never be sufficient to authorize access.

### Observed behaviour

- The server returned `verify:false` for the invalid OTP.
- A response modified in Burp Suite could be made to contain `verify:true` before it reached the browser.
- The supplied screenshots show the verification page displaying a `Verifying...` state during the captured interaction.


## 6. Screenshots

<img width="1727" height="877" alt="Screenshot 2026-12-01 085850" src="https://github.com/user-attachments/assets/896782b8-7ee5-4135-a618-cd2d8dc89d49" />
<img width="1892" height="1017" alt="Screenshot 2026-12-01 085514" src="https://github.com/user-attachments/assets/60737343-e505-4b0a-a636-1a61183be3b5" />
<img width="1902" height="1032" alt="Screenshot 2026-12-01 085506" src="https://github.com/user-attachments/assets/b5d7b421-1125-46ee-bbd9-ea30f1dbda3f" />
<img width="1917" height="1022" alt="Screenshot 2026-12-01 085304" src="https://github.com/user-attachments/assets/5a652a3f-bdf9-47b4-9dec-e90e5c3bf25b" />



## 7. Video PoC

```http
https://drive.google.com/file/d/1uvgozeu6Wm3P9Oj29gXbh5MwUlWsZQKv/view?usp=sharing
```

The recording should show the invalid-OTP response, the response modification in Burp Suite, and—most importantly—the result of checking verification status through a fresh server-side request or session.

## 8. Impact

- An attacker may be able to complete registration without proving control of the email address.
- Accounts could be created using email addresses the registrant does not control.
- If verified status gates access to application features, an attacker may gain access to functionality intended only for email-verified users.
- This could undermine email ownership checks used by downstream account, notification, or recovery workflows.

## 9. Remediation

**Primary fix: Enforce OTP verification entirely on the server.**

The backend must validate the submitted OTP and update the account's verified status in server-side storage only after successful validation. Never treat a client-controlled response, JavaScript variable, request parameter, or browser state as proof that an email address has been verified. Every protected endpoint must check the authoritative server-side verification status.

## 11. Reference

- OWASP Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP Input Validation Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html
