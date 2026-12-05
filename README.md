# myownreference

A personal reference repo of Linux notes, small Bash scripts and dotfile snippets, collected while learning shell scripting and setting up an Arch Linux machine. It is not an application - it is a place to keep commands and configs worth reusing.

## Contents

| File | What it is |
|------|------------|
| `arith.sh` | Bash arithmetic expansion example (`+ - / *`). |
| `bash1.sh` | First "hello" script. |
| `variable.sh` | Bash variable and string interpolation example. |
| `music` | Plays `~/Music` in shuffle mode with `mpv` (audio only). |
| `commands` | Installs the CUDA toolkit and `nvidia-smi` with `pacman`. |
| `codegenrunner.sh` | Launcher template for a local Groq-based code generator (`runner.py`): sets `GROQ_API_KEY` and runs a hard-coded path. Edit the key placeholder and path before use. |
| `shift_to_postgresql.sh` | Opens `psql` as the `postgres` user. |
| `iflazydoesntworks.sh` | Manually clones `lazy.nvim` into Neovim's package path when the normal bootstrap fails. |
| `pip.conf` | pip config that sets `break-system-packages = true`. |
| `fastfetch/config.jsonc` | Custom fastfetch layout (boxed Hardware/Software sections). |
| `what_bash.txt` | Copy of a `~/.bashrc` (aliases, prompt, PATH, conda init block). |
| `udemycourse` | Linux security course notes: John the Ripper, locking/expiring user accounts, AIDE file-integrity checks, rkhunter and chkrootkit. |
| `SOLUTIONS_README.md` | Write-up of solutions (Python) for four coding-assessment problems: tree beauty with square-free parts, GCD subsequence queries, longest non-decreasing subsequence with XOR >= M, and tree edge flipping with pattern matching. |

## Usage

Run any script directly with Bash:

```bash
bash arith.sh
bash music          # requires mpv
```

Config files are meant to be copied to their usual locations, e.g.:

```bash
cp fastfetch/config.jsonc ~/.config/fastfetch/config.jsonc
cp pip.conf ~/.config/pip/pip.conf
```

Several scripts assume Arch Linux (`pacman`) and the author's own paths.

## Notes

- `bash1.sh` starts with `!/bin/bash` instead of `#!/bin/bash`, so run it with `bash bash1.sh` rather than `./bash1.sh`.
- `SOLUTIONS_README.md` refers to an `answer_helper` module that is not in this repo; the code lives inline in that document. Its own test notes mark Problems 2 and 4 as failing some cases.
- `pip.conf` disables pip's protection against modifying system Python packages; use with care.
