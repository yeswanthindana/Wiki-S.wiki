Working Directory → your files

Staging Area (Index) → what you intend to commit

Local Repository → your commit history

Remote Repository → GitHub/GitLab/Bitbucket


git --version
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git config --list


S-1:
Start a new repo
git init

Clone an existing repo
git clone https://github.com/user/repo.git
git clone git@github.com:user/repo.git

Basic Daily Commands
git status          # See what's going on
git add file.txt    # Stage a file
git add .           # Stage everything
git commit -m "msg" # Save snapshot

View History
git log
git log --oneline
git log --graph --all

S-2:
0️⃣ Setup (safe playground)
mkdir git-practice
cd git-practice
git init


Create a file:

echo "Line 1" > file.txt
git status

1️⃣ Stage → Unstage → Restore
Stage the file
git add file.txt
git status

❌ Unstage it
git restore --staged file.txt
git status


👉 Feeling: “I added it by mistake — undo staging”

Modify the file
echo "Line 2" >> file.txt


Check changes:

git status
git diff

❌ Discard file changes
git restore file.txt


👉 Feeling: “Nope, I don’t want these edits”

2️⃣ Commit & Amend
Commit normally
git add file.txt
git commit -m "Add file.txt"

Oops—forgot something
echo "Line 2" >> file.txt
git add file.txt
git commit --amend


opens VIM Mode 1️⃣ This is Vim, opened by Git for a commit message
Step 1: Enter insert mode

Press:

i


(You’ll see -- INSERT -- at the bottom)

✍️ Step 2: Type a commit message

Example:

Add file.txt

💾 Step 3: Save & exit Vim

Press (in order):

Esc
:wq
Enter


That means:

Esc → exit insert mode

:wq → write + quit

✅ Commit done.


S-3:
git remote -v - current repo details

🔍 What’s actually happening

Your local repo and the GitHub repo were created separately

GitHub repo already has commits (usually README.md, license, etc.)

Git sees them as unrelated histories

That’s why you’re getting:

refusing to merge unrelated histories
non-fast-forward


This is normal, not a mistake.

✅ CORRECT FIX (Recommended & Safe)

You need to pull once with --allow-unrelated-histories, then push.

1️⃣ Pull and merge GitHub repo into local repo
git pull origin main --allow-unrelated-histories


You may see:

A merge editor open → just save and close

OR auto-merge success

2️⃣ Push again
git push origin main


✅ This time it will work.

🔗 Optional but recommended: set upstream (one-time)

So you can just run git push in the future:

git branch --set-upstream-to=origin/main main


After this:

git push
git pull


will work normally.

🧠 Why this happened (simple explanation)
You	GitHub
Local repo already had commits	Remote repo already had commits
Histories don’t match	Git refuses overwrite

--allow-unrelated-histories tells Git:

“Yes, I know they started separately — merge them.”

❌ Alternative (ONLY if you want to overwrite GitHub)

⚠️ This deletes GitHub repo content:

git push -f origin main


Use this only if you are 100% sur



git branch                 # list branches
git branch new-branch
git checkout new-branch
git checkout -b new-branch # create + switch
(New syntax)

git switch new-branch
git switch -c new-branch

Merging
git checkout main
git merge feature-branch

Abort a bad merge
git merge --abort

Remote Repositories (Origin Explained)
git remote -v

Add remote
git remote add origin https://github.com/user/repo.git

Push
git push origin main
git push -u origin main  # set upstream

Pull
git pull
git pull origin main

🔵 LEVEL 3: Intermediate → Pro Workflow
Fetch vs Pull (Critical)
git fetch origin
git merge origin/main


vs

git pull   # fetch + merge

Rebasing (Cleaner History)
git rebase main

Abort rebase
git rebase --abort

Continue rebase
git rebase --continue

Cherry-pick (Steal a Commit 😈)
git cherry-pick <commit-hash>

Stashing (Temporary Save)
git stash
git stash list
git stash apply
git stash pop
git stash drop

🟣 LEVEL 4: Forks, Origin vs Upstream (REAL-WORLD GIT)
Scenario: Open Source Contribution

origin → your fork

upstream → original repo

Add upstream
git remote add upstream https://github.com/original/repo.git

Verify
git remote -v

Sync fork with upstream
git fetch upstream
git checkout main
git merge upstream/main


OR (cleaner)

git rebase upstream/main

Push updated fork
git push origin main

If origin DOES NOT EXIST
git remote add origin <url>
git push -u origin main

Rename remote
git remote rename origin old-origin

Remove remote
git remote remove origin

🔴 LEVEL 5: Advanced Git (Power User)
Reset (Danger Zone ⚠️)
Soft reset (keep changes staged)
git reset --soft HEAD~1

Mixed reset (unstage changes)
git reset HEAD~1

Hard reset (DESTROY changes)
git reset --hard HEAD~1

Reflog (Time Machine 🧙)
git reflog
git reset --hard <hash>


If you think “I lost everything” — reflog saves lives

Interactive Rebase (Rewrite History)
git rebase -i HEAD~5


Options:

pick

squash

reword

drop

Bisect (Find the Bug Commit)
git bisect start
git bisect bad
git bisect good <commit>

Tags (Releases)
git tag v1.0
git tag
git push origin v1.0
git push origin --tags

⚙️ Advanced Utilities
git diff
git diff --staged
git blame file.txt
git show <commit>
git clean -fd
git archive

🧩 Git Aliases (Pro Move)
git config --global alias.co checkout
git config --global alias.br branch
git config --global alias.st status


Now:

git co main
git st
