# cgit: Web Browsing for Git Repositories

[cgit](https://git.zx2c4.com/cgit/about/) is a lightweight web interface for
browsing Git repositories, commits, diffs, and files. It is not a Git server
transport or a replacement for SSH: repositories remain on disk, and SSH is
typically used to clone and push.

## Basic setup

On Debian/Ubuntu, install cgit and a web server such as Apache or nginx:

```bash
sudo apt update
sudo apt install cgit apache2
```

Configure `/etc/cgitrc` to point cgit at the directory containing bare
repositories and set the site's title and URL path. For example:

```text
scan-path=/srv/git
root-title=Git repositories
root-desc=Repositories hosted on this machine
root-path=/git
virtual-root=/git/
```

Configure the web server to run cgit's CGI program, using the example
configuration supplied by the cgit package for that web server. The details
depend on the selected server and its CGI support. Reload the web server after
configuration; the browse page should be available at
`https://SERVER/git/` once HTTPS is configured.

The web-server user needs read access to repositories for cgit to display
them. Keep that access aligned with the visibility you intend: repositories
readable by the web server may be browsable through the site.

## Clone, push, and access

Use the SSH URL for normal Git operations, for example:

```bash
git clone git@SERVER:/srv/git/project.git
```

cgit is commonly configured for read-only browsing. Pushing over HTTPS is a
separate setup using Git's `git-http-backend` with authentication; cgit itself
does not provide HTTP pushes. If repositories should be private, configure
web-server authentication and restrict filesystem access as well.
