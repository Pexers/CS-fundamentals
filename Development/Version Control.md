<h1 align='center'>Version Control</h1>

Copyright &copy; 2025, [Pexers](https://github.com/Pexers)

Version control, also known as source control, is the practice of tracking and managing changes to code. It's a standard practice for high-performing development and DevOps teams. It lets developers work in parallel, review the history of changes and roll back mistakes, and helps teams stay efficient as they grow.

## Git

Git is a free and open-source distributed version control system, designed to handle everything from small to very large projects with speed and efficiency.

**GitHub is not Git**. GitHub is a hosting service for Git repositories. Other services, such as GitLab and Bitbucket, do the same.

The Git workflow is divided into three areas:
- **Working Area / Directory**: where we add, modify or delete files. Git doesn't record these changes until they are staged. New files stay _untracked_ until they are added.
- **Staging Area or Index**: where changes from the working area are prepared for the next commit. It tells Git which changes go into the next commit (a commit is a snapshot of the project at a point in time).
- **Git Repository**: the `.git` directory, where Git stores all commits, branches and history. Committing moves the staged changes into the repository.

### Daily Git Workflow

1. Before starting a new feature, pull the latest changes from the main branch using `git pull`.
2. Review the latest changes using `git log`, and `git show COMMIT_SHA` for details.
3. Create a new branch for the feature using `git checkout -b BRANCH`.
4. Develop the feature.
5. Stage and commit the changes, without pushing.
6. Rebase the feature branch on the latest main branch using `git pull --rebase ALIAS MAIN`.
7. Push the feature branch using `git push ALIAS BRANCH`. If the branch was pushed before the rebase, force push it using `git push --force-with-lease ALIAS BRANCH` (a safer `-f` that won't overwrite commits you haven't fetched).
8. Merge the feature into the main branch:
    - _option 1_:
        - On the main branch, pull the feature branch and rebase the main branch onto it using `git pull --rebase ALIAS BRANCH`.
        - Push to the main branch using `git push`.
    - _option 2_:
        - Create a Pull Request on a hosting service, such as GitHub, so that it can be reviewed and merged into the code base.

### Git CLI cheatsheet

Some definitions:
- `origin` is the default alias Git gives to the remote repository you cloned from. The alias is stored in your local configuration, not in the remote repository.
- An _upstream branch_ is the remote branch that a local branch tracks. Commands such as `git pull` and `git push` use it by default.

#### _Setup_

```sh
# List configurations
$ git config --list
$ git config --get init.defaultBranch  # Get specific configuration

# Configure the user information and editor used across all local repositories
$ git config --global user.name USERNAME
$ git config --global user.email EMAIL
$ git config --global core.editor EDITOR
$ git config --global core.editor "code --wait" # Example for VS Code

# Initialize a directory as a Git repository
$ git init DIR

# Clone an entire repository from a hosted location via URL
$ git clone URL [DIR]

# Sign commits with an SSH key. Hosting services show them as verified once the key is added as a signing key
$ git config --global gpg.format ssh
$ git config --global user.signingkey /PATH/TO/.SSH/KEY.PUB
$ git config --global commit.gpgsign true

# Add a remote repository URL under an alias
$ git remote add ALIAS URL

# Mirror a source repository into a target repository (overwrites the target)
$ git clone --bare SOURCE_REPO_URL
$ cd SOURCE_REPO.git
$ git push --mirror TARGET_REPO_URL
```

#### _Stage & Snapshot_

```sh
# Stage all changes in DIR for the next commit. Replace DIR with a FILE to stage a specific file
$ git add DIR

# Unstage changes while keeping them in the working directory
$ git reset DIR
$ git restore --staged DIR  # Newer alternative

# Discard unstaged changes in the working directory
$ git restore DIR

# Temporarily save uncommitted changes, e.g., before switching branches. Omit DIR to stash all tracked changes; add -u to include untracked files
$ git stash push DIR

# Reapply the most recent stashed changes and remove them from the stash
$ git stash pop

# Commit the staged snapshot, using MESSAGE as the commit message instead of launching a text editor
$ git commit -m "MESSAGE"
$ git commit --amend -m "NEW MESSAGE"  # Replace the last commit's message. Requires a force push if the commit was already pushed

# Delete the FILE from the project and stage the removal for commit
$ git rm FILE

# Stop tracking DIR while keeping it on disk (e.g., after adding it to .gitignore)
$ git rm -r --cached DIR
```

#### _Inspect & Compare_

```sh
# The following commands only use the local repository history

# Show which changes are staged, unstaged, and untracked
$ git status

# Show unstaged changes in the working directory
$ git diff
$ git diff --staged  # Show staged changes

# Show the changes in branchA since it diverged from branchB
$ git diff branchB...branchA

# Show the commit history of the current branch
$ git log
$ git log -5 --oneline  # Show only the last 5 commits, one per line

# Show log message and textual diff of a specific commit
$ git show COMMIT_SHA
```

#### _Branch & Merge_

```sh
# List local branches. An '*' marks the current branch
$ git branch

# List remote-tracking branches
$ git branch -r
$ git branch -a  # List local and remote-tracking branches

# Create a new local branch at the current commit
$ git branch BRANCH

# Switch to another branch and check it out into the working directory
$ git checkout BRANCH
$ git checkout -b BRANCH  # Create a new branch and switch to it

# Delete a local branch. Use -D to force delete a branch that isn't merged
$ git branch -d BRANCH
```

#### _Share & Update_

```sh
# Download commits and branches from the remote and update the remote-tracking branches (no merge)
$ git fetch
$ git fetch ALIAS BRANCH  # Fetch a specific BRANCH

# Merge the remote-tracking branch ALIAS/BRANCH into the current branch
$ git merge ALIAS/BRANCH
$ git merge  # Merge the upstream branch into the current branch

# Apply the changes introduced by an existing commit onto the current branch
$ git cherry-pick COMMIT_SHA

# Fetch and merge commits from the upstream branch. Essentially: git pull = git fetch + git merge
$ git pull
$ git pull --rebase  # Fetch and rebase the current branch onto its upstream branch
$ git pull --rebase ALIAS BRANCH  # Fetch BRANCH and rebase the current branch onto it

# Reapply the commits of the current branch on top of another branch.
# Commit or stash your changes before rebasing, and fetch first to rebase onto an up-to-date remote branch
$ git rebase BRANCH  # Rebase onto BRANCH
$ git rebase  # Rebase onto the upstream branch
$ git rebase -i --root  # Rebase all commits in interactive mode
$ git rebase -i HEAD~N  # Edit, reorder or squash the last N commits
$ git rebase --continue  # Continue after resolving conflicts
$ git rebase --abort  # Abort rebase process

# Push local branch commits to the remote repository branch
$ git push  # Push to the upstream branch
$ git push ALIAS BRANCH  # Push to BRANCH (also used to publish a local branch to the remote)
$ git push -u ALIAS BRANCH  # Push and set ALIAS/BRANCH as the upstream branch

# Delete remote branch
$ git push -d ALIAS BRANCH

# Undo the most recent local commit, keeping its changes staged
$ git reset --soft HEAD~1

# Reset the staging area and working directory to the most recent commit, discarding all uncommitted changes to tracked files
$ git reset --hard

# Reset the current branch to match the remote branch, discarding local commits and changes
$ git reset --hard ALIAS/BRANCH

# Add a repository as a submodule
$ git submodule add URL

# Initialize and fetch submodules after cloning
$ git submodule update --init --recursive

# Update submodules to the latest commit of their remote branch
$ git submodule update --remote --recursive
```

#### _Git hacks_

```sh
# Delete the pushed commits after LAST_GOOD_COMMIT_SHA. Rewrites the remote history, so avoid it on shared branches
$ git reset --hard LAST_GOOD_COMMIT_SHA
$ git push --force

# Create an empty commit (e.g., to trigger a CI pipeline)
$ git commit --allow-empty -m "Empty commit"
```

## Commit message convention

Following the [Conventional Commits Specification](https://www.conventionalcommits.org/), the commit message should be structured as follows:
```sh
———————————————————————————————————————
<type>[optional scope]: <description>
<BLANK_LINE>
[optional body]
<BLANK_LINE>
[optional footer(s)]
———————————————————————————————————————
```

Find an example below:
```sh
———————————————————————————————————————
feat(auth): add JWT token expiration handling

Ensure that tokens expire after 1 hour and implement auto-refresh.

Fixes #123
Signed-off-by: Random Guy <random@example.com>
———————————————————————————————————————
```

A `!` after the type or scope (e.g., `feat(api)!:`), or a `BREAKING CHANGE:` footer, marks a breaking change.

Types (based on the Angular convention):
- `feat`: A new feature
- `fix`: A bug fix/hotfix
- `build`: Changes that affect the build system or external dependencies (e.g., upgrading dependencies, modifying build scripts)
- `chore`: Maintenance tasks that don't change source or test files (e.g., updating `.gitignore`, bumping versions)
- `ci`: Changes to CI/CD configuration files or scripts (e.g., GitHub Actions, Jenkins, Travis, CircleCI)
- `docs`: Documentation updates (e.g., README, comments, inline documentation)
- `style`: Code style changes (e.g., formatting, missing semicolons, white-space fixes) that do not affect functionality
- `refactor`: Code refactoring without changing functionality (e.g., improving code structure, renaming variables)
- `perf`: Performance improvements (e.g., optimizing loops, reducing memory usage)
- `test`: Adding or modifying tests (e.g., unit tests, integration tests)

