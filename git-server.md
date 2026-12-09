# Hosting Git Repositories over SSH

The simplest Git server is an SSH server with bare Git repositories. SSH
provides authentication and transport; Git does not need a separate daemon.
This setup is intended for a local network. For remote access, prefer a VPN
such as Tailscale over exposing SSH to the internet.

## Install Git and SSH

On Debian/Ubuntu, install Git and the SSH server (see
[Secure SSH Server Setup](ssh-server.md) for SSH keys and firewall setup):

```bash
sudo apt update
sudo apt install git openssh-server
sudo systemctl enable --now ssh
```

## Create a restricted Git account

The `git-shell` account permits Git operations over SSH but not an interactive
shell. Confirm its path with `command -v git-shell`, then use that path below:

```bash
sudo adduser --disabled-password --gecos "" --shell /usr/bin/git-shell git
sudo install -d -o git -g git -m 700 /home/git/.ssh
```

Add the connecting user's **public** SSH key to
`/home/git/.ssh/authorized_keys`, one key per line, then set its ownership and
permissions:

```bash
sudo chown git:git /home/git/.ssh/authorized_keys
sudo chmod 600 /home/git/.ssh/authorized_keys
```

Do not copy a private key to the server.

## Create and use a repository

Create a bare repository on the server:

```bash
sudo install -d -o git -g git /srv/git
sudo -u git git init --bare /srv/git/project.git
```

From a client that has the matching private key, clone using the server's
hostname or IP address:

```bash
git clone git@SERVER:/srv/git/project.git
```

For an existing local repository, add the server as a remote and push:

```bash
git remote add origin git@SERVER:/srv/git/project.git
git push -u origin HEAD
```

Allow SSH through the host firewall only from the networks that need access.
Use your SSH server setup's guidance; do not enable router port forwarding
unless internet access is intended.
