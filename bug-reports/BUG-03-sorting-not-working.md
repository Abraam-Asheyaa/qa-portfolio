# BUG-03 · Product sorting does nothing for problem_user

**Account:** `problem_user`
**Environment:** Chrome on Windows.

**Steps to reproduce**
1. Log in with `problem_user` / `secret_sauce`
2. On the products page, change the sort dropdown to Price (low to high)

**Expected result:** The products are reordered from cheapest to most expensive.
**Actual result:** The order does not change.

**Reference:** The same steps work correctly with `standard_user`.
**Severity:** Medium
**Priority:** Medium
**Note:** Severity could be argued as High because the feature does not work at all. The rating depends on how important sorting is for this store.
