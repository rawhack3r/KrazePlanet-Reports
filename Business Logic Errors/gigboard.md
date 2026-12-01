# Trial Duration Manipulation Allows Extending a 7-Day Free Trial to 7,000 Days

## Description

**Affected URL:** https://gigboard.pwnedbox.site/ 
**Affected Endpoint:** `POST /upgrade/trial`

The free trial functionality is vulnerable to business logic manipulation because the server accepts the trial duration directly from the client without properly validating the allowed number of days.

Normally, users are supposed to receive a 7-day Pro trial. However, by intercepting the trial activation request and modifying the `trial_days` parameter, I was able to change the trial duration from `7` days to `7000` days.

The application accepted the modified request and granted the extended trial, allowing access to the Pro plan for a significantly longer period than intended.

## Steps to Reproduce

1. Visit https://gigboard.pwnedbox.site/ and log in using a valid account.
2. Navigate to the upgrade page.
3. Select the Pro plan and initiate the free trial.
4. Intercept the `POST /upgrade/trial` request using Burp Suite.
5. Locate the `trial_days` parameter in the request body.
6. Change its value from `7` to `7000`.
7. Forward the modified request to the server.
8. Observe that the application accepts the modified trial duration instead of enforcing the intended 7-day limit.
9. Visit the account or subscription page and verify that the Pro trial has been extended to 7,000 days.

## POC (Proof of Concept)

### 1. Original Request

The original request starts a Pro trial for 7 days.

```http
POST /upgrade/trial HTTP/2
Host: gigboard.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&plan=pro&trial_days=7
```

### 2. Modified Request

I modified the `trial_days` parameter from `7` to `7000`.

```http
POST /upgrade/trial HTTP/2
Host: gigboard.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&plan=pro&trial_days=7000
```

### 3. Result

The server accepted the modified request and granted the Pro trial for **7,000 days instead of the intended 7 days**.

This allows a user to bypass the intended trial duration restriction and retain Pro plan access for an extended period without paying for a subscription.

### Screenshot Evidence

<img width="1015" height="1058" alt="Screenshot 2026-12-01 133720" src="https://github.com/user-attachments/assets/4753dd11-5fc7-412e-9daf-5531d0155c5c" />
<img width="1906" height="1078" alt="Screenshot 2026-12-01 133620" src="https://github.com/user-attachments/assets/b1c4f2f2-a287-474c-bbd8-fa50c4969640" />
<img width="1917" height="1030" alt="Screenshot 2026-12-01 133610" src="https://github.com/user-attachments/assets/edccf6ff-1515-437d-b57b-219f1b36fbe2" />


### Video PoC

```http
https://drive.google.com/file/d/1KpB012-d9RVYX5nXNLwjLeu6FB-hUHxF/view?usp=sharing
```

The video demonstrates modifying the trial duration in the intercepted request and verifying that the application accepts the extended trial.

## Impact

This vulnerability allows users to bypass the intended free-trial limitation and obtain extended access to paid features without a valid subscription.

Potential impacts include:

- **Subscription Abuse:** Users can extend their free Pro trial far beyond the intended duration.
- **Revenue Loss:** Users may access paid features for an extended period without subscribing.
- **Business Logic Bypass:** The application's subscription and trial restrictions can be bypassed by modifying client-submitted parameters.
- **Unauthorized Premium Access:** Users may retain premium functionality for years without paying.
- **Repeated Exploitation:** If the endpoint allows trial activation repeatedly, users may abuse it to maintain or extend trial access.

In my testing, I was able to change the intended trial duration from **7 days to 7,000 days**, which is approximately 19 years.

## Remediation

1. Do not accept trial duration values from the client.
2. Set the trial duration using a fixed server-side configuration.
3. Ignore or reject unexpected `trial_days` values submitted in the request.
4. Validate trial eligibility on the server before activating a subscription.
5. Ensure users cannot repeatedly activate or extend trials beyond the intended limit.
6. Calculate subscription start and expiration dates server-side.
7. Revalidate subscription status and trial eligibility whenever premium features are accessed.

## References

- [OWASP – Business Logic Vulnerabilities](https://owasp.org/www-community/attacks/Business_logic_vulnerability)
- [CWE-20 – Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)
- [CWE-602 – Client-Side Enforcement of Server-Side Security](https://cwe.mitre.org/data/definitions/602.html)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
