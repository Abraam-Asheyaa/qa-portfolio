# TC-08 · Checkout with only First Name filled

**Preconditions:** One product is in the cart. The checkout information page is open.
**Environment:** Chrome on Windows.

**Steps**
1. Enter a First Name
2. Leave Last Name and Postal Code empty
3. Click Continue

**Expected result:** The user does not move on and an error message names the next missing field.
**Actual result:** `Error: Last Name is required`
**Status:** Pass
