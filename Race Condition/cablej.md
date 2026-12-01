## Title
Race Condition in Upvote/Downvote Functionality Allows Multiple Votes from a Single User

## Description
**Affected URL:** https://cablej.pwnedbox.site/
**Affected Endpoint:** `POST /vote.php`

The application is intended to allow each user to vote only once on a specific item (upvote or downvote). However, the voting mechanism is vulnerable to a race condition when multiple voting requests are submitted concurrently.

By sending multiple requests simultaneously, the application's vote restriction can be bypassed, allowing a single user to register multiple votes for the same item. During testing, a single downvote action was successfully processed multiple times, resulting in approximately 6–7 votes being registered instead of one.

This indicates that the vote validation and vote insertion/update operations are not handled atomically.

## Steps to Reproduce
1. Go to https://cablej.pwnedbox.site/ and Log in to the application with a valid user account.
2. Navigate to the page containing the item/definition you want to vote on.
3. Submit a downvote normally and observe that the application is designed to restrict voting to one vote per user.
4. Capture the voting request using a web proxy.
5. Duplicate the captured request into approximately 10–15 requests.
6. Send the duplicated requests concurrently using a parallel request feature.
7. Observe that multiple requests are processed successfully.
8. Verify that multiple downvotes have been registered from the same account for the same item.

## POC (Proof of Concept)

**Endpoint:**
`POST https://cablej.pwnedbox.site/vote.php`

**Request parameters:**
- `defid`: `5`
- `direction`: `down`

**Captured HTTP request:**
```http
POST /vote.php HTTP/2
Host: cablej.pwnedbox.site
Content-Type: multipart/form-data

defid=5
direction=down
```

The same request was submitted concurrently in multiple instances.

**Observed result:**
A single user's downvote was successfully registered approximately 6–7 times, bypassing the intended one-vote-per-user restriction.


**ScreenShot**

<img width="1917" height="1078" alt="Screenshot 2026-12-01 172119" src="https://github.com/user-attachments/assets/57dcd8b3-fca8-4b96-b571-3b6180e76b1e" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 172213" src="https://github.com/user-attachments/assets/2eb98715-a9a0-42d6-818f-be2a0af79da7" />


**Video Poc**

```
https://drive.google.com/file/d/1NDKU0LPwPgHt5gtTbgPb6X5oEEmZfe5_/view?usp=sharing
```
## Impact
- **Vote manipulation:** A user can artificially increase or decrease an item's vote count.
- **Integrity compromise:** The voting system's results and rankings can be manipulated.
- **Abuse of reputation mechanisms:** Items or users may gain or lose reputation unfairly.
- **Restriction bypass:** The one-vote-per-user business rule is not reliably enforced under concurrent requests.
- **Potential automated exploitation:** The issue could be exploited by scripts or automated clients to manipulate voting results at scale.

## Remediation
1. Enforce the one-vote-per-user restriction on the server side.
2. Add a database-level unique constraint on the combination of user ID and item/definition ID.
3. Use atomic database transactions for vote validation and insertion/update.
4. Avoid relying on a separate "check whether the user has voted" query followed by an insert without transactional protection.
5. Handle duplicate vote attempts gracefully and return an appropriate response.
6. Consider rate limiting voting requests as an additional defense, but do not rely on rate limiting as the primary fix.

## References
- CWE-362: Concurrent Execution using Shared Resource with Improper Synchronization (Race Condition)
- CWE-367: Time-of-check Time-of-use (TOCTOU) Race Condition
- OWASP: Business Logic Vulnerabilities
