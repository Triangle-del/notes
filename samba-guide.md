# Samba File Sharing on a Home Network

Samba lets a Linux computer share files and folders using the SMB protocol.
SMB is the standard file-sharing protocol used by Windows, and macOS and Linux
can connect to it too. Once configured, this laptop can act as a small file
server: other computers on the same home network can open, copy, and save files
in the shared folder without plugging in a drive or using a cloud service.

This guide sets up a password-protected share for a trusted local network on
Debian or Ubuntu. It does not expose the share to the public internet.

## What you need to know

- The laptop must be powered on, connected to the network, and not suspended
  for the share to be available.
- The Linux account owns the files. Samba also needs a Samba password for that
  existing account; this can be different from the Linux login password.
- A share is not a backup. Keep another copy of important files on a separate
  drive or backup service.
- Do not forward SMB ports on your router. SMB should stay on a trusted local
  network or be accessed remotely through a VPN.

## Install Samba and make a folder

On the laptop that will host the files, open a terminal:

```bash
sudo apt update
sudo apt install samba
mkdir -p "$HOME/Shared"
chmod 700 "$HOME/Shared"
```

The `Shared` folder is inside your home directory. The permissions above make
it private to your Linux user on the laptop; authorized Samba connections use
that user's permissions.

Add your current Linux account to Samba and choose its Samba password:

```bash
sudo smbpasswd -a "$USER"
```

Remember this password; other computers will ask for it when they connect.

## Define the share

Get the Linux username and home folder:

```bash
whoami
printf '%s\n' "$HOME"
```

Edit Samba's configuration:

```bash
sudoedit /etc/samba/smb.conf
```

Add this section at the end of the file. Replace `YOUR_LINUX_USERNAME` with
the result of `whoami`, and use the matching home-folder path if it is not
`/home/YOUR_LINUX_USERNAME`:

```ini
[Shared]
   path = /home/YOUR_LINUX_USERNAME/Shared
   browseable = yes
   read only = no
   valid users = YOUR_LINUX_USERNAME
   create mask = 0600
   directory mask = 0700
```

Check the configuration and start Samba:

```bash
sudo testparm
sudo systemctl enable --now smbd
sudo systemctl restart smbd
sudo systemctl status smbd
```

`testparm` should report that the configuration loaded successfully. If it
reports an error, correct the indicated line before restarting the service.

## Connect from another computer

Find the laptop's local IPv4 address:

```bash
ip -4 addr
```

Look for the address on the interface connected to your home network. It will
often look like `192.168.1.25` or `10.0.0.25`; do not use `127.0.0.1`, which
only refers to the laptop itself.

Connect using that address:

- **Windows:** In File Explorer's address bar, enter
  `\\192.168.1.25\Shared` (replace the example address with the laptop's).
- **macOS:** In Finder, choose **Go → Connect to Server**, then enter
  `smb://192.168.1.25/Shared`.
- **Linux:** In the file manager's location bar, enter
  `smb://192.168.1.25/Shared`.

When prompted, enter the Linux username and the Samba password set with
`smbpasswd`. On Windows, if it tries the wrong saved account, choose the
option to connect using different credentials.

You can create, copy, rename, and delete files in the share according to the
permissions of the account. Files placed in `~/Shared` on the laptop are the
same files other computers see in the share.

## Firewall: allow access only from the home network

If a firewall is enabled, allow SMB's direct file-sharing port only from your
local subnet. Find the subnet with:

```bash
ip route
```

For example, if the local network uses `192.168.1.x` addresses with a
`192.168.1.0/24` subnet, the UFW rule is:

```bash
sudo ufw allow from 192.168.1.0/24 to any port 445 proto tcp
sudo ufw status
```

Replace the example subnet with the actual one for your network. This rule
allows direct connections by IP; automatic network browsing may need additional
discovery settings. If UFW is inactive, do not enable it without checking its
other rules first, especially if you administer the laptop remotely.

Keep the router's port-forwarding settings unchanged. In particular, do not
forward port 445 or other SMB ports to this laptop.

## Using an external drive

You can put the shared folder on an external drive by changing the `path` in
`smb.conf` to a folder on that drive. Configure the drive to mount
automatically at startup using your desktop's **Disks** utility, and verify
that it is mounted before relying on the share. If the drive is not mounted,
Samba may show an empty mount-point folder instead of the drive's files.

## Troubleshooting

- **The service is not running:** check `sudo systemctl status smbd` and
  `sudo journalctl -u smbd`.
- **The share is unreachable:** verify both computers are on the same network,
  use the laptop's current local IP, and check the firewall rule.
- **The login is rejected:** use the Linux username and reset the Samba
  password with `sudo smbpasswd YOUR_LINUX_USERNAME`.
- **You can connect but cannot write:** check Linux ownership and permissions
  on the shared folder and its parent directories. Samba cannot grant access
  that the Linux filesystem denies.
- **The address changes:** reserve the laptop's address in the router's DHCP
  settings, if available, or look up its current address again.
