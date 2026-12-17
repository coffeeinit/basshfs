# basshfs

**Bash-Accessible SSH File System** (`v2.00`) lets you inspect, edit, copy, and manage remote files over SSH from your local Bash shell as if they were mounted locally—without needing FUSE.

## Requirements

* **Perl `v5.44+`** (core modules only—zero CPAN dependencies)
* **Bash** and **OpenSSH** (`ssh` with key/agent authentication)

## Installation

```sh
chmod +x basshfs
perl -c basshfs
```

Copy `basshfs` into `$PATH` (e.g., `/usr/local/bin` or `~/bin`) and optionally copy `basshfs.1` into your `$MANPATH`.

## Usage

```sh
# Mount a remote directory
eval "$(basshfs user@host1:/var/log /mnt/host1)"

# Mount via a jump host or custom ssh options
eval "$(basshfs -s 'ssh -J bastion1' host1:/data /mnt/data)"

# Pass default flags to a wrapped command
eval "$(basshfs -ols='--color=always' host1:/data /mnt/data)"

# List virtual mounts
basshfs -l

# Unmount
eval "$(basshfs -u /mnt/host1)"
```

For non-interactive scripts, enable alias expansion first:

```bash
#!/bin/bash
shopt -s expand_aliases
eval "$(basshfs host1:/data /mnt/data)"
```

## Notes

* Remote files for whole-file tools (`cat`, `diff`, `grep`, `cmp`, `wc`) are fetched into `$HOME/.basshfs` before execution, so avoid using those on multi-gigabyte files.
* Shell I/O redirection (`<` / `>`) still operates locally; use `cat` and `tee` in pipelines for remote streams.
