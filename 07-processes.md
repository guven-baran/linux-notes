# Process Management — Lesson 7

## Finding Processes
| Command | What it does |
|---------|--------------|
| `ps aux` | List all running processes |
| `ps aux \| grep <name>` | Find a specific process |
| `pgrep <name>` | Return the PID of a process by name |
| `top` | Live process monitor (press `q` to quit) |
| `htop` | Friendlier live monitor (`sudo apt install htop`) |

## Killing Processes
| Command | What it does |
|---------|--------------|
| `kill <PID>` | Send SIGTERM (polite request to exit) |
| `kill -2 <PID>` | SIGINT (same as Ctrl+C) |
| `kill -9 <PID>` | SIGKILL (force kill, last resort) |
| `pkill <name>` | Kill all processes matching a name |
| `kill -l` | List all signals |

Order of escalation: `kill <PID>` first, `kill -9 <PID>` only if needed.

## Foreground and Background Jobs
| Command / Key | What it does |
|---------------|--------------|
| `<command> &` | Start a command in the background |
| `Ctrl+Z` | Suspend the foreground job |
| `jobs` | List jobs in this shell |
| `bg %1` | Resume job 1 in the background |
| `fg %1` | Bring job 1 to the foreground |
| `Ctrl+C` | Interrupt the foreground job |

## Process States (STAT column in `ps`)
- `R` running
- `S` sleeping
- `T` stopped
- `Z` zombie

## Notes
- Killing a managed service process may cause systemd to restart it; use `systemctl stop` instead.
- Ctrl+C sends SIGINT; Ctrl+Z sends SIGTSTP.

## Security Relevance
- `ps aux` / `htop` are first steps in incident investigation: look for unexpected processes or unusual CPU use.
- Malicious tools can run as background jobs; knowing how to list and stop them is a core defensive skill.
