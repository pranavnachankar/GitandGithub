## Git PDF
  - PDF -->> https://drive.google.com/file/d/1jmialN0Jhhuj5fl2K1N7R9LosoIjrtDb/view

## What is Git and Github:
- Git is a tool for version control, while GitHub is a web-based platform for hosting and sharing those versions
- VCS (Version Control System) and SCM (Source Code Management)


## Types of VCS:
  - Local 
  - Centralized Version Control Systems (CVCS)
  - Distributed Version Control Systems (DVCS)

| Feature        | Local (LVCS)            | Centralized (CVCS)          | Distributed (DVCS)                |
|----------------|------------------------|-----------------------------|----------------------------------|
| **Storage**    | Local machine only     | Central server              | Every user's machine             |
| **Collaboration** | Low (manual)        | High (server-mediated)      | High (peer-to-peer/shared)       |
| **Resilience** | Low (machine failure)  | Medium (server failure)     | High (redundant copies)          |
| **Speed**      | Fast                  | Slow (network-dependent)    | Fast (local operations)          |
| **Typical User** | Solo developers      | Large enterprises           | Open source & modern teams       |



## Creating a repo and its status:
- Initialize a git
  - git init  <<-- initialize empty git repo
- Clone someone's git url
  - git clone {git_url}
- check the current status
  - git status

## Making a changes:
- to pass files from working to stating directory 
  - git add `{fileName}`  <<-- add a single file
  - git add .             <<-- add all files from the directory
- Commit the changes to save over git repo
  - git commit -m `{"your commit message"}`
- Link to GitHub:
  - Connect your local folder to your online repository
  - `git remote add origin <your-repository-URL>`
- Push files:
  - Upload your local files to GitHub
  - `git push -u origin main`
- `.gitignore` file -->> a plain text file in a Git repository that instructs Git to intentionally ignore specific, untracked files or directories (e.g., `.env`)

# Seeing a commits:
- `git log`
  - displays the project’s commit history in `reverse chronological` order, showing who made changes and when
  - sample as below:
```
commit 4f9e2b8c3a1d9e7f6b5a4c3d2e1f0a9b8c7d6e5f
Author: Jane Doe <jane.doe@example.com>
Date:   Mon Apr 27 14:30:15 2026 -0500

    Fix: resolve authentication timeout issue

commit a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t
Author: John Smith <jsmith@dev.co>
Date:   Sun Apr 26 10:12:44 2026 -0500

    Feat: add user profile picture upload support

commit z9y8x7w6v5u4t3s2r1q0p9o8n7m6l5k4j3i2h1g
Author: Jane Doe <jane.doe@example.com>
Date:   Fri Apr 24 16:45:02 2026 -0500

    Initial commit
```
- `--oneline` flag:
  Condenses each commit to a single line showing only the truncated `hash` and the message.
- `--stat` flag:
  - Lists the files changed in each commit along with the number of lines added or removed.
- `-p (or --patch) flag`:
  - shows the actual code changes made in each commit, not just the metadata
- `git show`:
  - inspecting a single specific object (usually a commit) in detail
  - By default, git show behaves like git log -p but for only one commit.
  - `git show a1b2c3d`   <<-- This pulls up exactly what happened in that specific commit, no matter how far back in history it is.
- `git diff`:
  - for viewing changes between different states of your repository, such as your working directory, the staging area (index), and your commit history.
  - `git diff`	Unstaged changes in your working directory.
  - `git diff --staged`	Staged changes ready for your next commit.
  - `git diff HEAD`	All local changes (both staged and unstaged).
  - `git diff branch1 branch2`	Differences between two branches.
  - `git diff commit1 commit2`	Differences between two specific commits.


## Creating versions of a software
> tag->X.Y.Z

`X` - The major version, used for making major and backward-incompatible changes.\
`Y` - The minor version, used for adding functionality while maintaining backwards compatibility.\
`Z` - The patch version, used for making small bug fixes while maintaining backwards compatibility.\
- deleting tag
- adding tag to a past commit

- once software is getting reach at any stage and we want to add a `TAG`
  - first take a commit SHA by running `git log --oneline`
  - then `git tag -a tageName`   <<-- `a` : annotated
    - it will open a VIM editor and here you can add as like `v1.0.1`
  - to see changes again run `git log`
- now to delete the tag can write `git tag -d tageName`
- if you want to add `tagName on past any of the commit` then run :
  > git tag -a tagName {SHA}

## Working on linear flow
  - the above flow adding items one-by-one is the linear flow

## Working on non-linear flow
means multiple developers are developing an application/software simultaneously and pushing the updates over in different branches and merging them
  - branching
  - merging

### Branching
- Scenario(Individual)

- Scenario(Team)

- Using branches -->> You had one branch already

- concept of head pointer:
  - HEAD is the reference to the most recent commit in the current branch. This means HEAD is just like a pointer that keeps track of the latest commit in your current branch.

- Creating branches on head
  - branch name should be clear and descriptive as follows
  > git branch sidebar
  - now let's check how many branches in the repo, run as:
  > git branch
  - wherever you will see `*` that would be current branch also on git CLI you will be able to see the current branch

- Creating branches on past commits
  - choose on which you would like to create a branch and figure out SHA, then run:
  - git branch {branch-name} {SHA} so example command as follows
  > git branch error-fix 1790ac9

- switch between branches -->> How this works?
  - you need to run `git checkout {branch-name}, example command as:
  > git checkout sidebar
  - on git CLI you will be able to see branch changed to `sidebar` or check active branch by running `git branch`

- Understanding what will come under a branch(git log)

- Making new commits in all branches (git log)

- see all branches at once -->> -- graph -- all
  - to see changes in all branches run as:
    > git log --online --all
  - and to visualize the changes:
    > git log --online --all --graph

- deleting branches
  - if branch is not fully merged and you can as:
    > git branch -d error-fix
  - you will get error as `error: The branch 'error-fix' is not fully merged. If you are sure you want to delete it, run 'git branch -D error-fix'`
  - you can't delete a branch in which you are currently located, you should be in another branch and delete the branch


## Merging Branches
- What is merging

- What happens at merging
  - A new commit is created on merging
  - look at the branches that it's going to merge
  - look back along the branch's history to find a single commit that both branches have in their commit history
  - combine the lines of code that were changed on the separate branches together
  - makes a commit to record the merge
  - **Note** - Merging happens at the checked out branch. No new branches are created

- Types of merging:
  - Fast Forward:
    - it occurs when the target branch (e.g., main) has not diverged from the source branch (e.g., feature).
    - Git simply moves the target branch pointer forward to the latest commit of the feature branch without creating a new merge commit, maintaining a linear history.
  - Regular (Divergent branches):
    - combines the history of a feature branch into a base branch, such as main, by creating a new "merge commit" that preserves all individual commit history from both branches.
    - It is commonly used for its safety and ability to provide a complete, non-linear record of development, as opposed to squash or rebase methods.

- Fast Forward -> show log

-> Merging Divergent Branches -> show log

-> Merge Conflict
(<<<<<<< HEAD) everything below this line (until the next indicator) is code of current branch



## Undoing Changes
- editing the last commit message
- forgot to add some files to the last commit
- rolling back to a specific state using show
- revert a commit


## Working with a remote repo

- Need >> scenario >> collaboration
- The flow diagram
- create a new repo on github
- add remote(git remote add origin <url>)
- push code(git push <remote-shortname> <branch-name>)
- git log -->> tracking branch
- add a readme file
