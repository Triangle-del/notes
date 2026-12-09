# xrdp Remote Desktop

xrdp provides remote desktop access using the Remote Desktop Protocol (RDP).
These instructions are for Debian/Ubuntu. Prefer access from the local network
or through a VPN; do not expose RDP port 3389 directly to the internet.

## Install and start

Install xrdp, then start it and configure it to start at boot:

```bash
sudo apt update
sudo apt install xrdp
sudo systemctl enable --now xrdp
```

Check whether it is running:

```bash
systemctl status xrdp
```

Connect with an RDP client to the machine's hostname or IP address, using a
Linux account and password. The machine needs a compatible desktop
environment installed.

If using UFW, allow RDP only from the local network. Replace the example
subnet with the actual LAN subnet:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 3389 proto tcp
```

## Stop or disable xrdp

Stop the service now, but leave it enabled to start at boot:

```bash
sudo systemctl stop xrdp
```

Stop it now and prevent it from starting at boot:

```bash
sudo systemctl disable --now xrdp
```

To turn it back on and enable it at boot:

```bash
sudo systemctl enable --now xrdp
```

## End a remote desktop session

Closing the RDP client may disconnect without logging out, leaving the
desktop session running. To end a session cleanly, choose **Log Out** from
the remote desktop's desktop menu.

To inspect Linux login sessions:

```bash
loginctl list-sessions
```

If you need to forcibly end one, identify its session ID first, then terminate
only that session:

```bash
sudo loginctl terminate-session SESSION_ID
```

Terminating a session closes its applications and can lose unsaved work.
Stopping xrdp prevents new RDP connections; it is not a substitute for
logging out a user's desktop session.
