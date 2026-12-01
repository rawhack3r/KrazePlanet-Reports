## Title
**Race Condition in OTP Resend Functionality Bypasses Rate Limit and Cooldown Restrictions**

## Description

**Affected URL:** https://counter.pwnedbox.site/verify.php  
**Affected Endpoint:** `POST /resend.php`

The OTP resend functionality is vulnerable to a race condition that allows the resend limit and cooldown restrictions to be bypassed by sending multiple requests simultaneously.

The application is intended to limit OTP resends to a maximum of 3 attempts and enforce a 30-second cooldown between requests. However, when multiple resend requests are sent in parallel, the application does not properly synchronize or atomically validate and update the resend counter.

As a result, multiple concurrent requests are processed before the rate-limit state is updated, allowing the OTP to be sent significantly more times than the permitted limit.

During testing, sending multiple concurrent requests resulted in the OTP being sent approximately 8–9 times, despite the configured limit of 3 attempts and 30-second cooldown.

## Steps to Reproduce

1. Navigate to https://counter.pwnedbox.site/
2. Start the OTP verification process for an account.
3. Send a legitimate OTP resend request and observe the resend limit and cooldown behavior.
4. Capture the resend request using Burp Suite.
5. Send the captured request to Burp Repeater.
6. Duplicate the request across multiple Repeater tabs (approximately 10–15 requests).
7. Configure the requests to be sent simultaneously using Burp Suite's parallel request functionality.
8. Send all the requests concurrently.
9. Observe that multiple requests are processed successfully and OTP messages are sent despite the configured resend limit and cooldown restrictions.
10. Verify that the OTP resend limit has been bypassed and that approximately 8–9 OTP messages are received.

## POC (Proof of Concept)

**Endpoint Request:**

```http
POST /resend.php HTTP/2
Host: counter.pwnedbox.site
Cookie: PHPSESSID=[REDACTED]
Content-Length: 0
Origin: https://counter.pwnedbox.site
Referer: https://counter.pwnedbox.site/verify.php
```

**Testing Method:**

The same resend request was duplicated across approximately 10–15 requests and sent concurrently using Burp Suite.

**Observed Result:**

The application processed multiple concurrent resend requests, allowing OTP messages to be sent approximately 8–9 times instead of enforcing the maximum of 3 attempts and a 30-second cooldown.

**Screenshot Evidence:**

<img width="1917" height="796" alt="Screenshot 2026-12-01 162542" src="https://github.com/user-attachments/assets/6cd34fda-6159-48c3-9ca9-d1e34a5159b3" />
<img width="1917" height="432" alt="Screenshot 2026-12-01 162519" src="https://github.com/user-attachments/assets/bb5047f4-70a3-47f7-8b2d-edbf0ca2f05e" />
<img width="1906" height="1078" alt="Screenshot 2026-12-01 161810" src="https://github.com/user-attachments/assets/8e6ee536-a17a-42fb-982b-a9b1ffe02b15" />


**Video PoC:**  

```
https://drive.google.com/file/d/1-mr1zifQ48hAzMwvkvWlQz7snoOkuutb/view?usp=sharing

```


## Impact

This vulnerability allows an attacker to bypass OTP resend restrictions, potentially resulting in:

- **Rate-limit bypass:** The configured maximum number of OTP resend attempts can be exceeded.
- **SMS/Email abuse:** Repeated OTP messages can be sent to a victim, potentially causing spam, notification flooding, and service costs.
- **Denial of service:** Repeated OTP requests may disrupt the victim's ability to receive or use legitimate verification messages.
- **Increased attack surface:** Weaknesses in OTP rate limiting can make authentication and account verification controls easier to abuse.
- **Financial impact:** If OTP delivery uses paid SMS or email services, repeated requests can increase operational costs.

## Remediation

1. Enforce OTP resend limits on the server side.
2. Implement atomic rate-limit checks and updates to prevent concurrent requests from bypassing the counter.
3. Use database transactions, atomic operations, or locking mechanisms when validating and updating resend counters.
4. Enforce cooldowns using server-side timestamps rather than client-side logic.
5. Apply rate limits across the relevant account, verification session, destination address, and IP address.
6. Ensure concurrent requests cannot generate or send multiple OTPs when the cooldown is active.
7. Consider temporary blocking or progressive delays when excessive resend attempts are detected.
8. Log OTP resend activity and alert on abnormal request patterns.

## References

- OWASP – Authentication Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Authentication_Cheat_Sheet.html
- OWASP – Race Conditions: https://owasp.org/www-community/pages/vulnerabilities/race_conditions
- OWASP – Forgot Password Cheat Sheet: https://cheatsheetseries.owasp.org/cheatsheets/Forgot_Password_Cheat_Sheet.html
