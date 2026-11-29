## Title

Reflected XSS to Account Takeover

**Affected URL:** https://pixeleet.pwnedbox.site

**Vulnerability Type:** Reflected Cross-Site Scripting (XSS)

**Severity:** Critical

## Description
A Reflected Cross-Site Scripting (XSS) vulnerability was identified in the application. User-supplied input is reflected in the HTTP response without proper sanitization or output encoding, allowing JavaScript execution in the victim's browser.


## Steps to Reproduce

1. Visit the Affected URL :- https://pixeleet.pwnedbox.site/index.php?search=%22%3E%3Cimg+src%3Dx+onerror%3Dalert%28document.cookie%29%3E

2. Observe that JavaScript executes in the browser.

**Affected Parameter:** https://pixeleet.pwnedbox.site/index.php?search=

XSS payload used in the vulnerable parameter:

   ```html
       "><img src=x onerror=alert(document.cookie)>
   ```

3. In pop-pu window you can see the cookies

   ```html
       PHPSESSID=5b78a4e4b9a47d06c8224558f0d0c2eb
   ```
4. In another browser or private in which you are not already login by console or cookie editor extensions you can import that cookies we got from the pop-up and after refresh you are login sucessfully, now attacker can do anyting with account delete, change password and many things.
  
## Proof of Concept (POC)

### Screenshot


<img width="932" height="842" alt="Screenshot 2026-11-29 123554" src="https://github.com/user-attachments/assets/461db0d4-ef21-47e4-86f7-a09238ad8e49" />
<img width="1917" height="772" alt="Screenshot 2026-11-29 122609" src="https://github.com/user-attachments/assets/2227ac34-023f-4558-9e6f-903a05647cfb" />
<img width="1917" height="698" alt="Screenshot 2026-11-29 122558" src="https://github.com/user-attachments/assets/70f0698b-b768-446a-94f0-60753f6c7663" />



### Video Demonstration


**Video Link:** [https://drive.google.com/file/d/13EsKyEwtKzCpYyr67lFYU2E25DIZg_Cn/view?usp=sharing]


## Impact

- **Account Takeover:** Stealing session cookies through `document.cookie` , potentially allowing attackers to hijack user accounts, and can lead to Account Takeover.
- **Sensitive Data Theft:** Accessing personal information, API responses, and other sensitive data available to the victim's browser by using payloads.
- **Credential Theft:** Injecting fake login forms to capture users' login credentials.



## Remediation

- Context-Aware Output Encoding: Properly encode user-controlled input before rendering it in HTML, attributes, JavaScript, or other contexts.
- HTML Sanitization: Use a maintained HTML sanitization library, such as DOMPurify, when user-submitted HTML is required.
- Session Cookie Protection: Configure session cookies with HttpOnly, Secure, and appropriate SameSite attributes to reduce session-related risks.
- Web Application Firewall (WAF): If available, deploy or configure a WAF with appropriate XSS detection and filtering rules to help detect and block common malicious payloads.


### References

These are useful technical references for understanding and documenting XSS impact:

1. [PortSwigger – Cross-Site Scripting and Impact](https://portswigger.net/web-security/cross-site-scripting)
2. [PortSwigger – Exploiting XSS Vulnerabilities](https://portswigger.net/web-security/cross-site-scripting/exploiting)
3. [OWASP – Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
4. [OWASP – XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
5. [Microsoft – Weaponizing Cross-Site Scripting](https://www.microsoft.com/en-us/msrc/blog/2025/11/weaponizing-cross-site-scripting-when-one-bug-isnt-enough)
