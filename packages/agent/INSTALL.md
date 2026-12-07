# noders-agent: install guide

This guide shows how to put the NODERS HIGH agent on a server you own (Linux, macOS or Windows).
After the install, you pair the agent with your NODERS HIGH account in your browser (`https://noders-high.org`).
Then you build and watch nodes from the website.

How to use this guide: do sections 1 to 3 in order. Use the other sections only when you need them.
Each section starts with one line that tells you when to read it.

- Section 1: install the agent.
- Section 2: pair it with your account.
- Section 3: keep it running after a restart.
- Section 4: start your first build.
- Section 5: check a file you downloaded by hand.
- Section 6: install by hand, when the one-line install does not work.
- Section 7: update.
- Section 8: uninstall.
- Section 9: fixes for common problems.

---

## 1. Install with one line (recommended)

Read this when: you are installing the agent for the first time.

You need a terminal on the server, and permission to use administrator rights (`sudo` on Linux and macOS, PowerShell on Windows).

### macOS / Linux

```bash
curl -fsSL https://noders-high.org/install.sh -o ~/noders-install.sh && bash ~/noders-install.sh
```

The installer puts the program in `/usr/local/bin`. It asks for your password (`sudo`) only if you cannot write to that folder.
To install into another folder you can write to, put `NODERS_INSTALL_DIR=<dir>` in front of `bash` in the line above.

What the installer does, in this order:
- It finds your system (macOS or Linux) and your CPU type (ARM64 or x86_64).
- It downloads the matching program from the GitHub releases page of this project.
- It checks the download against a fingerprint (SHA-256) written inside the installer. If they do not match, it stops and installs nothing.
- On macOS it removes the "downloaded from the internet" mark (`com.apple.quarantine`), so the system does not block the program.
- It puts the program at `/usr/local/bin/noders-agent`.
- It runs `noders-agent --version` to check that the program answers.

When it works, the last lines say "Installation complete." and list the next steps (section 2).
If the installer warns that `noders-agent` is not on your PATH, it prints a line like `Try: export PATH="<folder>:$PATH"`. Run the `export` part, then try again.

### Windows (PowerShell)

You need Windows PowerShell 5.1 or newer.

```powershell
powershell -NoProfile -c "irm https://noders-high.org/install.ps1 | iex"
```

What the installer does:
- It downloads the Windows program and checks it against the same kind of fingerprint.
- It puts the program at `%LOCALAPPDATA%\NodersHigh\noders-agent.exe`.
- It adds that folder to your user PATH. Open a new PowerShell window afterwards, so the new PATH is used.
- It checks that the program answers `--version`.
- It registers a task named `NodersHighAgent` that starts the agent when you sign in to Windows.

If your Windows server restarts and nobody signs in, the agent does not start. See section 3.3.

---

## 2. Pair the server with your account

Read this when: the install is done and you see "Installation complete.".

macOS / Linux:

```bash
sudo noders-agent login
```

Windows (a normal PowerShell window, no administrator needed):

```powershell
noders-agent login
```

What you see and do:
1. The terminal prints two numbered lines in Japanese (right now the agent's messages are in Japanese). Under line 1) is a web address. Under line 2) is a short code. A line near the end shows the time when the code expires. Copy the address and the code.
2. Open the address in your browser. Sign in to NODERS HIGH if it asks.
3. Type the code from the terminal into the page. Only type a code that this terminal shows. Never type a code that someone sent you by message or email.
4. The terminal reports that the login worked. The server now shows up on your NODERS HIGH account.

If the code expires before you use it, the terminal shows a new one in the same window. Type the new code. You do not need to run the command again.

Important: after the pairing works, this same window keeps running as the agent. Leave it open, or press Ctrl+C and go to section 3.
Only one agent can run on a server at a time.

On Linux and macOS, use `sudo` for `login`. In the next step the agent runs as the administrator (root). `sudo` makes the settings go to the folder that the service reads.

---

## 3. Keep the agent running after a restart

Read this when: you paired the server and you want the agent to start again by itself after a restart.

### 3.1 Linux and macOS (recommended)

First stop the agent in the login window with Ctrl+C. Then run:

```bash
sudo noders-agent install
```

- On Linux this sets up a systemd service named `noders-agent`. On macOS it sets up a launchd daemon named `org.noders-high.agent`. Both start the agent right away and again after every restart.
- By default the service runs as the administrator (root).
- If you skip this step, the agent only runs in your terminal. It stops when you close the window or restart the server.

Useful commands on Linux:

```bash
systemctl status noders-agent   # is it running?
journalctl -u noders-agent -f   # watch the log (press Ctrl+C to stop watching)
```

To run the service as a normal user instead of root, see section 3.4.

### 3.2 Windows

The installer in section 1 already registered a task that starts the agent when you sign in to Windows (as the same user).
Nothing more is needed on a computer where someone signs in after each restart.
If you close the login window, or after a restart, you can also start it yourself in PowerShell:

```powershell
noders-agent start
```

Leave that window open. If the install window said it could not register the scheduled task, the agent will not start by itself. Use `noders-agent start` after each restart.

### 3.3 Windows server that nobody signs in to

Read this when: your Windows server restarts by itself and no person signs in afterwards.

The task from section 1 starts only when a person signs in. On a server where nobody signs in, the agent stays stopped after a restart, and nothing watches or repairs your nodes until it runs again.

This guide does not offer a setup for this case yet. We do not give commands for it here, because we have not tested a safe way to do it on a real Windows server.

What you can do now:
- Start the agent yourself after each restart (section 3.2): run `noders-agent start` in PowerShell and leave the window open.
- Or sign in to the server after each restart, so the task from section 1 starts the agent.

If you need an agent that starts on a server where nobody signs in, write to support@noders-high.org before you rely on it. Until it runs again, nothing watches or repairs your nodes.

### 3.4 Advanced (Linux and macOS): run the service as a normal user

Read this when: you must not run the agent as root, and you know how to manage users and sudoers rules.

If you are not sure, skip this section. The default (root) is simpler.

The user must already exist (the agent does not create users).
Start with `sudo noders-agent login` as in section 2. This creates the settings in the root folder.
Then follow these steps. Replace `U` with the user name and `<U-home>` with that user's home folder.

```
# 1. Make sure the program is in a place that U can write to. /usr/local/bin is not enough.
# 2. sudo mkdir -p <U-home>/.noders-high
# 3. sudo cp -a /root/.noders-high/. <U-home>/.noders-high/
# 4. sudo chown -R U:"$(id -gn U)" <U-home>/.noders-high
#    Do NOT change the owner of /root/.noders-high. Copy first, then change the owner of the copy.
# 5. NODERS_RUN_AS=U sudo -E noders-agent install
# 6. Right away: sudo noders-agent print-sudoers-rule
#    Read the text it prints. Then run sudo visudo and paste it there yourself.
# 7. Keep /root/.noders-high as a backup until you have checked that everything works.
```

Things to know:
- Until step 6 is done, automatic restarts of your nodes do not work. The nodes themselves keep running, and monitoring continues.
- The agent only prints the sudoers text. It never changes your sudoers files. You paste it yourself.
- For nodes that run in containers (for example Docker), automatic restart is not supported when the agent runs as a normal user. Keep the agent as root, or restart those nodes by hand.
- To go back to root: do not change the owner of the old user's home folder to root. Run `sudo noders-agent login` again (this creates a fresh `/root/.noders-high`), then run `sudo noders-agent install` without `NODERS_RUN_AS`.
- Do not delete the old user with `userdel -r` until you have checked that the running service no longer points to that user's home folder.
- When you remove or replace a node, its sudoers line is not removed for you. Open `sudo visudo` and delete lines you no longer need.

---

## 4. Start your first build

Read this when: the agent is paired and running.

Linux and macOS:

```bash
sudo noders-agent status
```

Windows (PowerShell):

```powershell
noders-agent status
```

This prints the saved settings of this server (device ID, API address, number of watched nodes, send interval). It does not tell you whether the agent is running. Right now this output is in Japanese, too. If it says the agent is not set up, run `login` again as in section 2 (with `sudo` on Linux and macOS, to match how you paired).
To see whether the agent is running: on Linux use `systemctl status noders-agent` (section 3.1). On macOS use `sudo launchctl list org.noders-high.agent`. On Windows, check that the agent window is open, or run `Get-ScheduledTask -TaskName NodersHighAgent`.

Then use your browser:
1. Open `https://noders-high.org` and sign in.
2. Choose "Build a new node" to build a new node, or "Watch a running node" to watch one that already runs on this server.
3. Pick this server and follow the steps on the page.

---

## 5. Check a file you downloaded by hand

Read this when: you downloaded the program yourself (section 6). You must do this check before you run the file.
The one-line installer in section 1 does this check for you.

The fingerprints below are the ones written inside the installer. They belong to one exact release tag.

| Item | Value |
|---|---|
| Release tag | `v0.1.32` |
| `noders-agent-darwin-arm64` | `77d7917ac7bb2fd439b7462ff70483a175947c7d292a46915d00e3f7e8295cf9` |
| `noders-agent-darwin-x64` | `d5fb9bb6d367712d19cff9d43872dce5c03f78a6df6d8334d11f1a38a9dd5ac9` |
| `noders-agent-linux-x64` | `168eec74ee83fb8db6c45a0ba9da23a38753a879d18e7c3a05773e7f6df9a5c6` |
| `noders-agent-linux-arm64` | `d1af959670c5fdf043d89d48c25c941ae58d311352ea19a630bd3c324404c233` |
| `noders-agent-windows-x64.exe` | `7190faba810ad56d982dc7a2c5fcd82317fa614fcb1cc183e05c029f779e7638` |

Download from the address of this exact tag (`releases/download/<tag>/<file name>`), not from `releases/latest`.
The values above belong to the tag in the table. If you download from `releases/latest`, the file changes when a newer version comes out, and it will no longer match the table.

If a value in the table starts with `__`, this guide has no fingerprints yet. Do not install by hand until it does; use the one-line install in section 1.

Compute the fingerprint of your file:

```bash
# macOS
shasum -a 256 <your file>
# Linux
sha256sum <your file>
```

```powershell
# Windows
Get-FileHash .\noders-agent-windows-x64.exe -Algorithm SHA256
```

If the value is not exactly the one in the table, do not run the file. Delete it and tell us on the
[Issues page](https://github.com/noders-high/noders-high-releases/issues).

### 5.1 Signature keys

Read this when: you want a second check, or the table above still shows `__` values.

Each release from v0.1.31 on has a file `SHA256SUMS.txt` and a signature for it, `SHA256SUMS.txt.sig` (Ed25519). Releases before v0.1.31 have no signature.
The agent applies its own updates only when the signature is valid under one of these two keys.

The same keys, and the steps to check a release by hand with OpenSSL 3, are on `https://noders-high.org/release-signing-keys.txt`.
That site is a different place from GitHub, which is why it is a good place to compare. The `openssl` that comes with macOS (`/usr/bin/openssl`) cannot check this kind of signature.

| Key | base64 (raw 32 bytes) |
|---|---|
| 1 (active) | `49nx36PvJnYosoGXKCHGDsnB7eUSxAp7HxOYZGucYJc=` |
| 2 (reserve) | `V1Q42gjzl/DqnW5Aq0jVC9Av2QUsq7BQcssh5/CCbMQ=` |

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEA49nx36PvJnYosoGXKCHGDsnB7eUSxAp7HxOYZGucYJc=
-----END PUBLIC KEY-----
```

```
-----BEGIN PUBLIC KEY-----
MCowBQYDK2VwAyEAV1Q42gjzl/DqnW5Aq0jVC9Av2QUsq7BQcssh5/CCbMQ=
-----END PUBLIC KEY-----
```

---

## 6. Install by hand

Read this when: the one-line install in section 1 does not work (for example, it is blocked on your network).

Download the program from the [GitHub releases page](https://github.com/noders-high/noders-high-releases/releases/latest) and do the check in section 5 before you run anything.
Pick the file for your system. Not sure about your CPU? Run `uname -m` (`arm64` or `aarch64` means ARM64; `x86_64` means x86_64).

| System | File name |
|---|---|
| macOS, Apple Silicon (M1, M2, M3 ...) | `noders-agent-darwin-arm64` |
| macOS, Intel | `noders-agent-darwin-x64` |
| Linux, x86_64 | `noders-agent-linux-x64` |
| Linux, ARM64 (for example Raspberry Pi) | `noders-agent-linux-arm64` |
| Windows, 64-bit | `noders-agent-windows-x64.exe` |

### macOS (Apple Silicon example)

```bash
# 1. Download. mktemp makes a new private file name each time.
TAG=vX.Y.Z   # replace with the release tag from section 5
f=$(mktemp)
curl -fsSL -o "$f" \
  "https://github.com/noders-high/noders-high-releases/releases/download/${TAG}/noders-agent-darwin-arm64"

# 2. Check it before you do anything else.
shasum -a 256 "$f"
#    If the value is not the one for noders-agent-darwin-arm64 in section 5:
#    run  rm -f "$f"  and stop here.

# 3. Remove the "downloaded from the internet" mark.
xattr -d com.apple.quarantine "$f" 2>/dev/null || true

# 4. Put it on your PATH (asks for your password), and clean up.
sudo install "$f" /usr/local/bin/noders-agent && rm -f "$f"

# 5. Check that it answers.
noders-agent --version
```

For an Intel Mac, use `noders-agent-darwin-x64` in step 1 and compare with that row in step 2.

### Linux (x86_64 example)

```bash
TAG=vX.Y.Z   # replace with the release tag from section 5
f=$(mktemp)
curl -fsSL -o "$f" \
  "https://github.com/noders-high/noders-high-releases/releases/download/${TAG}/noders-agent-linux-x64"

# Check it. The value must be the one for noders-agent-linux-x64 in section 5.
sha256sum "$f"
#   If it is not, run  rm -f "$f"  and stop here.

sudo install "$f" /usr/local/bin/noders-agent && rm -f "$f"
noders-agent --version
```

For ARM64, use `noders-agent-linux-arm64` in both places.

### Windows

1. Download `noders-agent-windows-x64.exe` from `https://github.com/noders-high/noders-high-releases/releases/download/<tag>/noders-agent-windows-x64.exe` (put your tag in place of `<tag>`).
2. In PowerShell, in the folder with the file, run `Get-FileHash .\noders-agent-windows-x64.exe -Algorithm SHA256` and compare the result with the table in section 5.
3. Only if they match, remove the "downloaded from the internet" mark: `Unblock-File .\noders-agent-windows-x64.exe`
4. Run `.\noders-agent-windows-x64.exe login` in that folder, and leave that window open.

A file installed by hand has no start-at-sign-in task. After each restart, run `.\noders-agent-windows-x64.exe start` in the same folder, and leave the window open. Until you do, nothing watches or repairs your nodes.

Then continue with section 2. On Linux and macOS, `sudo noders-agent login` works because the program is now on your PATH.

---

## 7. Update

Read this when: a new agent version is out and you want it now.

Run the same one-line install again. It is safe to run it more than once.

```bash
curl -fsSL https://noders-high.org/install.sh -o ~/noders-install.sh && bash ~/noders-install.sh
```

On Windows, first stop the running agent: close the agent window, and run `Stop-ScheduledTask -TaskName NodersHighAgent` in PowerShell. A running program cannot be replaced. Then run the PowerShell line from section 1 again.

On Linux and macOS, the service keeps running the old program until it restarts. After the install line, restart it. On macOS, run `sudo noders-agent install` (it unloads and loads the daemon again, so it restarts). On Linux, run:

```bash
sudo systemctl restart noders-agent
```

(On Linux, `sudo noders-agent install` also restarts the service, unless it prints that it did NOT restart. The `systemctl` line works in both cases.)

The installer puts in the version that the installer itself points to. That version can be a little older than the newest release.
This is normal: the running agent updates itself, and it only applies updates whose signature is valid.

---

## 8. Uninstall

Read this when: you want to remove the agent from this server.

Linux and macOS:

First check where the settings are. This prints the home folder that `sudo` uses on your machine, and the folders that exist:

```bash
sudo sh -c 'echo "$HOME"; ls -d "$HOME"/.noders-high /root/.noders-high /var/root/.noders-high 2>/dev/null'
```

In the last command below, replace `/root/.noders-high` with the settings folder that this check listed. If the check listed no settings folder, the settings are already gone: skip the last command.

Then run these three commands in this order:

```bash
sudo noders-agent uninstall      # stops the service and removes it. Do this first.
sudo rm /usr/local/bin/noders-agent
sudo rm -rf /root/.noders-high   # the agent settings, including its login token
```

- On macOS the root settings folder is `/var/root/.noders-high` instead.
- If you paired without `sudo`, the settings folder is `~/.noders-high` in your own home folder.
- Run the last line only when you are sure. It deletes the pairing, and you would have to pair again.

Windows (PowerShell):

```powershell
noders-agent uninstall
```

This removes the `NodersHighAgent` task. If you prefer, `schtasks /delete /tn NodersHighAgent /f` does the same.
It does not delete files. To remove the rest, delete the folder `%LOCALAPPDATA%\NodersHigh` and the settings folder `%USERPROFILE%\.noders-high`.
The folder entry in your user PATH stays; you can remove it in the Windows environment-variable settings.

---

## 9. Problems and fixes

Read this when: something did not work.

### macOS says the program is damaged or cannot be opened
macOS may still have the "downloaded from the internet" mark on the file. Remove it:

```bash
xattr -d com.apple.quarantine $(which noders-agent)
```

### macOS says `No such file or directory` when it puts the program in `/usr/local/bin`
Some newer Macs do not have this folder. Run `sudo mkdir -p /usr/local/bin`, then run the install again.

### Linux says "Permission denied"
You cannot write to `/usr/local/bin`. Use `sudo install ...` as in section 6, or run the one-line install and let it ask for your password.

### The installer says "Checksum mismatch" and "NOT installing"
The file you downloaded is not the one that was published. Do not run it. Try again later or from another network. If it happens again, tell us on the
[Issues page](https://github.com/noders-high/noders-high-releases/issues).

### `noders-agent login` shows no web address
- Check that the server can reach our API: `curl -I https://api.noders-high.org` should print a response, not a connection error.
- The agent checks the certificate of that server on purpose. A proxy that opens and re-signs HTTPS traffic can make the connection fail. Allow direct HTTPS access to `api.noders-high.org` from this server.

### The agent says the settings file is damaged
The settings folder is `~/.noders-high` (or `/root/.noders-high` for the root service). Repair or delete the file `config.json` in it, then pair again (section 2).

### `noders-agent: command not found` on Windows
Open a new PowerShell window. The installer changed your PATH, and old windows do not see it.

### Still stuck
Ask on the [Issues page](https://github.com/noders-high/noders-high-releases/issues). Do not post your pairing code, your settings files or any tokens.
