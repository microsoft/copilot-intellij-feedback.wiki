# Review large changes in Copilot Chat

If an inline code review reports that the review is too large, you can narrow
the selection or review the changes in Copilot Chat instead.

## Start a review in Chat

1. Open the project you want to review in your JetBrains IDE.
2. Open GitHub Copilot Chat and start a new session.
3. Select the **Copilot** agent provider (shown as **Copilot CLI** in some versions)
   and **Agent** mode, if a mode selector is available.
4. Check your unsaved changes. Save the edits you want the agent's file and Git
   tools to see, or explicitly attach the current content. Do not assume that
   a Git diff includes unsaved editor changes.
5. Enter `/review`. Add a description to make the scope clear, then send it.

For example:

```text
/review Review my uncommitted changes for bugs.
```

To limit the review to particular files, use project-relative paths:

```text
/review Review only the uncommitted changes in src/example.ts and tests/example.test.ts.
```

When moving from the Commit panel, name the files you had checked. That selection
is not automatically transferred to Chat. For a whole-file or selected-code review,
explicitly say what to review and attach the relevant file or code.

## What to expect

- Results appear in Chat. Do not expect them to appear as the original inline
  review comments or offer the same Apply controls.
- The agent can inspect repository context using the tools available in that
  session. Check the session's model and permission settings, and review tool
  permission requests when shown.
- Chat also has context and usage limits. For a very large change, review one
  related group of files at a time and ask for a final cross-file pass.
- This workflow is for size limits, not a way around organization policies.
  Keep excluded files and content out of the review.
- If Copilot or `/review` is unavailable, check that the plugin is up to date,
  you are signed in, and your account and organization allow the feature.
