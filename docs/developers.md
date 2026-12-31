[CODX.ninja](../README.md) / [Documentation](README.md) / Developer guide

# Connect the brief to the code

CODX.ninja connects a project thread to its workspace and, where needed, a software repository. The workspace holds the project material. The codebase is where you implement and test the change. This guide describes working with your team’s repository.

## Before making a change

- Confirm you can open the project thread, its workspace and the specific GitHub or GitLab repository.
- Use the desktop repository setup flow for that project. Check the account, repository, local checkout and assigned branch.
- Open the linked task and confirm the expected behaviour. Check for existing local changes before editing.

If any of these details point to another project, pause and [check the connection](troubleshooting.md#the-repository-or-branch-looks-wrong).

## Start from the report

Suppose a teammate reports that a shared screen disappears when they scroll back through chat. Ask for the shortest recording that shows it. Include the platform, window size and expected result in the task.

```text
Review the screen recording linked to this task.
List the actions just before the shared screen disappears.
Find the component handling that interaction and propose a regression test.
Explain what needs a real device check before changing the code.
```

Check the proposed test against the report. Agree on the fix, then implement it on the intended branch. Try both the original failure and the normal call flow.

## Review the change

![The Dev panel shows commits and their linked tasks beside the team conversation.](../assets/07-code.webp)

| Review item | What to verify |
| --- | --- |
| Scope | Every changed file belongs to this task. Unrelated edits stay out. |
| Behaviour | The original failure is covered and normal chat, scrolling and call controls still work. |
| Tests | The result distinguishes checks that passed from checks nobody has run. |
| Destination | The repository, branch and all commits to be pushed are the ones you intend. |
| Approval | Everyone understands whether the action will commit locally or also push. |

A commit records a change. A push shares commits with the remote repository. Merging and deploying are separate decisions.

## Give the reporter a way to check

Link the task and commit. Say what changed, where it can be tested and which cases remain open. If the change is still on a branch, say so. Ask the reporter to repeat the original steps in the correct build.

[Next — Troubleshooting](troubleshooting.md) · [Using Codex](using-codex.md)
