# Race Condition in Coupon Application Allows Multiple Discounts and Reduced-Price Orders

**Severity:** High

## Description

**Affected URL:** https://controllers.pwnedbox.site/subdomains/controllers/

**Affected Endpoint:** `POST /subdomains/controllers/cart/apply-coupon`

The coupon application functionality is vulnerable to a race condition. The application does not properly handle multiple simultaneous requests to apply the same coupon code.

By sending multiple requests to the coupon application endpoint in parallel using Burp Suite, I was able to apply the same discount coupon multiple times, bypassing the restriction that only one coupon should be used per order.

As a result, the discount was applied multiple times to the cart, significantly reducing the final payable amount. The application accepted the manipulated cart total and allowed me to proceed with checkout and successfully place the order.

This indicates that the coupon validation and discount calculation are not properly protected against concurrent requests.

## Steps to Reproduce

1. Navigate to https://controllers.pwnedbox.site/subdomains/controllers/cart.
2. Add products to the cart.
3. Apply a valid discount coupon (for example, `WELCOME20`).
4. Intercept the coupon application request using Burp Suite.
5. Send the intercepted request to Burp Repeater.
6. Create multiple copies of the same request.
7. Configure the requests to be sent simultaneously using Burp Repeater's parallel request functionality.
8. Send the requests in parallel.
9. Refresh or revisit the cart and observe that the coupon discount has been applied multiple times, resulting in an unexpectedly large discount.
10. Proceed to checkout and complete the order using the manipulated total.

## POC (Proof of Concept)

### 1. Coupon Application Request

The following request is used to apply the coupon:

```http
POST /subdomains/controllers/cart/apply-coupon HTTP/2
Host: controllers.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&coupon_code=WELCOME20
```

### 2. Exploitation

I sent multiple identical coupon application requests concurrently through Burp Suite Repeater.

Instead of correctly enforcing the coupon restriction, the application processed the concurrent requests in a way that allowed the discount to be applied multiple times.

### 3. Observed Result

After sending the parallel requests, the cart displayed the following order summary:

| Description | Amount |
|---|---:|
| Subtotal | ₹44,999 |
| Coupon Discount | -₹44,890 |
| Shipping | ₹9,900 |
| **Final Total** | **₹10,009** |

The coupon discount was applied multiple times, resulting in a significantly reduced payable amount.

The application also allowed me to continue through checkout and successfully place the order using the manipulated discount.

### Screenshot Evidence

<img width="322" height="462" alt="Screenshot 2026-12-01 132537" src="https://github.com/user-attachments/assets/c5d4d724-178a-4abf-b502-91639b1a71fe" />
<img width="1917" height="996" alt="Screenshot 2026-12-01 132253" src="https://github.com/user-attachments/assets/e1f62591-bb5e-451f-b048-f804d46bcbc2" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 132217" src="https://github.com/user-attachments/assets/cc87c340-3dc6-4f03-b071-e9cd23d613c5" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 131708" src="https://github.com/user-attachments/assets/3678edda-124e-4e25-b297-49cf0ed7cf7b" />
<img width="945" height="990" alt="Screenshot 2026-12-01 131651" src="https://github.com/user-attachments/assets/e854c48e-09d4-4347-9e23-2865eb8d6009" />


### Video PoC

```http
https://drive.google.com/file/d/1X_6F5-hc4KCwnWt0ozgTVFXZiGFjporm/view?usp=sharing
```

The video demonstrates sending multiple coupon application requests in parallel, observing the increased discount in the cart, and successfully proceeding with the order.

## Impact

This vulnerability allows users to abuse concurrent coupon application requests to receive discounts beyond the intended coupon value or usage restrictions.

Potential impacts include:

- **Financial Loss:** The business may fulfil orders at significantly reduced prices due to excessive coupon discounts.
- **Coupon Restriction Bypass:** The restriction allowing only one coupon per order can be bypassed through concurrent requests.
- **Unauthorized Discounts:** Users may receive discounts exceeding the intended promotional value.
- **Fraudulent Orders:** Attackers may place orders at manipulated prices, resulting in direct financial losses.
- **Repeated Exploitation:** The issue may be abused repeatedly or automated to exploit multiple orders.
- **Promotion Abuse:** Coupon limits and promotional rules may become ineffective when requests are processed concurrently.

During testing, the cart subtotal was ₹44,999, while the coupon discount reached ₹44,890, with the application still allowing checkout at a total of ₹10,009.

## Remediation

1. Enforce coupon eligibility and usage restrictions on the server side for every request.
2. Ensure coupon application is atomic so concurrent requests cannot apply the same coupon multiple times.
3. Use database transactions and appropriate locking mechanisms when updating coupon usage and cart discounts.
4. Track coupon application state and prevent duplicate redemption for the same cart or order.
5. Recalculate discounts from trusted server-side data instead of accumulating discount values from repeated requests.
6. Validate the final payable amount during checkout and order creation.
7. Ensure concurrent requests cannot bypass coupon usage limits, maximum discount amounts, or one-coupon-per-order restrictions.

## References

- [CWE-362 – Concurrent Execution Using Shared Resource with Improper Synchronization](https://cwe.mitre.org/data/definitions/362.html)
- [CWE-841 – Improper Enforcement of Behavioral Workflow](https://cwe.mitre.org/data/definitions/841.html)
- [OWASP – Business Logic Vulnerabilities](https://owasp.org/www-community/attacks/Business_logic_vulnerability)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
