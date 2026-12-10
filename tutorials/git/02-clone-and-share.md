# Git tutorial 2: Clone and share changes

This lesson uses GitHub as a remote host. You need a GitHub account and the
Git Credential Manager installed with Git for Windows. These commands use a
practice repository that you own.

## Create an empty GitHub repository

On GitHub, create a repository named `git-practice`. Leave the options to add
a README, license, or `.gitignore` unchecked so the repository starts empty.
Copy its HTTPS URL from the repository page.

## Clone the repository

In Git Bash, replace the quoted placeholder with the HTTPS URL you copied:

```bash
git clone "PASTE-THE-HTTPS-URL-HERE" git-collaboration-practice
cd git-collaboration-practice
git remote -v
git status
```

`clone` downloads the repository into a new folder. `origin` is the usual name
for the remote repository. Git Credential Manager may open a browser so you
can sign in; do not paste passwords or access tokens into commands.

## Add, commit, and push a change

Create a file, stage it, and review the staged change:

```bash
printf '# Changes shared with Git\n' > README.md
git status
git add README.md
git diff --staged
```

Commit the change locally, then push it to GitHub:

```bash
git commit -m "Add practice README"
git push -u origin main
```

`commit` records the change in your local repository. `push` sends your
commits to the remote repository. The `-u` option sets the upstream, so later
pushes from this branch can usually use just `git push`.

## Pull a change from GitHub

To create a remote change for practice, open `README.md` on GitHub, choose the
edit option, add a line, and commit the change to `main`. Then bring that
remote commit into your local repository:

```bash
git pull
git log --oneline -3
git status
```

`pull` fetches remote commits and integrates them into your current branch.
Pull before continuing when someone else has pushed changes. If a push is
rejected because the remote has newer commits, pull those changes before
trying to push again.

## Practice

Make another local edit, stage and commit it, then push it with `git push`.
Make one more edit on GitHub and use `git pull` to bring it into your clone.