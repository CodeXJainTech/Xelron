# Part 4: Technical Communication

**Reviewer's question:**
*"Why did you choose this specific PR over the others? What made it comprehensible to you, and what challenges do you anticipate in implementing it?"*

---

## My Response

I picked PR #3877 because the problem was easy to understand right away. A local server that lets anyone delete your music library with no protection is clearly a bug. The fix — add a flag to block those requests by default — also made sense immediately. I didn't need deep knowledge of how beets works internally to follow it.

The other PR I analyzed (#3145, the playlist plugin) was also understandable but it had more moving parts like reading m3u files, handling relative paths, and some internal query system stuff I wasn't fully sure about. With the readonly PR I felt confident I understood every part from start to finish.

I also have some experience with Flask from a easy projects so things like HTTP status codes, route handlers and app config were already familiar to me. That made reading the code in this PR much easier.

The main challenge I expect in implementing it is making sure both item and album endpoints are covered. Its easy to add the readonly guard to item delete and item patch and then forget that album delete and album patch also exist. A simple mistake like that would leave the album endpoints still open even when readonly is true. Writing a test that checks all four endpoints together would help catch that kind of mistake early.

---

*I declare that all written content in this assessment is my own work, created without the use of AI language models or automated writing tools. All technical analysis and documentation reflects my personal understanding and has been written in my own words.*

*Plus i would like add that i used AI tools to understand some concepts in this work*