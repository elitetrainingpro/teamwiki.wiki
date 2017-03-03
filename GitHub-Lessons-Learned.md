* Every Pull Request should be attached to an issue. If it is not, create an issue.
* Every Pull Request should have unit tests where possible.
* Every Pull Request should mention the issue attached to it and should say "closes #"
* Once a pull request is approved and merged by a different developer than the requester, the branch should be deleted by the merger.
* [How to recover a deleted branch](http://stackoverflow.com/questions/3640764/can-i-recover-branch-after-its-deletion-in-git)
* [How to push to a different remote branch than the one currently being worked on locally](http://stackoverflow.com/questions/12486653/git-push-to-existing-remote-branch)

* To see changes for all commits on the branch: `git log -p`

* To see differences between two commits: `git diff <older_commit>..<newer_commit>`
     `gitk <older_commit>..<newer_commit>` will open a GUI window

* Git allows for the execution of "dry runs."

* * For example: `git push` has a `--dry-run` option that will not actually perform the action, but return to you a report detailing what would happen.

* * `git merge` has an option called `--no-commit` which will still perform the merge, but will only stage the files for commit instead of actually committing the merge (leaving you an opportunity to revert/unstage the files if there were conflicts you weren't expecting).

* How to update your personal GitHub repository when a new branch in trainerassist repository is created:

* * 1) type` git fetch trainerassist.com` in your shell. This tells git to "fetch" all branches from that remote, but will not yet add any of them to your local list of branches. It will be up to you to merge them when you're ready.

* * 2. typing `git branch -a` will list not only your active branches, but a list of the fetched branches, or "refs" as they are known.

* * 3. You can now checkout these fetched branches and create a new working branch from it:

* * * Type `git checkout remotes/trainerassist.com/<branch_name>`.

* * * * This will give you a temporary "remote tracking" branch that you can work from and make experimental changes, but is not quite part of your list of branches yet.

* * * * To do that, you can simply create a new branch for yourself from the one you just checked out: `git checkout -b <branch_name>`

* * 4) All that's left is to push your new local branch (taken directly from trainerassistrepository) to your personal repository on GitHub.

* * * `git push origin <new_branch_name>`
# How to merge conflicts when they can't be merged automatically.

## Target will refer to the branch that you are merging into. Source will refer to the branch where the merge originates.

1. Checkout a clean repository: `git clone https://github.com/trainerassist/trainerassist.com.git`
2. Create a new local branch from the target branch `git checkout -b <New local branch name> remotes/origin/<targetBranch>`
3. Pull in the changes from source: `git pull https://github.com/<sourceUser>/trainerassist.com.git <source branch>`
4. Fix any conflicts that arise.
5. Commit changes. `git commit -a`
6. Push to Target. `git push origin <local branch name>:<Target Branch Name>`
# How to Write a Good Commit Message:

Steps taken from: [http://chris.beams.io/posts/git-commit/](http://chris.beams.io/posts/git-commit/)

1. Separate subject from body with a blank line
2. Limit the subject line to 50 characters
3. Capitalize the subject line
4. Do not end the subject line with a period
5. Use the imperative mood in the subject line
6. Wrap the body at 72 characters
7. Use the body to explain what and why vs. how