# TC-09 · Checkout without a Postal Code

**Preconditions:** One product is in the cart. The checkout information page is open.
**Environment:** Chrome on Windows.

**Steps**
1. Enter a First Name and a Last Name
2. Leave Postal Code empty
3. Click Continue

**Expected result:** The user does not move on and an error message names Postal Code.
**Actual result:** `Error: Postal Code is required`
**Status:** Pass
