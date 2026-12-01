# Title
**Race Condition in Survey Submission Allows Multiple $100 Credits to Be Earned**

## Description
**Affected URL:** https://race-condition.pwnedbox.site/

The survey submission functionality is vulnerable to a race condition that allows users to bypass the one-time submission restriction and receive multiple rewards for completing the same survey.

Normally, the application allows a workspace to submit the setup survey only once and awards a single $100 credit. After the survey has been completed, subsequent submissions should be rejected with a message indicating that the survey has already been submitted.

However, the restriction can be bypassed by sending multiple survey submission requests simultaneously. When several requests are processed in parallel, the application fails to properly enforce the one-time submission limit, allowing the same survey to be submitted multiple times and awarding credits repeatedly.

During testing, submitting the request concurrently resulted in the survey being processed 10 times, awarding a total of **$1,000 in credits instead of the intended $100**.

## Steps to Reproduce

1. Navigate to https://race-condition.pwnedbox.site/
2. Log in to a workspace account.
3. Navigate to the setup survey.
4. Complete the survey and submit it normally.
5. Confirm that the survey has been completed and that $100 in credits has been awarded.
6. Attempt to submit the survey again normally and observe that the application displays a message similar to:

   > Survey Already Completed  
   > This setup survey has already been submitted for your workspace. Your $100 credit is already active in your billing account.

7. Capture the survey submission request using Burp Suite.
8. Send the same request to multiple Repeater tabs or use a parallel request feature to submit approximately 10–15 requests simultaneously.
9. Observe that concurrent requests bypass the one-time submission restriction.
10. Navigate to the Billing section and check the credit balance and transaction history.
11. Observe that multiple survey rewards have been credited, resulting in approximately $1,000 in credits from repeated submissions.

## POC (Proof of Concept)

**Endpoint:**
`POST /survey.php`

**Host:**
`race-condition.pwnedbox.site`

**Original survey submission request:**

```http
POST /survey.php HTTP/2
Host: race-condition.pwnedbox.site
Cookie: PHPSESSID=e611bb738cd6868cdaa8f6057ce177c7
Content-Type: application/x-www-form-urlencoded

done2=1&crumb=s-1473199596-f5b4521138-%E2%98%83&referral_options%5B%5D=Airport&referral_options%5B%5D=Radio&interest_options%5B%5D=Works+seamlessly+across+all+devices&interest_options%5B%5D=Improve+productivity&software_options%5B%5D=Google+Hangouts%2FChat&software_options%5B%5D=Yammer&company_size=1-9&company_industry=Consumer+Goods
```

**Testing method:**

The same survey submission request was sent concurrently through multiple requests using Burp Suite. Due to the lack of atomic enforcement of the one-time submission restriction, multiple requests were accepted and rewards were credited repeatedly.

**ScreenShot:**

<img width="1917" height="1078" alt="Screenshot 2026-12-01 164002" src="https://github.com/user-attachments/assets/73d977be-1293-476c-8e91-827ab2c1d4db" />
<img width="1062" height="805" alt="Screenshot 2026-12-01 164014" src="https://github.com/user-attachments/assets/2c41c8e8-cded-4b73-9b03-0cfaa017d6e3" />
<img width="1901" height="960" alt="Screenshot 2026-12-01 164431" src="https://github.com/user-attachments/assets/855f3ddf-c578-49ae-96fd-b24bc58b28be" />
<img width="1907" height="945" alt="Screenshot 2026-12-01 164446" src="https://github.com/user-attachments/assets/7722e2ec-1596-4b7c-ba86-1c4c75376317" />


**Video POC:**

```
https://drive.google.com/file/d/1_X8KXPnn1BkN5sk5LY8wBjWPy4UcEHsD/view?usp=sharing

```

## Impact

This vulnerability allows users to abuse the survey reward system and repeatedly obtain credits that are intended to be awarded only once.

Potential impacts include:

- **Financial Loss:** The application awards more credits than intended, resulting in direct financial or promotional-credit losses.
- **Reward Abuse:** Users can repeatedly claim rewards for a survey that is designed to be completed only once.
- **Business Logic Bypass:** The application's one-time submission restriction can be bypassed through concurrent requests.
- **Account Abuse:** An attacker can artificially increase their account or workspace credit balance.
- **Scalable Exploitation:** The issue can potentially be exploited repeatedly or across multiple accounts/workspaces, increasing the overall impact.

In testing, the expected reward was $100, but concurrent submissions resulted in approximately $1,000 in credits being awarded.

## Remediation

1. Enforce the one-time survey submission restriction on the server side.
2. Use an atomic database operation or transaction to check whether the survey has already been completed and record the submission.
3. Ensure the survey completion record and credit award are processed together in a single transaction.
4. Add a unique database constraint for the survey reward per workspace/account to prevent duplicate reward records.
5. Make the reward-crediting operation idempotent so repeated requests cannot award additional credits.
6. Do not rely solely on session checks or application-level checks performed before the reward is credited.
7. Log duplicate submission attempts and monitor for unusual reward-credit activity.

## References

- OWASP – Business Logic Vulnerabilities: https://owasp.org/www-community/attacks/Business_logic_vulnerability
- OWASP – Race Conditions: https://owasp.org/www-community/pages/attacks/race_conditions
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
