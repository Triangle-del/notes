# Secure SSH Server Setup

The default setup below is for access only from devices on the local network.
Do not configure router port forwarding unless you explicitly want internet
access; a VPN such as [Tailscale](https://tailscale.com) is a safer way to
access the machine remotely.

On a Debian/Ubuntu based server:

```bash
sudo apt update
sudo apt install openssh-server
sudo systemctl enable --now ssh
sudo systemctl status ssh
```

## Create an SSH key

Run this on the computer that will connect to the server:

Linux/macOS:

```bash
ssh-keygen -t ed25519 -a 100
```

Windows PowerShell:

```powershell
ssh-keygen -t ed25519
```

Copy the public key to the server:
Replace `USERNAME@SERVER_IP` with the information from `hostname -I` (ex. jomet@192.168.40.129)
Run this command on client computer (not HOST device)

```bash
ssh-copy-id -i ~/.ssh/id_ed25519.pub USERNAME@SERVER_IP
```

If `ssh-copy-id` is unavailable, copy `~/.ssh/id_ed25519.pub` to
`~/.ssh/authorized_keys` on the server, then set the correct permissions:
*IMPORANT* If `ssh-copy-id` succeeds this is default.

```bash
mkdir -p ~/.ssh
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

## Harden SSH

Create a server configuration drop-in:

```bash
sudoedit /etc/ssh/sshd_config.d/99-hardening.conf
```

Add:

```text
PermitRootLogin no
PasswordAuthentication no
KbdInteractiveAuthentication no
PubkeyAuthentication yes
AuthenticationMethods publickey
X11Forwarding no
AllowUsers jomet
```

Replace `jomet` with the server username.

Test and restart SSH:

```bash
sudo sshd -t
sudo systemctl restart ssh
```

## Allow SSH through the firewall

Find the server's network interface and subnet:

```bash
ip -br address
ip route
```

If the server is on `192.168.1.0/24`, for example, allow SSH only from that
network:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 22 proto tcp
sudo ufw enable
sudo ufw status
```

Replace `192.168.1.0/24` with the actual local network subnet. Do not add a
generic `allow 22` or `allow OpenSSH` rule if public exposure is not desired.

## Connect

Find the server IP:

```bash
hostname -I
```

From the other computer:

```bash
ssh jomet@SERVER_IP
```

Or specify the key explicitly:

```bash
ssh -i ~/.ssh/id_ed25519 jomet@SERVER_IP
```

Use the server's local address, such as `192.168.1.x`, while connected to the
same network. Test key-based login before closing an existing SSH session.
