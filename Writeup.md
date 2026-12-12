# Reach: OS command injection in the host check

**Location:** The `POST /` route in `server.js`, where the host is passed to `exec()`.

**Problem:** The host you type is pasted straight into a shell command (`ping -c 1 -W 2 <host>`). The shell treats characters like `;` and `|` as "run another command", so anything typed after them runs on the server too.

**Impact:** Anyone using the form can run their own commands on the server. For example, `127.0.0.1; cat desk.txt` prints the hidden desk note with release code `REACH-7741`, and `127.0.0.1; whoami` shows the server runs the app as `root`.

**Live Demo:** https://reach-patched.onrender.com

## Steps to reproduce:

1. Run the original, unpatched application locally and open http://localhost:3000.
2. In **Host**, type `127.0.0.1` and click **Check**. Observe a normal ping reply.
3. Now type `127.0.0.1; whoami` and click **Check**.
4. Observe that the reply ends with `root`. The server ran `whoami` after the ping.
5. Now type `127.0.0.1; cat desk.txt` and click **Check**.
6. Observe that the reply ends with the desk note: "Release code REACH-7741".

**Expected behavior:** Reach should only ever ping the host. Anything that isn't a hostname or IP address should be rejected, and nothing extra should run.

**Observed behavior before the patch:**

![Before patch screenshot 1](before-1.png)

![Before patch screenshot 2](before-2.png)

Before the patch, `127.0.0.1; whoami` showed the ping reply followed by `root`, and `127.0.0.1; cat desk.txt` showed the ping reply followed by the contents of `desk.txt`.

**Cause:** `exec()` runs its string through a shell (`/bin/sh`). Because the host is put inside that string, the shell reads `;` as the end of the ping command and runs whatever comes next. The app never checks that the host is actually a hostname.

## Code Examples

### Vulnerable Code (Before Patch)
```js
const { exec } = require("child_process");
...
app.post("/", (req, res) => {
  const host = String(req.body.host || "").trim();
  ...
  exec(`ping -c 1 -W 2 ${host}`, { timeout: 4000 }, (err, stdout, stderr) => {  // Unsafe: host goes into a shell command
```

If the host is `127.0.0.1; cat desk.txt`, the shell runs:

```sh
ping -c 1 -W 2 127.0.0.1; cat desk.txt
```

That is two commands. The ping runs, then `cat desk.txt` runs, and both outputs are shown on the page.

### Patched Code (After Fix)
```js
const { execFile } = require("child_process");
...
  // Only allow hostname/IP characters: letters, numbers, dots and dashes (not starting with a dash).
  if (!/^[A-Za-z0-9][A-Za-z0-9.-]{0,252}$/.test(host)) {
    return res.status(400).type("html").send(page("Enter just a hostname or IP address.", null));
  }
  // execFile runs ping directly with the host as one argument, with no shell in between.
  execFile("ping", ["-c", "1", "-W", "2", host], { timeout: 4000 }, (err, stdout, stderr) => {
```

The host now has to look like a hostname or IP address, so characters like `;`, `|`, `&`, `$` and spaces are rejected before anything runs. `execFile` also runs `ping` directly without a shell, so even if something slipped through, it would only be passed to ping as the host name, not run as a command. The host can't start with a dash either, so it can't be used to sneak in extra ping options like `-c 5`.

**Fix:**
- Replaced `exec()` with `execFile()` so no shell is used
- Passed the host as its own argument instead of building a command string
- Added a check that only allows letters, numbers, dots and dashes in the host

**Observed behavior after the patch:**

![After patch screenshot 1](after-1.png)

![After patch screenshot 2](after-2.png)

After the patch, `127.0.0.1; cat desk.txt` gets "Enter just a hostname or IP address." and nothing is run. A normal check of `127.0.0.1` still shows the ping reply.

## Exact test requests

Type these in the **Host** box.

**Extra command (expected after patch: "Enter just a hostname or IP address."):**
```
127.0.0.1; whoami
```

**Read the desk note (expected after patch: rejected, no desk note):**
```
127.0.0.1; cat desk.txt
```

**Pipe (expected after patch: rejected):**
```
127.0.0.1 | cat desk.txt
```

**Extra ping options (expected after patch: rejected):**
```
-c 5 127.0.0.1
```

## Hosted testing

On the hosted patched site, `127.0.0.1; cat desk.txt` and the other injection inputs are rejected with "Enter just a hostname or IP address.", so the desk note is never shown. Render doesn't allow `ping` to run, so normal tests don't work on the hosted site; they work when run locally.

## Normal functionality tests:

| Test | Actual result |
|---|---|
| `127.0.0.1; whoami` | Rejected with "Enter just a hostname or IP address." |
| `127.0.0.1; cat desk.txt` | Rejected; desk note not shown. |
| `127.0.0.1 \| cat desk.txt` | Rejected; desk note not shown. |
| `-c 5 127.0.0.1` | Rejected. |
| `127.0.0.1` | Up, with the ping reply. |
| `localhost` | Up, with the ping reply. |
| `no-such-host.club` | Down, "Name or service not known". |
| Empty host | Still shows "Host is required." |
| Home page, recent checks, `/health` | All still load. |

## Summary

The command injection in Reach has been patched. The host is now checked and passed to `ping` as a single argument without a shell, so extra commands can no longer be run from the form.

**Key improvements:**
- No shell is used to run ping
- Only hostname and IP characters are accepted
- Hosts can't start with a dash, so ping options can't be added
- Normal up/down checks still work

**Other issues noticed (not patched):**
- `desk.txt` (with the release code) is copied into the Docker image with the rest of the repo. It isn't served by the website, but it shouldn't be in the app folder at all.
- The Docker container runs the app as `root`, which made the injection worse.

**Verification status:**

I ran the original and patched versions in Docker and sent each test above to both. The original ran the extra commands and showed `root` and the desk note; the patched version rejected all of them, and normal host checks still worked.
