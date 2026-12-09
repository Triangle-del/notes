# Uninstall Mechvibes – Linux Mint

## 1. Remove Mechvibes

Open Terminal (Ctrl + Alt + T) and run:

```bash
sudo apt purge mechvibes
sudo apt autoremove
```

## 2. Undo keyboard permissions

If you previously added yourself to the input group, run:

```bash
sudo gpasswd -d $USER input
```

Log out and log back in.

## 3. If installed as an AppImage

Simply delete the downloaded Mechvibes .deb file.

Done! Mechvibes should now be removed from Linux Mint.
