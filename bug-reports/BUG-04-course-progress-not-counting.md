# BUG-04 · Course progress counter does not increase after watching a video

**Site:** testing-arabic.com, QA fundamentals course
**Environment:** Chrome on Windows.

**Steps to reproduce**
1. Open the course page
2. Play any lesson video to the end
3. Check the progress counter

**Expected result:** The counter increases by one video.
**Actual result:** The counter stays the same.

**Severity:** High, because the completion certificate depends on this counter.
**Priority:** High, it blocks the user from finishing the course.
**Note:** Unlike the saucedemo defects, there is no workaround here. The user spends real time watching and gets nothing back.
