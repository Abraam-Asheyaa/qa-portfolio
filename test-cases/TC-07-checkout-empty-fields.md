# TC-07 · Checkout with all fields empty

**Preconditions:** One product is in the cart. The checkout information page is open.
**Environment:** Chrome on Windows.

**Steps**
1. Leave First Name, Last Name and Postal Code empty
2. Click Continue

**Expected result:** The user does not move to the next step and an error message is shown.
**Actual result:** `Error: First Name is required`
**Status:** Pass
