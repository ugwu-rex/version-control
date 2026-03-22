# version-control
## Explain Version Control
Version control, also known as source control, is the practice of tracking and managing changes made to a file or a group of files over time. It helps you know when changes were made, who made them, and what was changed. It is also used for code collaboration or collaboration in general.

---

## Explain the Difference Between Git and GitHub
Git is a version control tool used to track changes over time, whereas GitHub is a cloud‑based hosting platform for Git repositories.

---

## List 3 Other GitHub Alternatives
- Helix Core  
- Mercurial  
- GitLab  

---

## Explain the Difference Between `git fetch` and `git pull`
`git fetch` and `git pull` both download the latest changes from the remote repository to your local machine.  
The difference is that **git fetch does not integrate or merge the changes into your working files**, while **git pull tries to immediately merge them**.  
It is said that `git pull` is more aggressive, while `git fetch` is safer.

---

## Explain in Simple Terms Git Rebase and the Command for It
Git rebase means moving your work so it starts from the very latest version of the project, making your changes look like they were written last.

**Command:**
```bash
git rebase <branch-name>

---

## Explain in Simple Terms Git Cherry-Pick and the Command for It
Git Cherry‑picking allows you to copy a specific commit from one branch and apply it to another.

**command:**
```bash
git cherry-pick  <commit-hash>