# Title
**Race Condition in Flag Submission Allows Duplicate Submissions and Repeated Point Rewards**

## Description
**Affected URL:** https://dropper.pwnedbox.site/

The flag submission functionality is vulnerable to a race condition that allows users to bypass the restriction preventing a flag from being submitted more than once.

Normally, after a user successfully submits a flag, the application prevents further submissions of the same flag and displays the message:

> You have already submitted this flag.

However, this restriction can be bypassed by sending multiple flag submission requests simultaneously. When concurrent requests are processed, the application does not properly enforce the one-time submission restriction, allowing the same flag to be accepted multiple times.

During testing, sending the same submission request in parallel resulted in the flag being accepted approximately 10 times, with points awarded multiple times instead of only once.

## Steps to Reproduce

1. Go to https://dropper.pwnedbox.site/ and log in with a valid account.
2. Navigate to a challenge for which you have obtained the correct flag.
3. Submit the flag normally.
4. Confirm that the submission is successful and points are awarded.
5. Attempt to submit the same flag again.
6. Observe that the application displays the message **"You have already submitted this flag."**
7. Capture the flag submission request using Burp Suite.
8. Duplicate the request across multiple Repeater tabs.
9. Send the duplicated requests simultaneously using parallel request execution.
10. Observe that multiple concurrent requests bypass the duplicate submission restriction.
11. Return to the challenge list and check the completion and points information.
12. Observe that the same flag has been accepted multiple times and additional points have been awarded.

## POC (Proof of Concept)

**Endpoint:**

`POST /submit.php`

**Host:**

`dropper.pwnedbox.site`

**Request:**

```http
POST /submit.php HTTP/2
Host: dropper.pwnedbox.site
Cookie: PHPSESSID=3d7beb58f1e0f8c333c41064ce4dbd36
Content-Type: application/x-www-form-urlencoded

flag=FLAG%5Ea1b2c3d4e5f6g7h8%5E
```

**Testing method:**

The same flag submission request was duplicated across multiple Burp Suite Repeater tabs and sent concurrently.

Because the application does not atomically enforce the duplicate submission restriction, multiple concurrent requests were accepted before the submission state was properly updated.

**Observed result:**

- The flag was successfully submitted once under normal conditions.
- Subsequent sequential submissions were rejected with an "already submitted" message.
- Concurrent submissions bypassed the restriction.
- The same flag was accepted approximately 10 times.
- Points were awarded approximately 9–10 additional times.

**Screenshot Evidence:**

<img width="1916" height="1016" alt="Screenshot 2026-12-01 170652" src="https://github.com/user-attachments/assets/9cd0818f-3b66-4a49-91f6-2cf33a47f82a" />
<img width="1915" height="1078" alt="Screenshot 2026-12-01 171204" src="https://github.com/user-attachments/assets/7969f141-0d96-495f-9e53-f5a23e80153b" />
<img width="1676" height="91" alt="Screenshot 2026-12-01 171453" src="https://github.com/user-attachments/assets/3ab11365-c19f-460c-b09a-1b1917f16185" />

**Video Evidence:**

```
https://drive.google.com/file/d/1QhzYB9INt0ehs_bTsG47To_K99OEvVMG/view?usp=sharing

```

## Impact

This vulnerability allows users to abuse the flag submission system and repeatedly earn points for a challenge that should only reward them once.

Potential impacts include:

- **Point Manipulation:** Users can earn multiple points for submitting the same flag.
- **Leaderboard Manipulation:** Repeated submissions can artificially increase a user's score and ranking.
- **Challenge Integrity Impact:** The intended one-submission-per-flag restriction is bypassed, undermining the fairness of the CTF platform.
- **Reward Abuse:** If points are associated with invitations, achievements, rewards, privileges, or access to private challenges, those systems may also be affected.
- **Business Logic Bypass:** The server fails to enforce the uniqueness of a successful flag submission under concurrent requests.

## Remediation

1. Enforce the one-time flag submission restriction entirely on the server side.
2. Perform the duplicate submission check and successful submission record creation atomically.
3. Add a unique database constraint for the combination of user ID and challenge ID, or user ID and flag/challenge submission record, as appropriate.
4. Ensure that concurrent requests cannot create multiple successful submission records for the same user and challenge.
5. Award points only when a new, unique successful submission record is created.
6. Use database transactions or atomic insert operations to prevent race conditions.
7. Make the scoring operation idempotent so duplicate requests cannot award points repeatedly.
8. Log and monitor repeated concurrent flag submission attempts.

## References

- OWASP – Business Logic Vulnerabilities: https://owasp.org/www-community/attacks/Business_logic_vulnerability
- OWASP – Race Conditions: https://owasp.org/www-community/pages/attacks/race_conditions
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
