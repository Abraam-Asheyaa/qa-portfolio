# TC-04 · Login with a valid username and an empty password

**Preconditions:** The login page is open.
**Environment:** Chrome on Windows.

**Steps**
1. Enter Username: `standard_user`
2. Leave Password empty
3. Click Login

**Expected result:** No login happens and an error message is shown.
**Actual result:** `Epic sadface: Password is required`
**Status:** Pass
**Note:** Together with TC-03 this confirms the validation order: Username first, then Password.
