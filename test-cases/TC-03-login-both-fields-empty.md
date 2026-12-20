# TC-03 · Login with both fields empty

**Preconditions:** The login page is open.
**Environment:** Chrome on Windows.

**Steps**
1. Leave Username empty
2. Leave Password empty
3. Click Login

**Expected result:** No login happens and an error message is shown.
**Actual result:** `Epic sadface: Username is required`
**Status:** Pass
**Note:** The site validates Username first, before checking Password.
