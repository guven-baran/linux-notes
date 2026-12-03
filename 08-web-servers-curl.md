# Web Servers, curl and wget — Lesson 8

## Quick Web Server with Python
```
mkdir ~/web && cd ~/web
python3 -m http.server 8000 --bind 127.0.0.1
```
| Command | What it does |
|---------|--------------|
| `python3 -m http.server` | Serve the current directory on port 8000 |
| `python3 -m http.server <port>` | Use a custom port |
| `--bind 127.0.0.1` | Only accept connections from this machine |
| `Ctrl+C` | Stop the server |

- The server shares the directory it was started in.
- If the directory has an `index.html`, it is shown; otherwise a file listing appears.
- `localhost` and `127.0.0.1` both refer to this machine (loopback address).
- Security: never serve a directory with sensitive files; prefer binding to localhost.
- Use case: simple file transfer between machines in a lab or authorized test.

## curl (talking to websites from the terminal)
| Command | What it does |
|---------|--------------|
| `curl <url>` | Print the page source |
| `curl -o <file> <url>` | Save the output to a file |
| `curl -I <url>` | Show only the response headers |
| `curl -v <url>` | Verbose: show request (`>`) and response (`<`) |

## wget
| Command | What it does |
|---------|--------------|
| `wget <url>` | Download a file |

## HTTP Basics
- **GET**: request data; **POST**: send data.
- **Status codes**: `200 OK` (success), `404 Not Found` (page does not exist).
- **Headers**: metadata about the request/response (server type, content type, status).
- **Ports**: HTTP 80, HTTPS 443; custom ports (e.g. 8000) must be written in the URL.

## Apache on Kali
```
sudo systemctl start apache2
curl -I http://localhost
sudo systemctl stop apache2
```
If it fails to start: `sudo journalctl -xe` and `sudo ss -tulpn` (usually a port conflict).

## Security Relevance
- Web security (OWASP) builds on understanding requests, responses, headers and status codes.
- `curl -I` reveals server information, a first step in reconnaissance.
- Only test systems you own or are authorized to test.
