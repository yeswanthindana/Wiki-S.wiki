<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚀 Git &amp; GitHub Complete KT Guide (Beginner → Advanced)</h1><p>This README is designed to <strong>train absolute beginners to advanced users</strong> with <strong>hands-on commands, diagrams, and real project workflows</strong>.</p><hr><h2>📌 Table of Contents</h2><ol><li><p>What is Git &amp; GitHub</p></li><li><p>Git Installation &amp; Setup</p></li><li><p>Git Architecture (Diagram)</p></li><li><p>Basic Git Commands (Beginner)</p></li><li><p>Branching &amp; Merging (Intermediate)</p></li><li><p>Stashing, Reset, Revert</p></li><li><p>GitHub Workflow &amp; Pull Requests</p></li><li><p>Advanced Git Concepts</p></li><li><p>Real Project Workflow</p></li><li><p>Practice Exercises</p></li></ol><hr><h2>1️⃣ What is Git?</h2><p>Git is a <strong>distributed version control system</strong> used to track changes in source code.</p><h3>Why Git?</h3><ul><li><p>Tracks history</p></li><li><p>Enables collaboration</p></li><li><p>Allows rollback</p></li><li><p>Supports branching</p></li></ul><hr><h2>2️⃣ What is GitHub?</h2><p>GitHub is a <strong>remote repository hosting platform</strong> used to:</p><ul><li><p>Store Git repositories</p></li><li><p>Create Pull Requests (PRs)</p></li><li><p>Review code</p></li><li><p>Manage issues</p></li></ul><hr><h2>3️⃣ Git Architecture (VERY IMPORTANT)</h2><pre><code>+-------------------+
| Working Directory |
+-------------------+
          |
        git add
          v
+-------------------+
|  Staging Area     |
+-------------------+
          |
      git commit
          v
+-------------------+
|  Local Repository |
+-------------------+
          |
       git push
          v
+-------------------+
| Remote Repository |
+-------------------+
</code></pre><hr><h2>4️⃣ Git Installation &amp; Configuration</h2><pre><code class="language-bash">git --version
git config --global user.name "Your Name"
git config --global user.email "you@email.com"
git config --list
</code></pre><hr><h2>5️⃣ Create or Clone Repository</h2><h3>Create New Repository</h3><pre><code class="language-bash">git init
</code></pre><h3>Clone Existing Repository</h3><pre><code class="language-bash">git clone https://github.com/org/project.git
</code></pre><hr><h2>6️⃣ File Lifecycle in Git</h2><pre><code>Untracked → Modified → Staged → Committed
</code></pre><h3>Practical Example</h3><pre><code class="language-bash">git status
git add file.txt
git commit -m "Added file"
</code></pre><hr><h2>7️⃣ Daily Git Commands (Beginner)</h2><pre><code class="language-bash">git status
git log
git log --oneline
git diff
</code></pre><hr><h2>8️⃣ Push &amp; Pull</h2><pre><code class="language-bash">git push origin main
git pull origin main
</code></pre><hr><h2>9️⃣ Undo Changes (Safe for Beginners)</h2><pre><code class="language-bash">git restore file.txt
git restore --staged file.txt
</code></pre><hr><h1>🌿 INTERMEDIATE LEVEL</h1><h2>🔀 Branching Concept</h2><pre><code>main
 ├── feature-login
 ├── feature-signup
 └── bugfix-123
</code></pre><h3>Create &amp; Switch Branch</h3><pre><code class="language-bash">git branch feature-login
git checkout feature-login
# OR
git checkout -b feature-login
</code></pre><hr><h2>🔁 Merge Branch</h2><pre><code class="language-bash">git checkout main
git merge feature-login
</code></pre><h3>Merge Conflict Example</h3><pre><code class="language-text">&lt;&lt;&lt;&lt;&lt;&lt; HEAD
old code
=======
new code
&gt;&gt;&gt;&gt;&gt;&gt; feature-login
</code></pre><p>Steps:</p><ol><li><p>Fix manually</p></li><li><p>git add</p></li><li><p>git commit</p></li></ol><hr><h2>🔃 Rebase (Clean History)</h2><pre><code>Before:
A---B---C (main)
     \
      D---E (feature)

After Rebase:
A---B---C---D---E
</code></pre><pre><code class="language-bash">git checkout feature-login
git rebase main
</code></pre><hr><h2>📦 Stashing (Temporary Save)</h2><pre><code class="language-bash">git stash
git stash list
git stash apply
git stash pop
git stash drop
</code></pre><p>Use case: urgent bugfix while work is incomplete.</p><hr><h2>🔄 Reset vs Revert</h2>
Command | Shared Branch Safe
-- | --
reset | ❌ No
revert | ✅ Yes

<hr><h2>🔀 Pull Request (PR) Flow</h2><pre><code>Create Branch → Push → Open PR → Review → Fix → Merge
</code></pre><pre><code class="language-bash">git push origin feature-login
</code></pre><hr><h2>✅ PR Best Practices</h2><ul><li><p>Small commits</p></li><li><p>One feature per PR</p></li><li><p>Clear title &amp; description</p></li></ul><hr><h2>🔄 Sync Fork with Upstream</h2><pre><code class="language-bash">git remote add upstream https://github.com/original/repo.git
git fetch upstream
git merge upstream/main
</code></pre><hr><h1>🔴 ADVANCED GIT</h1><h2>🧠 Git Internals</h2><ul><li><p>.git/objects</p></li><li><p>.git/refs</p></li><li><p>HEAD pointer</p></li></ul><hr><h2>⏪ Reflog (Recover Lost Commits)</h2><pre><code class="language-bash">git reflog
git reset --hard HEAD@{2}
</code></pre><hr><h2>🧹 Squash Commits</h2><pre><code class="language-bash">git rebase -i HEAD~5
</code></pre><p>Options:</p><ul><li><p>pick</p></li><li><p>squash</p></li><li><p>reword</p></li><li><p>drop</p></li></ul><hr><h2>🍒 Cherry Pick</h2><pre><code class="language-bash">git cherry-pick &lt;commit-id&gt;
</code></pre><hr><h2>🪝 Git Hooks</h2><pre><code class="language-bash">.git/hooks/pre-commit
</code></pre><p>Examples:</p><ul><li><p>Run tests</p></li><li><p>Run lint</p></li></ul><hr><h2>🚫 .gitignore</h2><pre><code class="language-text">node_modules/
.env
target/
</code></pre><hr><h1>🧪 REAL PROJECT WORKFLOW</h1><pre><code>main → feature → PR → review → merge → release
</code></pre><hr><h1>🏋️ PRACTICE EXERCISES</h1><h3>Beginner</h3><ul><li><p>Init repo</p></li><li><p>Add file</p></li><li><p>Commit</p></li><li><p>Push</p></li></ul><h3>Intermediate</h3><ul><li><p>Create branch</p></li><li><p>Cause conflict</p></li><li><p>Resolve</p></li></ul><h3>Advanced</h3><ul><li><p>Squash commits</p></li><li><p>Rebase branch</p></li><li><p>Recover commit using reflog</p></li></ul><hr><h2>🎯 END GOAL</h2><p>After this KT, a developer should:</p><ul><li><p>Confidently use Git daily</p></li><li><p>Handle conflicts</p></li><li><p>Work with PRs</p></li><li><p>Recover mistakes</p></li></ul><hr><p>Happy Learning 🚀</p></body></html><!--EndFragment-->
</body>
</html>

🟢 PHASE 1 — SET THE BASE (30 mins)
🎤 What you SAY (important)

“Git is not scary. Git is a safety net. We’ll break things on purpose and fix them.”

✅ Live Actions

Ask all 3 devs to:

git --version
git config --list

Explain:

Local vs Remote

Git ≠ GitHub

🔹 Demo 1: Git Lifecycle (Everyone Does This)
git init git-kt-demo
cd git-kt-demo
echo "Hello Git" > file.txt
git status
git add file.txt
git commit -m "first commit"

👉 Ask each dev:

What changed after git add?

What changed after git commit?

✅ This locks the concept.

🟡 PHASE 2 — BRANCHING (MOST IMPORTANT – 45 mins)
🎤 What you SAY

“If you work on main directly, you’re gambling with production.”

🔹 Demo 2: Feature Branch (All Devs)
git checkout -b feature-dev1
echo "feature work" >> file.txt
git add .
git commit -m "feature commit"

Now show:

git log --oneline --graph --all

👉 Make Dev-2 create another branch
👉 Make Dev-3 stay on main

🔥 Demo 3: MERGE CONFLICT (INTENTIONAL)

Dev-1 edits file.txt in feature branch

Dev-3 edits same line in main

git merge feature-dev1

💥 Conflict appears.

Teach Conflict Fixing:

Explain markers

Fix manually

git add

git commit

👉 Let one dev struggle (learning happens here)

🟠 PHASE 3 — STASH & UNDO (30 mins)
🎤 What you SAY

“Stash is a parking lot, not a trash bin.”

🔹 Demo 4: Stash (Everyone)
echo "half done work" >> file.txt
git stash
git stash list
git stash pop

Explain:

When NOT to stash

Why stash ≠ commit

🔄 Reset vs Revert (Live Explanation)
git reset --soft HEAD~1
git revert HEAD

Rule to drill:

Reset = local mistakes
Revert = shared mistakes

🔵 PHASE 4 — GITHUB + PRs (30 mins)
🎤 What you SAY

“No PR = no production code.”

🔹 Demo 5: PR Flow (You + One Dev)
git push origin feature-dev1

On GitHub:

Open PR

Add description

Request review

👉 Assign:

Dev-2 → Reviewer

Dev-3 → Commenter

Teach:

Review comments

Commit fixes

PR auto-update

🔴 PHASE 5 — ADVANCED (30 mins)
🔥 Demo 6: REBASE vs MERGE
git rebase main

Explain:

Clean history

Never rebase shared branch

🧯 Demo 7: RECOVER DELETED COMMIT (WOW MOMENT)
git reflog
git reset --hard HEAD@{1}

Tell them:

“If Git has seen it, Git can recover it.”

This builds confidence.

🧠 RULES YOU MUST ENFORCE (Write These Down)

❌ Never commit directly to main

✅ One feature = one branch

✅ Small commits

❌ No force push on shared branches

✅ PRs are mandatory