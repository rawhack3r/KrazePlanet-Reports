# Unicode Domain Character Substitution Bypasses Email Invitation Restrictions

## Description

**Affected URL:** https://frontegg.pwnedbox.site

The user invitation functionality has a domain restriction bypass vulnerability. The organization has a policy that blocks invitations to certain email domains, such as `yopmail.com`.

When attempting to invite an address using the blocked domain, the application correctly displays an error message:

> Sorry, you can't invite users with this domain due to your organization's restrictions.

However, I found that this restriction can be bypassed by replacing a character in the email domain with a visually similar Unicode character. Specifically, I used the Unicode character `İ` (Latin capital letter I with dot) in place of the regular `i` in the domain.

Using the modified email address `email@yopmaİl.com`, the application accepted the invitation and successfully sent the invitation email, even though the domain restriction was intended to block the original domain.

This indicates that the domain restriction validation does not properly handle Unicode characters or normalize email domains before applying the organization's restriction policy.

## Steps to Reproduce

1. Log in to https://frontegg.pwnedbox.site/
2. Navigate to the **Invite Users** section.
3. Attempt to invite a user with an email address belonging to the restricted domain `yopmail.com`.
4. Observe that the application blocks the invitation and displays the organization's domain restriction message.
5. Try again using a modified email address with a visually similar Unicode character in the domain, such as `email@yopmaİl.com`.
6. Click **Send invites**.
7. Observe that the application accepts the email address and displays a successful invitation message.
8. Open the application's webmail feature and check the inbox for the modified email address.
9. Verify that the invitation email was successfully delivered and contains the account activation link.

## POC (Proof of Concept)

### 1. Blocked Email Address

Attempting to invite an address using the restricted domain:

```text
a@yopmail.com
```

The application displays the following message:

> Blocked: a@yopmail.com — Sorry, you can't invite users with this domain due to your organization's restrictions.

### 2. Modified Email Address

I replaced the regular `i` character in the domain with the Unicode character `İ`:

```text
email@yopmaİl.com
```

### 3. Result

The application accepted the modified email address and displayed a successful invitation message:

> Invite sent to email@yopmaİl.com

The invitation email was also received in the application's webmail interface, containing the welcome message and account activation link.

This confirms that the domain restriction can be bypassed using Unicode character substitution.

### Screenshot Evidence

<img width="1917" height="1065" alt="Screenshot 2026-12-01 145503" src="https://github.com/user-attachments/assets/8d58f469-c602-437b-b6e8-64ac8258c94a" />
<img width="1917" height="987" alt="Screenshot 2026-12-01 145346" src="https://github.com/user-attachments/assets/9b924143-9566-4153-a4f9-4e838fda6d88" />
<img width="1917" height="1057" alt="Screenshot 2026-12-01 145131" src="https://github.com/user-attachments/assets/9dda974d-ae2f-430e-94f0-f3b4c99c3188" />


### Video PoC

```text
https://drive.google.com/file/d/1f-aGEsCkgCZvLDKXrDC2eHX8OSW65HqK/view?usp=sharing
```
## Impact

This vulnerability allows users to bypass an organization's email domain restrictions when inviting new members.

Depending on the purpose of the restriction, potential impacts include:

- **Organization Policy Bypass:** Users can invite email addresses belonging to domains that administrators intended to block.
- **Unauthorized Account Invitations:** Users may invite accounts from prohibited email providers or domains.
- **Security Control Bypass:** Domain-based restrictions become ineffective when Unicode variations are accepted without proper normalization.
- **Potential Abuse of Invitations:** Attackers may use the bypass to create accounts through restricted email providers, potentially undermining the organization's access control and onboarding policies.
- **Administrative Policy Violation:** Organizations lose the ability to reliably enforce their configured email domain restrictions.

During testing, an invitation to the blocked domain was rejected, while a Unicode-modified version was accepted and the invitation email was successfully delivered.

## Remediation

1. Normalize email domains before applying domain restrictions.
2. Convert internationalized domain names into a consistent canonical representation using IDNA processing where appropriate.
3. Validate the normalized domain against the organization's blocked and allowed domain lists.
4. Reject unsupported or suspicious Unicode characters in email domains if internationalized domains are not intended to be supported.
5. Apply the same domain validation during invitation creation, account activation, and registration.
6. Ensure the email address used for policy validation is consistent with the address used for delivery and account creation.
7. Avoid relying solely on visual string comparisons or simple substring matching for domain restriction enforcement.

## References

- [OWASP – Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [Unicode Technical Standard #46 – Unicode IDNA Compatibility Processing](https://unicode.org/reports/tr46/)
- [RFC 5890 – Internationalized Domain Names for Applications](https://datatracker.ietf.org/doc/html/rfc5890)
- [CWE-20 – Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)
