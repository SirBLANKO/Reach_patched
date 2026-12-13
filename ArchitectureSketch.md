```mermaid
flowchart TD
    Browser["Visitor Browser"]
    Server["Express Server<br/>POST / route"]
    Ping["ping process<br/>(child_process)"]
    Page["page() HTML<br/>result card + recent checks"]

    Browser -->|"POST / with host"| Server
    Server -->|"ping -c 1 -W 2 host"| Ping
    Ping -->|"stdout / stderr"| Server
    Server -->|"Builds page"| Page
    Page -->|"HTML Response"| Browser
```

- **What process sends the check:** The Node/Express server starts a separate `ping` program on the server using `child_process`. Before the patch it used `exec()`, which runs the command through a shell (`/bin/sh`). After the patch it uses `execFile()`, which runs `ping` directly.

- **What the form accepts:** One field, `host`. Before the patch it accepted any text at all, which is why `127.0.0.1; whoami` worked. After the patch it only accepts letters, numbers, dots and dashes (and can't start with a dash).

- **What a reply looks like:** If the host answers, the card says **UP** and shows ping's output (1 packet sent, 1 received, and the time). If it doesn't answer or the name can't be found, the card says **DOWN** and shows the error, like "Name or service not known". The two rows under "Recent checks" are hard-coded examples, not real checks.

- **What else is in the repo:** `desk.txt` is a desk note with release code `REACH-7741`. The page never links to it and the server doesn't serve it, but it sits in the app folder, so the command injection could read it with `cat desk.txt`.
