# Reflection Questions

**1. What is the difference between Git and GitHub?**
Git is a version-control system that runs on your computer and tracks changes
to your files over time. GitHub is an online platform (a website and hosting
service) that stores Git repositories in the cloud so they can be shared,
backed up, and collaborated on. In short, Git is the tool and GitHub is the
place where Git projects are hosted.

**2. What is the difference between a local repository and a remote repository?**
A local repository lives on my own computer and holds the project files and
their full commit history. A remote repository is a copy of that repository
hosted online (on GitHub) that others can access. I push changes from my local
repository up to the remote and pull changes from the remote down to my local
repository.

**3. What does `git add .` do?**
`git add .` stages all new and modified files in the current project, meaning
it prepares those changes to be included in the next commit. Staging is the
step between editing files and saving them permanently as a commit.

**4. What information should a commit message communicate?**
A commit message should clearly and briefly explain what changed and why, so
that anyone reading the history can understand the purpose of the commit
without opening the code. For example, "Add project logo" describes exactly
what that commit does.

**5. Why did you create the `add-logo` branch?**
I created the `add-logo` branch so I could add the logo image and update the
HTML and CSS without changing the main branch directly. This keeps the main
branch stable while I work on a new feature in isolation.

**6. What does `git push` do?**
`git push` uploads my local commits to the remote repository on GitHub so the
online version matches my local version and the work is backed up and shareable.

**7. What is the purpose of a pull request?**
A pull request is a request to review and merge changes from one branch into
another. It gives a chance to review the changes, discuss them, and confirm
they are correct before they become part of the main branch.

**8. What did you check during your code review?**
I checked that logo.png was added, that the image path in index.html was
correct, that the image had an alt attribute, that the CSS correctly controlled
the image size, that no unrelated files were changed, and that the code was
properly indented and the webpage still worked.

**9. What happened to the main branch after the pull request was merged?**
After the pull request was merged, the changes from the `add-logo` branch
(logo.png and the HTML/CSS updates) became part of the main branch, so main now
includes the logo.

**10. Why did you run `git pull` after returning to your local main branch?**
I ran `git pull` because the merge happened on GitHub's remote main branch, so
my local main branch was behind. `git pull` downloaded the merged changes and
updated my local main so it matched the remote.

**11. What problem did you experience, and how did you solve it?**
When I first ran Git commands, Git did not know my name or email, so it could
not create a commit with an author. I solved it by running
`git config user.name "Tasnim"` and `git config user.email "itasnim685@gmail.com"`
to set my identity, after which commits worked correctly.

**12. Why is it useful to delete a branch after it has been merged?**
Deleting a merged branch keeps the repository clean and uncluttered. Once the
work has been merged into main, the branch has served its purpose, so removing
it prevents confusion and makes it clear which branches still have active work.

---

## Why developers use branches instead of making every change directly on main

Developers use branches so they can work on new features or fixes in isolation
without breaking the main branch, which is usually the stable, working version
of the project. Branches let multiple people work at the same time on different
things, allow changes to be reviewed through pull requests before being merged,
and make it easy to abandon or revise work without affecting everyone else.
