# Tutorial 4: File permission basics

Run these examples in Ubuntu on WSL, inside your practice folder. Git Bash may
not enforce Unix permissions the same way.

## Read a permission listing

Create a practice file and inspect its permissions:

```bash
cd ~/linux-practice
printf 'Practice file\n' > permissions.txt
ls -l permissions.txt
```

The permission string at the start of the listing looks like `-rw-r--r--`.
Read it in four parts:

```text
- | rw- | r-- | r--
type owner group others
```

The first character describes the entry type. The next three characters are
the owner's permissions, the next three are the group's, and the final three
are for others. `r` means read, `w` means write, and `x` means execute. A dash
means that permission is not set.

The owner and group names appear later in the `ls -l` listing. To see your
current account and its group memberships, run:

```bash
id
```

For a file, Linux checks the permission sets in this order: if your account
owns the file, it uses the owner permissions. Otherwise, if you belong to the
file's group, it uses the group permissions. If neither applies, it uses the
others permissions. Only one set is used; being in the file's group does not
add those permissions to the owner's set.

## Change permissions with letters

Make a small script and allow its owner to run it:

```bash
printf '#!/usr/bin/env bash\nprintf "Hello from a script\\n"\n' > greet.sh
chmod u+x greet.sh
ls -l greet.sh
./greet.sh
```

In `chmod u+x`, `u` means the owner and `+x` adds execute permission. The
`./` tells the shell to run the script from the current folder.

Use `g` for the file's group, `o` for others, and `a` for all three classes:

```bash
chmod g+x greet.sh   # allow the group to run it
chmod o+x greet.sh   # allow others to run it
chmod go+x greet.sh  # allow both the group and others to run it
chmod a+x greet.sh   # allow the owner, group, and others to run it
```

These are alternatives; choose the command for who should be able to run the
script. You may also see `chmod +x greet.sh`. When `who` is omitted, it uses
the default set of users. Use `chmod a+x` to explicitly include the owner,
group, and others.

You can add and remove a permission. These commands first ensure the owner has
write permission, then remove it:

```bash
chmod u+w permissions.txt
ls -l permissions.txt
chmod u-w permissions.txt
ls -l permissions.txt
```

Here, `u` means the owner, `+w` adds write permission, and `-w` removes it.

## Change permissions with numbers

Each permission has a number: read is 4, write is 2, and execute is 1. Add
the values for each group of users. For example, `640` means the owner can
read and write, the group can read, and others have no permissions.

```bash
chmod 640 permissions.txt
ls -l permissions.txt
```

The listing should now begin with `-rw-r-----`.

## Practice

Create `private-notes.txt` and set its permissions so only its owner can read
and write it. Check the result with `ls -l`. Avoid `chmod 777` and avoid
changing permissions on system files or folders.