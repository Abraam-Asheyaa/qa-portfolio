# BUG-02 · Remove button does nothing on the products page

**Account:** `problem_user`
**Environment:** Chrome on Windows.

**Steps to reproduce**
1. Log in with `problem_user` / `secret_sauce`
2. Click Add to cart on any product
3. Click Remove on the same product

**Expected result:** The product is removed from the cart and the cart badge decreases.
**Actual result:** Nothing happens. The product stays in the cart.

**Scope:** The products page only. Removing the product from the cart page works.
**Severity:** Medium, a workaround exists, but it takes extra steps.
**Priority:** Medium
