# Negative Quantity Manipulation Allows Purchase of ₹36,484 Worth of Products for ₹40

**Severity:** Critical

## Description

**Affected URL:** https://controlzone.pwnedbox.site/cart  
**Affected Endpoint:** `POST /cart/update`

The shopping cart allows users to set a product quantity to a negative value. The server does not properly validate the quantity before calculating the cart total.

By intercepting the cart update request and changing the quantity from `1` to `-1`, I was able to make the product's subtotal negative. This negative amount was then deducted from the total price of the other products in the cart.

As a result, I was able to manipulate the total cart value from **₹36,484 to just ₹40** and successfully proceed with placing the order at the manipulated price.

This shows that the server is relying on the submitted quantity without properly validating it, allowing the cart calculation and checkout process to be bypassed.

## Steps to Reproduce

1. Visit https://controlzone.pwnedbox.site/ and log in with a valid account.
2. Add multiple products to your shopping cart.
3. Navigate to the cart page.
4. Intercept the cart update request using Burp Suite.
5. Find the request to `POST /cart/update`.
6. Modify the `quantity` parameter of a product from `1` to `-1`.
7. Forward the modified request.
8. Return to the cart and observe that the application accepts the negative quantity and displays a negative subtotal for that product.
9. Notice that the negative subtotal is deducted from the total amount of the remaining products.
10. Proceed to checkout and place the order.
11. Verify that the order can be placed for the manipulated amount of **₹40 instead of ₹36,484**.

## POC (Proof of Concept)

### 1. Original Request

The original request updates the product quantity to `1`.

```http
POST /cart/update HTTP/2
Host: controlzone.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&product_id=7&quantity=1
```

### 2. Modified Request

I changed the quantity from `1` to `-1`.

```http
POST /cart/update HTTP/2
Host: controlzone.pwnedbox.site
Content-Type: application/x-www-form-urlencoded

_csrf=<CSRF_TOKEN>&product_id=7&quantity=-1
```

The application accepts the negative quantity instead of rejecting the request.

### 3. Result

After modifying the quantity, the cart displayed the following:

| Product | Quantity | Price | Subtotal |
|---|---:|---:|---:|
| SCUF Gaming Valor Pro Wireless | -1 | ₹18,222 | -₹18,222 |
| Nextech Klutch One Gamepad Controller | 7 | ₹2,162 | ₹15,134 |
| Zebronics Max Link Pro Wireless Controller | 1 | ₹2,149 | ₹2,149 |
| Ant Esports MG15 Super Cube Wireless Gamepad | 1 | ₹979 | ₹979 |
| **Total** | | | **₹40** |

The original cart value was ₹36,484. By setting one product's quantity to `-1`, the application deducted ₹18,222 from the total, reducing the payable amount to ₹40.

I was able to proceed with placing the order using the manipulated cart total.

### Screenshot Proof

<img width="1917" height="977" alt="Screenshot 2026-12-01 125216" src="https://github.com/user-attachments/assets/2ad05298-0646-4be6-ab66-819e3498809d" />
<img width="1906" height="1018" alt="Screenshot 2026-12-01 124628" src="https://github.com/user-attachments/assets/c1661ad7-f62e-43cb-8804-39025f03078b" />
<img width="1917" height="1078" alt="Screenshot 2026-12-01 124402" src="https://github.com/user-attachments/assets/4be24fc3-2f58-4329-88e2-9b8d9085ec70" />
<img width="1917" height="691" alt="Screenshot 2026-12-01 124210" src="https://github.com/user-attachments/assets/903538f6-5b87-44a7-8710-3aa150148917" />


### Video PoC

```http
https://drive.google.com/file/d/1yeDQxuh9g2rMeuhX-znrFN32oC07dva-/view?usp=sharing
```

The video demonstrates modifying the cart quantity to a negative value, observing the manipulated total, and proceeding with the order.

## Impact

This vulnerability allows a user to manipulate the cart total by submitting negative product quantities, potentially resulting in products being purchased for significantly less than their actual value.

In my testing, I was able to reduce a cart worth **₹36,484 to ₹40** and successfully proceed with the order.

The potential impact includes:

- **Financial Loss:** The business may fulfil orders while receiving significantly less than the actual product value.
- **Price Manipulation:** Negative subtotals can be used to reduce the price of other products in the cart.
- **Checkout Bypass:** The checkout process accepts a cart containing invalid quantities and manipulated totals.
- **Repeated Exploitation:** The issue may be abused repeatedly across multiple orders, potentially resulting in greater financial losses.
- **Inventory Issues:** Negative quantities may also cause inconsistencies in inventory or order records.

## Remediation

1. Implement server-side validation to reject negative quantities and zero quantities where they are not allowed.
2. Restrict product quantities to valid positive integers within a reasonable maximum limit.
3. Recalculate all cart subtotals and the final payable amount server-side using trusted product prices and validated quantities.
4. Never allow negative product subtotals to reduce the price of other products.
5. Validate the entire cart again during checkout and before creating the order.
6. Reject checkout requests if the cart contains invalid quantities or inconsistent pricing.

## References

- [CWE-1284 – Improper Validation of Specified Quantity in Input](https://cwe.mitre.org/data/definitions/1284.html)
- [CWE-20 – Improper Input Validation](https://cwe.mitre.org/data/definitions/20.html)
- [OWASP Input Validation Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Input_Validation_Cheat_Sheet.html)
- [OWASP Business Logic Security](https://owasp.org/www-community/attacks/Business_logic_vulnerability)
