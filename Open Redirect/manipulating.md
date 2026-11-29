## Open Redirect Leading to Potential Account Takeover (ATO)

**Severity:** Critical 
**Affected Asset:** `https://manipulating.pwnedbox.site`  
**Affected Endpoint:** `/oauth/authorize?client_id=lichess4545&redirect_uri=//bing.com`  
**Affected Functionality:** `https://bing.com` 

## 1. Vulnerability Description

An Open Redirect vulnerability has been identified in the application's redirect functionality. The application fails to properly validate user-controlled redirect parameters, allowing an attacker to redirect legitimate users from the trusted application domain to an attacker-controlled external website.

This vulnerability could be abused in phishing campaigns by crafting legitimate-looking URLs that redirect unsuspecting users to malicious websites designed to collect login credentials or other sensitive information.

Depending on the application's authentication implementation, redirect handling, and additional security weaknesses, this issue may also facilitate OAuth token leakage, session compromise, or potential Account Takeover (ATO).

## 2. Steps to Reproduce

1. Navigate to the vulnerable endpoint.
2. Identify the parameter responsible for controlling the redirect destination.
3. Modify the redirect parameter to point to an external domain.

**Original URL:**
```http
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=https://manipulating.pwnedbox.site/auth/lichess/&response_type=code&scope=preference:read&state=2e7ff275d8de
```

**Modified URL:**
```http
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=//bing.comm
```

4. Open the modified URL in a browser.
5. Observe that the application redirects the user to the externally supplied domain.
6. Verify that the application does not enforce proper destination validation or domain allowlisting.

## 3. Impact

Successful exploitation of this vulnerability could result in:

- **Potential Account Takeover:** Abuse of authentication or OAuth redirect flows may expose authentication credentials or authorization tokens.
- **Credential Theft:** Attackers could redirect users to phishing websites designed to collect usernames and passwords.
- **Session Compromise:** Sensitive session information may be exposed if improperly included in redirect URLs.
- **Sensitive Information Disclosure:** Potential leakage of OAuth authorization codes, access tokens, or other authentication-related information.
- **Mass User Targeting:** Attackers could distribute crafted links to multiple users, potentially affecting a large number of accounts.
- **Phishing Attacks:** Attackers can abuse the trusted application's domain to make malicious links appear legitimate.


## 4. Proof of Concept (PoC)

**Payload:**

```http
https://manipulating.pwnedbox.site/oauth/authorize?client_id=lichess4545&redirect_uri=//bing.comm
```

**Expected Behavior:**

The application should reject unauthorized external redirect destinations and only permit trusted, allowlisted URLs.

**Actual Behavior:**

The application accepts the externally supplied URL and redirects the victim to the attacker-controlled website without appropriate validation.

## 5. Screenshots / Evidence

<img width="1906" height="940" alt="Screenshot 2026-11-29 163901" src="https://github.com/user-attachments/assets/028a3f01-9191-43bf-a2dd-23b8ff324980" />



## 6. Video Demonstration

**PoC Video:** [https://drive.google.com/file/d/1InVtvsDmqYoTFU_tziJYWEQGdw_19U8D/view?usp=sharing]


## 7. Remediation

1. Implement strict URL validation for all redirect parameters.
2. Maintain an allowlist of trusted redirect destinations.
3. Reject arbitrary external URLs and unsupported URL schemes.
4. Prefer relative URLs for internal application redirects.
5. Enforce exact redirect URI validation in OAuth authentication flows.
6. Never expose authentication tokens, session identifiers, or sensitive information through redirect URLs.
7. Implement appropriate cookie security attributes, including `HttpOnly`, `Secure`, and `SameSite`.

## 8. References

- OWASP Unvalidated Redirects and Forwards: https://cheatsheetseries.owasp.org/cheatsheets/Unvalidated_Redirects_and_Forwards_Cheat_Sheet.html
- CWE-601: https://cwe.mitre.org/data/definitions/601.html
- PortSwigger Open Redirection: https://portswigger.net/kb/issues/00500100_open-redirection-reflected
- OWASP Web Security Testing Guide: https://owasp.org/www-project-web-security-testing-guide/
