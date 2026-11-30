Follow these steps to create a Pull Request. The target branch is: $ARGUMENTS (default to `develop` if not provided).

## Step 1 — Gather branch info

Run `git branch --show-current` to get the current branch name.
Extract the Jira ticket ID from the branch name (e.g. `feature/SID-1` → `SID-1`).

## Step 2 — Fetch Jira ticket title

Use the MCP Atlassian tool `getJiraIssue` with the extracted ticket ID to get the issue summary as the PR title.

PR title format: `[<ticket-number>]<Jira issue summary>` (no space after `]`, no `[iOS]`)

- Strip the project prefix from the ticket ID and keep only the number, zero-padded to 3 digits (e.g. `SID-1` → `001`, `SID-42` → `042`, `SID-5217` → `5217`)
- Example: `SID-1` 「新增 TODO List」 → `[001]新增 TODO List`

If Jira lookup fails, ask the user to provide the PR title manually (same format).


Wait for the user's confirmation before continuing.

## Step 3 — Detect PR type from branch name

Determine PR type from branch prefix:
- `feature/*` → Feature PR（重點：功能描述、設計決策、測試計畫）
- `fix/*` → Bugfix PR（重點：root cause、影響範圍、驗證方式）
- `chore/*` → Chore PR（重點：變更原因、不破壞現有功能）
- `release/*` → Release PR（重點：版本號、changelog）

Use this type to inform the PR description tone and checklist emphasis.

## Step 4 — Analyze changes

Run these commands and carefully read the output:

```
git log $ARGUMENTS..HEAD --oneline
git diff $ARGUMENTS...HEAD --stat
git diff $ARGUMENTS...HEAD
```

Based on the diff, determine:
- The purpose and goal of the changes (describe in Chinese)
- Key implementation details and technical approach (describe in Chinese)
- Suggested testing steps (describe in Chinese)
- Whether any API / document / test files were modified (for checklist)

## Step 5 — Ask for links and draft option

**Stop and ask the user:**

> 請提供相關連結(沒有的可以跳過)：
> - Jira ticket 連結
> - Figma 連結
> - SA/SD 連結
> - PRD 連結
> - 其他連結
>
> 是否要開為 Draft PR？（默認否）

Wait for the user's reply before continuing.

## Step 6 — Format links

Convert the user-provided links using the following rules:

- **Jira** (URL contains `atlassian.net`): use markdown hyperlink → `[Jira](<url>)`
- **Figma** (URL contains `figma.com`): use markdown hyperlink → `[Figma](<url>)`
- **SA/SD** (user labels it as SA or SD): use markdown hyperlink → `[SA/SD](<url>)`
- **PRD** (user labels it as PRD): use markdown hyperlink → `[PRD](<url>)`
- **Other links**: support multiple URLs, paste each one as-is on a separate line

## Step 7 — Create the PR

All content inside the PR body MUST be written in Chinese, except for proper nouns, technical terms, and code.

Read `.github/PULL_REQUEST_TEMPLATE.md` to get the current PR body structure. Use its content as-is as the template skeleton, then fill in each placeholder line (`-` or empty) with the actual content from previous steps:

- The first section listing links → fill with formatted links from Step 6 (only include links user provided)
- Each content section → fill with Chinese text analyzed in Step 4
- Each checklist item (`- []`) → replace with `- [x]` or `- [ ]` based on diff detection:
  - API: any changes in `*Service*`, `*API*`, `*Networking*`, `*DTO*` files → `[x]`
  - Document: any `.md` files changed → `[x]`
  - Tests: any `*Tests*`, `*Spec*`, `*Mock*` files changed → `[x]`

Then run (add `--draft` flag if user requested draft PR):

```
gh pr create --title "<PR title>" --base $ARGUMENTS --body "$(cat <<'BODY'
<PR body filled from .github/PULL_REQUEST_TEMPLATE.md>
BODY
)"
```

Note: CI will automatically assign the author, add 2 reviewers from the iOS team, and append `Authored by @username` to the PR body. No manual action needed.

## Step 8 — Report result

Output the PR URL and briefly summarize what was filled in. If base branch is not `develop`, remind the user that CI will auto-label it as `not based on develop`.
