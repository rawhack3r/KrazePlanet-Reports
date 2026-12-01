# Client-Side Price Tampering Allows Purchasing Products at ₹2.999 Instead of ₹2,999

## Description

**Affected URL:** https://retailzone.pwnedbox.site/  
**Affected Endpoint:** `POST /subdomains/retailzone/cart/add`

The application's add-to-cart functionality is vulnerable to price manipulation because the product price is being accepted from a client-submitted request without proper server-side validation.

While adding a product to the cart, I intercepted the request and modified the `price` parameter from `2999` to `2.999`. The application accepted the modified value and added the product to the cart at the manipulated price.

I was also able to proceed with checkout and successfully place the order using the modified price, instead of the original product price.

This allows users to manipulate product prices and purchase products for significantly less than their actual cost.

## Steps to Reproduce

1. Visit https://retailzone.pwnedbox.site/.
2. Navigate to a product listing and select a product priced at ₹2,999.
3. Open the product page and select the required size.
4. Click **Add to Cart**.
5. Intercept the `POST /subdomains/retailzone/cart/add` request using Burp Suite.
6. Locate the `price` parameter in the request body.
7. Modify the original value from `2999` to `2.999`.
8. Forward the modified request to the server.
9. Navigate to the shopping cart and verify that the product has been added at the manipulated price.
10. Proceed to checkout and complete the order.
11. Verify that the order is successfully placed using the manipulated price instead of the original price of ₹2,999.

## POC (Proof of Concept)

### 1. Original Request

The original request contains the product's actual price of ₹2,999.

```http
POST /subdomains/retailzone/cart/add HTTP/2
Host: retailzone.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&product_id=8&price=2999&size=S
```

### 2. Modified Request

I modified the `price` parameter from `2999` to `2.999`.

```http
POST /subdomains/retailzone/cart/add HTTP/2
Host: retailzone.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&product_id=8&price=2.999&size=S
```

### 3. Result

The application accepted the modified request and added the product to the cart using the manipulated price instead of the original price.

I was able to proceed with checkout and successfully place the order at the modified price.

**Original product price:** ₹2,999  
**Manipulated price:** ₹2.999  
**Price reduction:** Approximately 99.9%

### Screenshot Evidence

<img width="1917" height="1078" alt="Screenshot 2026-12-01 135054" src="https://github.com/user-attachments/assets/f3fa85cb-111b-4111-934b-af815e891c09" />
<img width="1912" height="772" alt="Screenshot 2026-12-01 135035" src="https://github.com/user-attachments/assets/e30888b5-fe88-4b49-9dc6-c8a2bd3c71c4" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 135017" src="https://github.com/user-attachments/assets/84f292fb-1a6c-49ac-8838-6bbb5dee4c95" />
<img width="1916" height="1078" alt="Screenshot 2026-12-01 134803" src="https://github.com/user-attachments/assets/016ab03d-e9bb-4f75-acf2-e42c765dd26c" />


### Video PoC

```
https://drive.google.com/file/d/1J2crx9Qydj-J4Pki2EL4B8ddCfjPYTs8/view?usp=sharing
```

The video demonstrates intercepting the add-to-cart request, modifying the product price, adding the product to the cart at the reduced price, and successfully completing the order.

## Impact

This vulnerability allows an attacker to manipulate product prices and purchase items for significantly less than their intended selling price.

Potential impacts include:

- **Financial Loss:** The business may fulfil orders while receiving significantly less than the actual product value.
- **Unauthorized Price Changes:** Customers can set product prices to values not authorized by the business.
- **Business Logic Bypass:** The application's pricing controls can be bypassed by modifying client-submitted parameters.
- **Fraudulent Purchases:** Attackers may place orders at manipulated prices, resulting in direct financial losses.
- **Repeated Exploitation:** The vulnerability may be abused across multiple products and orders.
- **Revenue and Inventory Loss:** Successful fraudulent orders can result in inventory being shipped without receiving the expected payment.

In my testing, I was able to manipulate a product priced at ₹2,999 to ₹2.999 and successfully place an order at the reduced price.

## Remediation

1. Never trust client-submitted product prices.
2. Remove the `price` parameter from client-controlled pricing logic.
3. Retrieve the actual product price from the server-side database using the submitted `product_id`.
4. Calculate cart subtotals, discounts, taxes, and final payable amounts exclusively on the server.
5. Revalidate product prices during checkout and before order creation.
6. Ensure that modifying client-side request parameters cannot alter the final payable amount.
7. Validate the product ID, selected size, availability, and price against trusted server-side product records.

## References

- [CWE-472 – External Control of Assumed-Immutable Web Parameter](https://cwe.mitre.org/data/definitions/472.html)
- [CWE-602 – Client-Side Enforcement of Server-Side Security](https://cwe.mitre.org/data/definitions/602.html)
- [OWASP – Business Logic Vulnerabilities](https://owasp.org/www-community/attacks/Business_logic_vulnerability)
- [OWASP Web Security Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)
