# Tutorial 5: Processes

Run these examples in Ubuntu on WSL. A process is a running program. Linux
assigns each process a process ID, or PID, so you can inspect or stop it.

## Run a command in the foreground

Start a short wait in the foreground:

```bash
sleep 20
```

The terminal stays busy until the command finishes. Press **Ctrl+C** to stop
it early. This sends an interrupt to the foreground process.

## List your processes

Show processes running under your account:

```bash
ps -u "$USER" -o pid,ppid,stat,comm
```

`PID` is the process ID, `PPID` is its parent process ID, `STAT` shows its
state, and `COMMAND` shows the program name. The exact list changes as
programs start and finish.

## Start and stop a background process

Add `&` to start a command in the background so you can keep using the
terminal. This example starts a short-lived `sleep` process:

```bash
sleep 60 &
sleep_pid=$!
echo "$sleep_pid"
```

`$!` contains the PID of the most recently started background process. Use it
to inspect that process. `jobs -l` lists background jobs in the current shell:

```bash
jobs -l
ps -p "$sleep_pid" -o pid,ppid,stat,comm
```

Stop the process you started:

```bash
kill "$sleep_pid"
```

`kill` sends a request to stop the process. Here it targets only the PID saved
from our `sleep` command. Avoid killing a process unless you know what it is;
do not use `kill -9` for this exercise.

## Practice

Start another `sleep` process in the background, save its PID, find it with
`ps`, and stop it with `kill`. Use only the PID from the process you started.