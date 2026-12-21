# BUG-04 · Course progress counter does not increase after watching a video

**Site:** testing-arabic.com, QA fundamentals course
**Environment:** Chrome on Windows.

**Steps to reproduce**
1. Open the course page
2. Play a lesson video to the end
3. Check the progress counter

**Expected result:** The counter increases by one video.
**Actual result:** The counter stays the same.

**Not verified yet**
- Whether the same thing happens at normal playback speed. The first observation was made with the video sped up, so playback rate is a possible cause.
- Whether it repeats in another browser.
- Whether the certificate download is blocked as well.

**Severity:** Medium until the checks above are done. If the counter never moves regardless of speed or browser, it becomes High, because the completion certificate depends on it.
**Priority:** High, because it blocks the user from finishing the course.
