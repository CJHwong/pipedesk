# PipeDesk

A native macOS menu bar app for Dumbpipe connections and existing Secure Shell (SSH) tunnels.

PipeDesk connects two devices without a fixed remote address. It manages the Dumbpipe process, local ports, retries, and sleep recovery.
It also keeps the original SSH tunnel workflow through an explicit configuration import.

<img src="assets/PipeDesk.png" width="128" alt="PipeDesk icon">

## Requirements

- macOS 13 or later.
- Xcode Command Line Tools to build the app.
- [Dumbpipe](https://github.com/n0-computer/dumbpipe) for Connect and Share.
- An authenticated remote service, such as OpenSSH, for shell access.

The client uses AppKit and macOS process inspection. It does not run on Linux or Windows.
A remote machine can use any operating system supported by its Dumbpipe binary and chosen service.
The build targets the current Mac architecture.

## Build and install

1. Build the app:

   ```sh
   ./build.sh
   ```

2. Install the app:

   ```sh
   mkdir -p ~/Applications
   ditto .build/PipeDesk.app ~/Applications/PipeDesk.app
   open ~/Applications/PipeDesk.app
   ```

The build uses local ad hoc signing. It does not create a notarized distribution.
Build output stays under `.build`. Set `PIPEDESK_APP_PATH` to choose another output path.

## Connect two devices

1. Install Dumbpipe on both devices:

   ```sh
   brew install dumbpipe
   ```

   With Rust installed, `cargo install dumbpipe` also works.

2. On the service machine, open PipeDesk and choose **Share**.
3. Enter a name and the service port. For an SSH server, use port 22.
4. Save the share. Start it from its menu, then choose **Copy Ticket**.
5. On the other Mac, choose **Connect** and paste the ticket.
6. Choose a free local port, such as 2222. Save the connection and start it.
7. Use the local address to reach the service:

   ```sh
   ssh -p 2222 YOUR_REMOTE_USER@127.0.0.1
   ```

Check the remote host fingerprint before you accept it.
Use a distinct local port for each remote SSH host to avoid host key conflicts.

**Ticket holders can reach the shared service.** Share an authenticated service when you need access control.
Dumbpipe provides transport encryption. It does not replace the service's authentication.

Connect binds only to `127.0.0.1`. Share forwards only to `127.0.0.1` on its own machine.
The app never opens a local forward on every network interface.

## Android

Use [Patchpipe](https://github.com/walterl/patchpipe) to run the same Dumbpipe pipes on Android.
Patchpipe is an independent project, not made by PipeDesk.
PipeDesk opens its project page from **Get Patchpipe for Android**, marked as not made by PipeDesk.

1. In PipeDesk, choose **Export for Android...** and save the file.
2. Move the file to the phone and choose **Import config** in Patchpipe.
3. Start each pipe from its switch.

A Connect pipe keeps its ticket. A Share pipe keeps its saved identity, so it keeps its ticket too.
A replaced pipe keeps its on/off state, and a new pipe starts stopped. The export leaves the phone's launch setting alone.

**The export file contains tickets and identity keys in plaintext.** Move it, import it, then delete it.
A share identity works on one device at a time. Stop the Mac's share before you start it on the phone.

## Remote setup

Open **Add Pipe or Set Up Remote**, then choose **Remote Setup**.
The app provides copyable steps for macOS and Linux, including a persistent private identity.
This path needs initial access to the remote machine.
It does not install or restart a remote startup service.

For a remote Mac, PipeDesk can manage the Share process directly.
Enable Remote Login in System Settings before sharing port 22.

For a remote Linux machine, keep the listener alive in your session or configure a systemd service.
The remote setup instructions retain the same identity when you restart the listener.
PipeDesk copies a stable identity ticket for its Share profiles. Remote command output can include addresses that change after restart.
For a stable remote ticket, run `dumbpipe generate-ticket` with the same `IROH_SECRET`.

## Status and controls

An SSH tunnel shows one status line:

| Status | Meaning |
|---|---|
| Off | You switched the tunnel off. |
| Connecting... | ssh runs but does not hold its local port yet. |
| Tunnel up, checking services... | The tunnel holds its port. The first service check has not finished. |
| Connected | The tunnel holds its port and every linked service answered. |
| Tunnel up, NAME not responding | The tunnel works, but the named service on the remote does not answer. |
| Retrying in Ns: reason | ssh failed. The reason is ssh's own last message. |
| Not connected | ssh is down and reported no reason. |

Each link has a dot. A green dot means its service answered the last check. A grey dot means it did not answer or has not been checked.
PipeDesk checks each link that points at `localhost` every 30 seconds and when you open the menu.
A check opens one connection to the local port and closes it. ssh closes the connection at once when the remote service refuses it. A live service keeps it open or sends a greeting.
A tunnel with no local links checks its `probePort` instead.

A pipe shows its status in its submenu:

| Status | Meaning |
|---|---|
| Stopped | PipeDesk does not want this process running. |
| Starting | The process has not reached local readiness. |
| Listening | This connection owns its local listening port. |
| Sharing | The listener has produced a ticket. |
| Error text | The process failed or reported an error. |
| `N stranded` | The process holds N socket halves from connections that already closed. |
| `Unhealthy: N stranded sockets` | The pipe holds at least eight stranded sockets. |

Listening does not prove that the remote service responds. Open the service to check the full path.
A stranded socket never returns to its process, so PipeDesk restarts a pipe that collects them.
It waits for an idle moment first, and restarts regardless once the count passes a hard limit.
The menu bar symbol has a gap when pipes are inactive or only partly ready.
The symbol joins when all configured pipes are ready.
An unhealthy pipe does not count as ready in the menu bar.
The menu and its tooltip show separate counts for running tunnels and pipes.

SSH tunnels and transport pipes have separate controls.
Stopping an SSH tunnel leaves its transport pipe running.
Stop that pipe from its own submenu to close its listener.
PipeDesk notices an edited `ssh.json` within two seconds. It keeps every tunnel the edit did not change and restarts only the changed ones.
A file with an error keeps the running tunnels and shows the error in the menu.
When the network changes, a tunnel that waits for its next retry tries again at once.
Rarely used items sit under the **Settings** heading at the bottom of the menu.

Pipes appear under **Dumbpipe Pipes**. Each row shows the local address and a status dot: green when ready, orange when unhealthy, red after an error, grey when stopped.
Start and stop each pipe from its submenu. Copy tickets and local addresses from the same submenu.
Choose **Rename Pipe** to retitle a pipe. It keeps its ticket, its port and its saved identity.
New Dumbpipe profiles remain stopped until you start them.
Choose **Start When PipeDesk Opens** in a pipe's submenu to start that pipe whenever the app opens.
Reloading profiles stops every pipe, then starts the ones set to start at launch.
Automatic reconnection retries failed processes with a delay from five seconds to one minute.
Sleep stops active processes. Wake restarts the profiles that were active before sleep.
**Open at Login** starts the app. Pair it with **Start When PipeDesk Opens** to restore a pipe after a restart.
A tunnel from `ssh.json` waits for the pipes to listen before its first attempt, for up to 30 seconds.

## PipeDesk configuration

PipeDesk reads tunnel profiles from `~/.config/pipedesk/ssh.json`.
Choose **Import SSH Configuration** to copy an existing configuration file into that location.
Import retains the original file and starts the configured tunnels.
Imported `restartAgent` labels restart their dependencies during import and application startup.
Before starting SSH tunnels, PipeDesk checks user LaunchAgents for duplicate direct `ssh -N` commands with the same alias.
It disables and unloads those duplicate jobs. Their property list files remain available for recovery.
The disabled jobs stay disabled across login. PipeDesk becomes the only owner of those tunnels.
If PipeDesk was killed outright, its `ssh` processes keep running and hold their ports. The next launch stops the ones whose command line matches a configured tunnel exactly.
It preserves jobs for other aliases, shell sessions, alternate SSH configurations, and underlying transport services.
Migration accepts only the legacy `BatchMode`, `ExitOnForwardFailure`, `ServerAliveInterval`, and `ServerAliveCountMax` options.
If migration fails, PipeDesk shows an error and leaves its SSH tunnels stopped.
PipeDesk uses existing SSH aliases, port forwards, and authentication.
Use **Edit SSH Configuration** to add or change aliases after import.

The SSH configuration format is:

```json
{
  "tunnels": [
    {
      "name": "Example server",
      "tunnelAlias": "example-forward",
      "shellAlias": "example-shell",
      "probePort": 8080,
      "links": [
        {"label": "Web service", "url": "http://127.0.0.1:8080"},
        {"label": "Screen Sharing", "url": "vnc://localhost:5901", "remotePort": 5900}
      ],
      "controlPath": "~/.ssh/example-control.sock"
    }
  ]
}
```

Define these aliases in `~/.ssh/config`. PipeDesk runs the forward alias with `ssh -N`.
The alias needs only the host details. PipeDesk adds one `-L` forward for each link to `localhost`, `127.0.0.1` or `::1`.
The forward goes to the same port on the remote's `127.0.0.1`. Set `remotePort` when the remote port differs.
A link takes only `label`, `url` and `remotePort`. PipeDesk refuses any other key, so a misspelled `remotePort` shows as a configuration error, not as a link that never answers.
A `LocalForward` that repeats one of these is harmless, because ssh skips the duplicate.
New installations have no personal aliases, ports, or service links.
Invalid configuration does not start example connections.

### One connection to a jump host

Several ssh sessions to one host can share a single connection. In `~/.ssh/config`, give the forward alias `ControlMaster yes` and a `ControlPath`, and set `controlPath` on its tunnel to the same path. Give the other aliases for that host `ControlMaster no` and the same `ControlPath`. They ride on the tunnel's connection while it is up, and connect on their own while it is down.

The tunnel's connection keeps every forward a rider asks for, after the rider exits. So an `ssh -N -L 8080:localhost:80 <alias>` that rides on it holds port 8080 until the tunnel restarts, even after you stop it. Add the port as a link instead, and PipeDesk opens and closes it with the tunnel. For a one-off forward, run `ssh -S none -L ...` so it has a connection of its own.

A tunnel that jumps through that host must start after it, or its jump opens a connection of its own. Set `after` to the jump tunnel's name:

```json
{"name": "Inner server", "tunnelAlias": "inner-forward", "probePort": 8081, "after": "Example server", "links": []}
```

PipeDesk starts that tunnel only when the named tunnel is up, and shows "Waiting for" the name until then. When the shared connection drops, every session on it drops too, and each tunnel reconnects in that order. The named tunnel cannot have an `after` of its own.

### Web apps behind a bastion

Some bastions allow forwards only to listed hosts, and some web apps redirect to their own host name. One `-L` forward cannot serve that app. Set `socksPort` on the tunnel instead:

```json
{
  "name": "Internal admin",
  "tunnelAlias": "example-bastion",
  "probePort": 1080,
  "socksPort": 1080,
  "links": [{"label": "Admin UI", "url": "https://admin.internal.example/ui"}]
}
```

PipeDesk adds `-D 127.0.0.1:1080` to the tunnel. Each `http` or `https` link to another host then goes through that port:

1. Turn on **System Proxy for SOCKS Links** under **Settings**. It is off by default, because it changes a system setting.
2. PipeDesk serves a proxy auto-configuration (PAC) file at `http://127.0.0.1:1079/proxy.pac`. It sends each of those hosts to its tunnel's SOCKS port and every other site direct.
3. PipeDesk points the macOS automatic proxy setting of each network service at that file. Safari, Chrome, Edge, Arc, and Firefox-based browsers follow it by default, so clicking the link opens it in your default browser.
4. The link's dot checks the host through the SOCKS port. It turns green only when the bastion opens the connection and the host keeps it open.

PipeDesk leaves a network service alone when it already uses another PAC file, and says so under the setting. It records the services it changed, and any PAC URL each one held before, in `~/.config/pipedesk/system-proxy.json`. It turns them off again when you turn the setting off, when no tunnel has a `socksPort`, and when PipeDesk quits. After a crash, the next launch restores them from that record. PipeDesk sets them only while its own server holds port 1079. If another program holds the port, PipeDesk leaves the setting off, shows the error under the setting, and tries again every 30 seconds. While PipeDesk is not running, browsers reach every other site directly.

Command-line tools such as `curl` ignore the macOS proxy setting. Name the SOCKS port for them: `curl --socks5-hostname 127.0.0.1:1080 https://admin.internal.example/ui`. A browser set to "No proxy" or a manual proxy also ignores the setting.

Give each tunnel a different `socksPort`. A link must not use the same local port.

## Files and identity

| Location | Purpose |
|---|---|
| `~/.config/pipedesk/profiles.json` | Dumbpipe profiles and remote tickets. |
| `~/.config/pipedesk/keys/` | Private identity for each Dumbpipe profile. |
| `~/.config/pipedesk/ssh.json` | Imported SSH profiles. |
| `~/.config/pipedesk/system-proxy.json` | Network services whose automatic proxy setting PipeDesk changed. |
| `~/Library/Logs/pipedesk.log` | Process lifecycle and SSH diagnostics. |

Back up private identities securely. Losing an identity requires a new ticket.
The app creates identity files with owner-only access and never logs their contents.
Removing a profile retains its identity file for recovery.
Do not put profiles or identity files in Git.

Dumbpipe discovery checks a selected executable, `~/.local/bin`, `~/.cargo/bin`, and standard Homebrew paths.
Use **Choose Dumbpipe Executable** for another installation path.
Set `PIPEDESK_CONFIG_DIR` to isolate profiles during development or tests.

## Check the app

```sh
./scripts/test.sh
./scripts/test.sh --live
```

The first command checks configuration rules and the Android export mapping, and builds the app with compiler warnings treated as errors.
The live command also sends synthetic bytes through actual Dumbpipe processes and the application's process controllers.
It checks retained identity after a listener restart and cleans up its own test processes.
It needs Dumbpipe and network access to its discovery and relay services.
It does not connect to your configured services.

## Similar apps

- [Core Tunnel](https://codinn.com/tunnel/) manages OpenSSH tunnels with a graphical interface and menu bar controls.
- [SSH Tunnel Manager](https://github.com/0fuz/ssh-tunnel-manager) provides an open source macOS menu bar interface for SSH forwards.
- [Dumbpipe](https://github.com/n0-computer/dumbpipe) provides the underlying ticket-based transport as a command-line tool.

PipeDesk adds a native Connect and Share workflow around Dumbpipe while retaining existing SSH tunnel configurations.
