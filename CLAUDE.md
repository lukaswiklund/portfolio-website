# Agent guidelines

## Dictionary

- Verified issue: a code review finding that you have checked against the code yourself and found to be real.

## Commits and pull requests

- Do not add AI attribution: no `Co-Authored-By` trailers for agents, and no "Generated with" footers or similar credit lines in commit messages or pull request descriptions.

When asked to open a PR, review the branch before opening it:

1. Check the code first: fetch and merge `origin/main` into the branch, then run `pnpm fix` (Biome) and `pnpm types:check`, fixing any errors and committing the branch's changes before the review. Two PRs can merge without a conflict and still not type-check together (a call to a function whose signature the other changed).
2. Run `/code-review high` in a subagent that has none of your context, so it reads the diff cold rather than your reasoning about it.
3. Verify the findings, fix the verified issues, run `pnpm fix` and `pnpm types:check` again, and commit.
4. If you fixed anything, review again in a fresh subagent. Repeat until a round has no verified issues. Don't proceed for any reason other than the user asking for it or there are no verified issues left.
5. Push the branch, open the PR, then give the user a short list of what you changed (per finding) and what you ignored and why.
