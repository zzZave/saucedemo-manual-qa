# Bug Reports

## BUG-001: Product images do not match product names for problem_user

- **Related Test:** TC-039
- **Environment:** Windows 11, Mozilla Firefox, SauceDemo
- **Severity:** Medium
- **Priority:** High

### Steps to Reproduce
1. Open https://www.saucedemo.com.
2. Log in using `problem_user`.
3. Navigate to the Products page.
4. Inspect the images of all six products.

### Expected Result
Each product should display its corresponding product image.

### Actual Result
All six products display mismatched images that do not correspond to their respective product names.

### Screenshot
`BUG-001-problem-user-images.png`

---

## BUG-002: Last Name input overwrites First Name for problem_user

- **Related Test:** TC-040
- **Environment:** Windows 11, Mozilla Firefox, SauceDemo
- **Severity:** High
- **Priority:** High

### Steps to Reproduce
1. Open https://www.saucedemo.com.
2. Log in using `problem_user`.
3. Add a product to the cart.
4. Proceed to Checkout.
5. Enter a First Name.
6. Type characters into the Last Name field.

### Expected Result
First Name and Last Name should accept and retain their respective values independently.

### Actual Result
Typing in the Last Name field causes the First Name field's value to be replaced character by character. The Last Name field remains empty, preventing the user from proceeding to the Checkout Overview page.

### Screenshot
`BUG-002-problem-user-checkout.png`

---

## BUG-003: Finish button does not complete order for error_user

- **Related Test:** TC-041
- **Environment:** Windows 11, Mozilla Firefox, SauceDemo
- **Severity:** High
- **Priority:** High

### Steps to Reproduce
1. Open https://www.saucedemo.com.
2. Log in using `error_user`.
3. Add a product to the cart.
4. Proceed to Checkout.
5. Enter checkout information where possible.
6. Click Continue.
7. On the Overview page, click Finish.

### Expected Result
The order should complete and display the order confirmation page.

### Actual Result
Clicking Finish produces no response. The order cannot be completed.

### Screenshot
`BUG-003-error-user-finish.png`

---

## BUG-004: Product sorting does not work correctly for problem_user

- **Related Test:** TC-042
- **Environment:** Windows 11, Mozilla Firefox, SauceDemo
- **Severity:** Medium
- **Priority:** High

### Steps to Reproduce
1. Open https://www.saucedemo.com.
2. Log in using `problem_user`.
3. Navigate to the Products page.
4. Select Price (low to high).
5. Inspect the product order.

### Expected Result
Products should be arranged from the cheapest to the most expensive.

### Actual Result
Products were not arranged correctly from lowest to highest price.

### Screenshot
`BUG-004-problem-user-sorting.png`
