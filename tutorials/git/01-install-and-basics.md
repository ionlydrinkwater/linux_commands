# Git tutorial 1: Install Git and make a local commit

## Install Git for Windows

1. Download and run the installer from [git-scm.com](https://git-scm.com/downloads/win).
   Git Bash and Git Credential Manager are included.
2. The installer's recommended options are fine for this tutorial. When asked
   how Git should be used from the command line, keep the option that makes
   Git available to Git Bash and other programs.
3. In VS Code, open **Terminal > New Terminal** and select **Git Bash** from
   the terminal profile menu. Open a new terminal if you changed the default
   profile.

Check that Git is available:

```bash
git --version
```

## Set your commit name and email

Git records a name and email address in each commit. Set the identity you want
to use; replace the example values with your own:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

These settings apply to your account on this computer. If you use GitHub and
do not want your personal email address in commits, use an email address
provided by GitHub for that purpose. Never put a password or access token in
your Git configuration.

Confirm the settings:

```bash
git config --global --list
```

## Create a local repository

A repository is a folder Git tracks. Create a practice repository:

```bash
mkdir -p ~/git-practice
cd ~/git-practice
git init -b main
```

Create a file and check Git's status:

```bash
printf '# Git practice\n' > README.md
git status
```

Git reports that `README.md` is untracked. Add it to the staging area, which
selects changes for the next commit:

```bash
git add README.md
git status
git diff --staged
```

Commit the staged change. A commit records a snapshot in the repository's
history:

```bash
git commit -m "Add practice README"
git status
git log --oneline
```

## Practice

Add a second file, inspect `git status`, stage it with `git add`, and commit it
with a short message. Use `git log --oneline` to see both commits.