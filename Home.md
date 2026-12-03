# Open Connect collaboration

| Workspace | Use |
| --- | --- |
| [Linear Open Connect](https://linear.app/kairo-casino/project/open-connect-dd5219e98912) | Priorities, issue ownership, and incident follow-up |
| [GitHub repository](https://github.com/hillstreet-org/open-connect) | Code, review, and release history |
| [GitHub Project](https://github.com/orgs/hillstreet-org/projects/2) | Pull request flow and release roadmap |
| [GitBook](https://hillstreet.gitbook.io/open-connect-documentation) | Published Open Connect documentation |
| [Production](https://open-connect.site) | Live application |

## From issue to release

1. Start with a Linear issue and include its identifier in the branch and pull request.
2. Develop on a short-lived branch. Use staging to verify application changes with staging credentials and data.
3. Review the diff and record validation against the PR commit. Merge through GitHub after the release gates pass.
4. Verify the deployed commit and smoke tests on the production domain. Record the evidence and any Sentry incident link in the release issue.

## Agent collaboration

Use ChatGPT/Codex, OpenCode, or Kilo Code on separate branches or worktrees. Put the issue ID, scope, validation commands, and handoff notes in the PR. Context7 is a documentation lookup source. Use scoped credentials for each client and environment, and keep secrets in provider secret stores. Queue work when the free quota is exhausted.
