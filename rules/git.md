---
alwaysApply: true
agents: [main]
---

Never override Git author or committer identity with `git -c user.*`, `GIT_AUTHOR_*`, or `GIT_COMMITTER_*`. The correct global identity is `steve-8000 <stv.z8k@gmail.com>`. Never infer another identity from repository or company information. If a repository genuinely needs another identity, configure it in that repository's `.git/config` and tell the user.

After the first commit in an unfamiliar repository, verify with `git log -1 --format='%an <%ae>'`.

Write commit messages in English, short, and only the essential change. One imperative subject line under ~72 characters, no trailing period. Add a body only when the reason is not obvious from the diff, and keep it to one or two lines. No filler, no restating the diff, no attribution or tool footers; a CI-required `Signed-off-by` trailer is allowed.
