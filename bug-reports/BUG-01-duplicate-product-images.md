# BUG-01 · All product images are identical for problem_user

**Account:** `problem_user`
**Environment:** Chrome on Windows.

**Steps to reproduce**
1. Open saucedemo.com
2. Log in with `problem_user` / `secret_sauce`
3. Look at the product images on the products page

**Expected result:** Each product shows its own image.
**Actual result:** Every product shows the same image.

**Severity:** Medium, nothing is broken functionally, but the page content is wrong.
**Priority:** High, in a store, the image is what tells products apart, so a customer cannot identify what they are buying.

**Reference:** The same page with `standard_user` shows a different image for each product.
