---
title: "Understanding Bash File Descriptors"
categories:
  - blog
tags:
  - stdout
  - stderr
  - redirection
---

# Understanding Bash File Descriptors (`stdout`, `stderr`, and `$(...)`) Step by Step

When you first run redirections inside command substitution (`$(...)`), Bash can look like it is printing lines out of order. Once you picture file descriptors as sticky notes pointing to destinations—and remember _when_ Bash updates them—every single case clicks into place.

This blog is the update to previous blog post where I had a lot of confusions regarding the redirection and the file descriptors and how it works
[Bash Standard Output / Standard Error Redirection Guide](/blog/dev-null-stdout-stderr/). This helps to clarify those confusions.

## The Test Script

```bash
#!/bin/bash
function get_latest_version() {
	echo "Resolving Host" 1>&2
	echo "Starting connection" 1>&2
	echo "Downloading JSON" 1>&2
	echo "Extracting version"
	echo "3.2.28"
	echo "Linux Redirection Test"
}

# 1. Default behavior inside command substitution
echo "the current version of foo is $(get_latest_version)"

# 2. Redirect stdout stream to stderr stream
echo "the current version of foo is $(get_latest_version 1>&2)"

# 3. Redirect stdout stream to /dev/null (only print stderr)
echo "the current version of foo is $(get_latest_version 1>/dev/null)"

# 4. Redirect stderr stream to /dev/null (only print stdout)
echo "the current version of foo is $(get_latest_version 2>/dev/null)"

# 5. Redirect stdout to output_log.txt and stderr to error_log.txt
echo "the current version of foo is $(get_latest_version 2>error_log.txt 1>output_log.txt)"

# 6a. Redirect stderr first, then point stdout to stderr (both hit the same target)
echo "the current version of foo is $(get_latest_version 2>/dev/null 1>&2)"
echo "the current version of foo is $(get_latest_version 2>log.txt 1>&2)"

# 6b. Redirect stdout to stderr first, then move stderr to /dev/null
echo "the current version of foo is $(get_latest_version 1>&2 2>/dev/null)"
```

## Where `fd 1` and `fd 2` Initially Point

In this guide, both `fd 1` (`stdout`) and `fd 2` (`stderr`) initially point to your terminal device (for example, `/dev/pts/0`) only because you launched the script interactively from a terminal. Bash does not hard-code "the screen" as a default—every new command simply inherits a copy of whatever file descriptor table its parent process handed down.

In other environments, those starting destinations are different:

| Launch context                           | Initial `fd 1` (`stdout`)                                     | Initial `fd 2` (`stderr`)                         | Practical impact                                                                             |
| :--------------------------------------- | :------------------------------------------------------------ | :------------------------------------------------ | :------------------------------------------------------------------------------------------- |
| **Interactive terminal (this script)**   | Terminal device (e.g., `/dev/pts/0`)                          | Terminal device (e.g., `/dev/pts/0`)              | Unredirected output and errors appear live on screen.                                        |
| **Inside `$(cmd)` command substitution** | Write end of a fresh `capture_pipe`                           | Cloned from parent's `fd 2` (terminal here)       | `stdout` is captured into memory; `stderr` still goes to the parent's `fd 2` target.         |
| **Cron job**                             | Mail pipe or redirected log file (or `/dev/null` if silenced) | Same mail pipe or redirected log file             | Without explicit redirections, output is emailed or discarded instead of shown on a screen.  |
| **`systemd` service**                    | System journal socket (or configured file/`null`)             | System journal socket (or configured file/`null`) | Lines go straight to `journalctl` unless overridden by `StandardOutput=` / `StandardError=`. |
| **Script after `exec > run.log 2>&1`**   | `run.log`                                                     | `run.log`                                         | Every command run afterward inherits `run.log` as its starting target for both `1` and `2`.  |

Because `N>&M` always copies whatever target is on descriptor `M` at that exact moment, `1>&2` never means "print to the screen"—it means "point `fd 1` wherever `fd 2` happens to be pointing right now."

## Five Core Rules Behind Every Result

1. **File descriptors inherit from the parent, not a hard-coded "screen."** In an interactive terminal, both `fd 1` (`stdout`) and `fd 2` (`stderr`) start pointing at your terminal device (such as `/dev/pts/0`). In cron jobs or redirected scripts, they start pointing wherever the parent sent them.
2. **Command substitution `$(...)` overrides only `fd 1` in the subshell.** Bash forks a subshell, points subshell `fd 1` at the write end of a fresh `capture_pipe`, and leaves subshell `fd 2` pointing at the same terminal device as the parent (no second pipe in between). Nested `$(...)` calls each get their own `capture_pipe` for `fd 1`.
3. **Command redirections run _before_ line 1 of the function.** Any redirection written on `get_latest_version ...` updates the subshell's file descriptors before the first `echo` executes.
4. **`N>&M` is a one-time copy, not a live link.** Writing `1>&2` copies whatever destination is written on `fd 2`'s sticky note at that exact instant onto `fd 1`. Moving `fd 2` afterward does not move `fd 1`. Because Bash reads redirections strictly left to right, order changes the outcome.
5. **The parent reads `capture_pipe` into memory for `echo`.** Parent `fd 1` stays aimed at the terminal the entire time. Bash drains `capture_pipe` via a temporary read descriptor, strips only the final trailing newline, builds the argument string for the outer `echo`, and `echo` writes that string to parent `fd 1`.

## Case-by-Case Breakdown

### Case 1: `$(get_latest_version)`

- **Subshell descriptors before line 1:** `fd 1` → `capture_pipe`, `fd 2` → terminal.
- **What happens:** Lines 1–3 use `1>&2` (temporarily copying `fd 2` onto each `echo`'s `fd 1`), so they write straight to the terminal while the function is still running. Lines 4–6 write into `capture_pipe`. Once the function finishes, the outer `echo` prints the captured text after `is `.
- **Terminal output:**

```text
Resolving Host
Starting connection
Downloading JSON
the current version of foo is Extracting version
3.2.28
Linux Redirection Test
```

### Case 2: `$(get_latest_version 1>&2)`

- **Subshell descriptors before line 1:** `1>&2` copies `fd 2` (terminal) onto `fd 1`, disconnecting `fd 1` from `capture_pipe`. Both `fd 1` and `fd 2` now point to the terminal.
- **What happens:** All six lines print immediately to the terminal during execution. `capture_pipe` receives zero bytes, so the outer `echo` finishes with a trailing space.
- **Terminal output:**

```text
Resolving Host
Starting connection
Downloading JSON
Extracting version
3.2.28
Linux Redirection Test
the current version of foo is
```

### Case 3: `$(get_latest_version 1>/dev/null)`

- **Subshell descriptors before line 1:** `fd 1` → `/dev/null` (replacing `capture_pipe`), `fd 2` → terminal.
- **What happens:** Lines 1–3 (`1>&2`) still reach the terminal immediately. Lines 4–6 write to `/dev/null` and vanish. `capture_pipe` stays empty.
- **Terminal output:**

```text
Resolving Host
Starting connection
Downloading JSON
the current version of foo is
```

### Case 4: `$(get_latest_version 2>/dev/null)`

- **Subshell descriptors before line 1:** `fd 1` → `capture_pipe`, `fd 2` → `/dev/null`.
- **What happens:** Lines 1–3 (`1>&2`) copy `fd 2` (`/dev/null`) and disappear. Lines 4–6 fill `capture_pipe` and appear inside the outer `echo`.
- **Terminal output:**

```text
the current version of foo is Extracting version
3.2.28
Linux Redirection Test
```

### Case 5: `$(get_latest_version 2>error_log.txt 1>output_log.txt)`

- **Subshell descriptors before line 1:** `fd 2` → `error_log.txt`, `fd 1` → `output_log.txt` (detaching `fd 1` from `capture_pipe`).
- **What happens:** Lines 1–3 go into `error_log.txt`, lines 4–6 go into `output_log.txt`, and `capture_pipe` receives nothing.
- **Terminal output:**

```text
the current version of foo is
```

### Case 6a: `$(get_latest_version 2>/dev/null 1>&2)` and `$(get_latest_version 2>log.txt 1>&2)`

- **Subshell descriptors before line 1:** First `fd 2` moves to `/dev/null` (or `log.txt`). Next `1>&2` copies that new target onto `fd 1`, detaching `fd 1` from `capture_pipe`.
- **What happens:** All six lines go to `/dev/null` in the first command and into `log.txt` in the second command. In both runs, `capture_pipe` stays empty and the terminal shows only `the current version of foo is `.

### Case 6b: `$(get_latest_version 1>&2 2>/dev/null)`

- **Subshell descriptors before line 1:** First `1>&2` copies `fd 2`'s _current_ target (terminal) onto `fd 1`, detaching `fd 1` from `capture_pipe`. Next `2>/dev/null` moves only `fd 2` to `/dev/null`, leaving `fd 1` on the terminal.
- **What happens:** Lines 1–3 (`1>&2`) copy `fd 2` (`/dev/null`) and vanish. Lines 4–6 write straight to the terminal via `fd 1` while `capture_pipe` remains empty.
- **Terminal output:**

```text
Extracting version
3.2.28
Linux Redirection Test
the current version of foo is
```

## Quick Summary Table

| Call inside `$(...)`                                  | `fd 1` target    | `fd 2` target   | Lines 1–3 (`stderr`) | Lines 4–6 (`stdout`) | Captured by `$(...)` |
| :---------------------------------------------------- | :--------------- | :-------------- | :------------------- | :------------------- | :------------------- |
| `get_latest_version`                                  | `capture_pipe`   | terminal        | terminal (live)      | `capture_pipe`       | Lines 4–6            |
| `get_latest_version 1>&2`                             | terminal         | terminal        | terminal (live)      | terminal (live)      | _(empty)_            |
| `get_latest_version 1>/dev/null`                      | `/dev/null`      | terminal        | terminal (live)      | `/dev/null`          | _(empty)_            |
| `get_latest_version 2>/dev/null`                      | `capture_pipe`   | `/dev/null`     | `/dev/null`          | `capture_pipe`       | Lines 4–6            |
| `get_latest_version 2>error_log.txt 1>output_log.txt` | `output_log.txt` | `error_log.txt` | `error_log.txt`      | `output_log.txt`     | _(empty)_            |
| `get_latest_version 2>/dev/null 1>&2`                 | `/dev/null`      | `/dev/null`     | `/dev/null`          | `/dev/null`          | _(empty)_            |
| `get_latest_version 2>log.txt 1>&2`                   | `log.txt`        | `log.txt`       | `log.txt`            | `log.txt`            | _(empty)_            |
| `get_latest_version 1>&2 2>/dev/null`                 | terminal         | `/dev/null`     | `/dev/null`          | terminal (live)      | _(empty)_            |
