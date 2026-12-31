# Connect from another machine

Run the container on one machine and open its desktop from another, through an SSH tunnel.

- **Deploy machine**: runs Docker and the container.
- **Connecting machine**: the one you sit at.

## Why you need a tunnel

The `docker run` command in the [README](README.md#3-run) publishes the ports on `127.0.0.1`, so only the deploy machine itself can reach them. An SSH tunnel lets you in without opening those ports to the network, and it encrypts the traffic.

## 1. Prepare the deploy machine

Start the container as described in the [README](README.md), then install an SSH server (Debian/Ubuntu):

```bash
sudo apt install openssh-server
sudo systemctl enable --now ssh
```

## 2. Open the tunnel

On the **connecting machine** (Linux, macOS or Windows PowerShell):

```bash
ssh -N -L 13389:127.0.0.1:3389 -L 6080:127.0.0.1:6080 user@DEPLOY_IP
```

Replace `user` with your account on the deploy machine (not `xuser`), and `DEPLOY_IP` with its address.

After you log in, the command prints nothing and seems to hang. That is normal: the tunnel is open. Keep the window open while you work, and press `Ctrl+C` to close the tunnel. The container keeps running.

## 3. Open the desktop

On the **connecting machine**, use either one:

- **RDP**: connect to `localhost:13389` with user `xuser` and the **xuser password**. A certificate warning is expected, because xrdp uses a self-signed certificate.
- **Browser**: go to http://localhost:6080/vnc.html and log in with the **VNC password**.

RDP and the browser open two separate desktops, so apps open in one don't show up in the other.

## How it works

```
CONNECTING MACHINE                      DEPLOY MACHINE

RDP client
    |
localhost:13389
    |
ssh client  ===== encrypted, port 22 =====>  ssh server
                                                 |
                                             127.0.0.1:3389
                                                 |  (docker -p)
                                             container:3389 (xrdp)
```

### Which localhost is which?

`localhost` and `127.0.0.1` always mean "the machine using this address". The two machines each have their own, and `-L` uses both:

```
-L 13389:127.0.0.1:3389
   |     |
   |     +-- used by the DEPLOY machine: its own 127.0.0.1:3389
   +-------- opened on the CONNECTING machine: its localhost:13389
```

The connecting machine never uses the `127.0.0.1` in the middle. It sends that address to the SSH server, which opens the connection from the deploy machine.

### Command options

| Part | Meaning |
|---|---|
| `-N` | Only forward ports, don't open a remote shell |
| `-L 13389:127.0.0.1:3389` | RDP. Local port 13389 is used because Windows often already uses 3389 |
| `-L 6080:127.0.0.1:6080` | noVNC (browser) |

## Problems

| Error | Likely cause |
|---|---|
| `Connection refused` on port 22 | The SSH server isn't running |
| `Connection timed out` | Wrong IP, a firewall, or WSL2 (see below) |
| `Address already in use` | The local port is taken. Change the first number, e.g. `23389:127.0.0.1:3389` |
| `open failed: connect failed` | The tunnel works, but the container isn't running |
| The tunnel drops when idle | Add `-o ServerAliveInterval=60` to the `ssh` command |

**WSL2**: by default, other machines can't reach WSL2 directly. If you deploy there, install Tailscale inside WSL and use its IP as `DEPLOY_IP`, or turn on WSL's mirrored networking mode and allow port 22 through the Windows firewall.

## Security

- Don't change `127.0.0.1` to `0.0.0.0` in `docker run` on a machine reachable from the internet. RDP would be protected only by a password, and `xuser` has sudo.
- If SSH is reachable from the internet, use SSH keys instead of passwords.
