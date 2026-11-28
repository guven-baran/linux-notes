# Package Management — Lesson 5

## Core Concepts
- **Package:** a program/app bundled for installation.
- **Package manager:** installs/removes packages for you.
- **Repository:** a server that stores packages.

## apt (main tool — Debian/Kali/Ubuntu)
| Command | What it does |
|---------|--------------|
| `sudo apt update` | Refresh the package list (always run before installing) |
| `sudo apt install <pkg>` | Install a package (handles dependencies automatically) |
| `sudo apt remove <pkg>` | Remove a package (keeps config) |
| `sudo apt purge <pkg>` | Remove a package and its config |
| `sudo apt upgrade` | Upgrade installed packages |
| `sudo apt search <term>` | Search for a package |
| `apt list --installed` | List installed packages |

Common pattern: `sudo apt update && sudo apt install <pkg>`

## dpkg (low-level, for local .deb files)
- `.deb` = Debian package file (like `.exe` on Windows).
- Does NOT resolve dependencies automatically.

```
sudo dpkg -i program.deb
sudo apt --fix-broken install
```

## Language Package Managers
| Tool | For | Example |
|------|-----|---------|
| `pip3` | Python packages | `pip3 install -r requirements.txt` |
| `gem` | Ruby packages | `gem install <name>` |

## git — Cloning Tools from GitHub

sudo apt install git
git clone <repo-url>


Standard workflow for a Python tool from GitHub:

git clone <repo-url> # 1. download
cd <tool-folder> # 2. enter it
pip3 install -r requirements.txt # 3. install requirements
python3 tool.py -h # 4. run (-h for help)


## snap (alternative, app store style)

sudo snap install code --classic
