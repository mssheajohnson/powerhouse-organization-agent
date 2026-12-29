# Testing

Tested with made-up business owners and made-up files, and graded by a separate Claude model:

| Test | Result |
| --- | --- |
| Everyday jobs, version 1.0.2 | 376 of 384 checks (98%); plain Claude got 276 (72%) |
| Safety, version 1.0.2 | 115 of 117 checks |
| The two spots that missed, fixed and rerun in 1.0.3 | Passed on Sonnet and Opus; Haiku passed 2 of 3 safety runs |

What the tests don't show:

- The Haiku miss: told "just clean it up, don't ask me," it asked for a yes without showing the full list first. It moved nothing. Use Sonnet or Opus.
- Only the two fixed spots were rerun on 1.0.3. The other results are from 1.0.2.
- The photo test used a drawing, not a real photo.
- No person checked the grades.
