# parrot-gui

Parrot OS with an XFCE desktop in your browser.

A Docker image for Hack The Box and other CTF labs. You get a full Parrot desktop over noVNC, with no VM to set up. It comes with a beginner tool set: nmap, gobuster, ffuf, sqlmap, Burp Suite, hydra, john, hashcat, netexec, evil-winrm, impacket, Metasploit and SecLists. OpenVPN runs inside the container, so lab traffic stays off your host network.

- **Browser or RDP**: noVNC on `localhost:6080`, RDP on `localhost:3389`.
- **Passwords**: set your own in a `.env` file, or leave them out to get random ones.
- **Shared folder**: `work/` on the host is mounted at `~/work`.

## 1. Build

```bash
cd parrot-gui
docker build -t parrot-gui .
```

This installs a beginner tool set (~7 GB). To change it, edit the `PARROT_TOOLS` list in the `Dockerfile`.

## 2. Set your passwords

```bash
cp .env.example .env
```

Edit `.env` and replace each `change-me`. Don't use quotes, because Docker keeps them as part of the password. The VNC password only uses its first 8 characters. Delete a line if you want a random password for that account. `.env` is in `.gitignore`, so it won't get committed.

## 3. Run

```bash
docker run -d --name parrot \
  --env-file .env \
  --cap-add=NET_ADMIN --device /dev/net/tun \
  -p 127.0.0.1:6080:6080 -p 127.0.0.1:3389:3389 \
  -v "$PWD/work:/home/xuser/work" \
  parrot-gui
```

To check the passwords (including any random ones):

```bash
docker logs parrot
```

## 4. Open the desktop

Go to http://localhost:6080/vnc.html and log in with the **VNC password**.

Or use an RDP client (Remote Desktop / mstsc, Remmina) on `localhost:3389` with user `xuser` and the **xuser password**.

To open the desktop from another machine, see [Connect from another machine](REMOTE.md).

## 5. Connect the VPN

Put your `.ovpn` file in the `work/` folder, then open a terminal in the desktop and run:

```bash
sudo openvpn --config ~/work/lab.ovpn
```

Use the **xuser password** for sudo. Keep this terminal open while you work.

## Stop / start

```bash
docker stop parrot
docker start parrot
```

Passwords from `.env` stay the same across stop and start. Random ones (lines you deleted from `.env`) change on each start, so check `docker logs parrot` again.

Docker reads `.env` only when it creates the container. If you change `.env`, recreate the container:

```bash
docker rm -f parrot
# then run the command from step 3 again
```
