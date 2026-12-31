[CODX.ninja](../README.md) / [Documentation](README.md) / Developer guide

# Connect a codebase and review changes

A project workspace holds team files, discussions and task records. A linked codebase holds application source files. They can have different repositories, permissions and branches.

## Check the connection

1. Open the project thread on the desktop. Confirm you can access its workspace and the required GitHub or GitLab repository.
2. Open **Repository Setup**. Check the provider account, repository owner, local folder and assigned branch.
3. Confirm that the local branch tracks the intended branch on the shared repository. Check for existing edits and commits before making changes.
4. Open the linked task. Review the requirement, relevant files and how the team will check the result.

If the connection points to the wrong project or branch, [check the setup](troubleshooting.md#the-repository-or-branch-looks-wrong) before editing.

## Make and test the change

Work on the assigned branch. Review the differences between the original and edited files. Run the relevant tests and record what passed, what failed and what still needs a device or manual check. Keep unrelated work separate.

## Commit locally or push

| Action | Result |
| --- | --- |
| Commit | Records the selected changes with a message in your local history. |
| Push | Sends local commits to the chosen branch on the shared repository. |
| Merge | Brings changes from one branch into another. |
| Deploy | Releases a build to an environment where it can run. |

With **Save Task Progress**, check the exact file list, commit message, repository, target branch and full set of commits to be sent. Choose **commit only** or **commit and push**. Check the revised proposal if the contents or destination change.

## Review the history

![The Dev panel shows commits linked to the project’s tasks.](../assets/07-code.webp)

Open **Dev** and select a commit. Follow the repository link to see the changed lines. Open the linked task to check the requirement, original discussion, test results and outstanding work.

After a push, verify the remote branch and commit links. If people need a running build, give them its location and identify which revision it contains.

[Next — Troubleshooting](troubleshooting.md) · [Using Codex](using-codex.md)
