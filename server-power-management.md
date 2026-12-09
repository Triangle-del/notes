# Power States and Always-On Server Mode

For server use, keep the machine powered on and prevent automatic suspend or
hibernate. The display can turn off or blank while the computer stays awake;
SSH, xrdp, and other services remain reachable only while the machine is
awake and connected to the network.

## Keep the machine awake

For this Linux Mint machine, block systemd sleep and hibernation actions:

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target \
  hybrid-sleep.target suspend-then-hibernate.target
```

This is a persistent, system-wide setting. It prevents suspend and hibernate,
including requests from the desktop or power button. It does not prevent
shutdown, reboot, a power outage, or the screen turning off.

To allow sleep and hibernation again:

*IMPORTANT - Run this command when your not using the system as a server*
```bash
sudo systemctl unmask sleep.target suspend.target hibernate.target \
  hybrid-sleep.target suspend-then-hibernate.target
```

If a graphical power manager is installed, also set its idle and lid-close
actions to **Do nothing** while using the machine as a server. Keep the
machine connected to power. To have it turn itself back on after a power
outage, look for a BIOS/UEFI setting such as **Restore on AC Power Loss**;
availability and wording vary by hardware.

## Sleep, hibernate, and power off

Linux has several distinct power states:

- **Suspend (sleep)** keeps the session in memory and pauses most of the
  machine. Network services such as SSH and xrdp are unavailable until it
  wakes. On this machine, `/sys/power/mem_sleep` currently reports
  `s2idle [deep]`; `deep` is the selected suspend-to-RAM mode.
- **Hibernate** saves the session to disk and powers down. It requires working
  hibernation and swap/resume configuration, and is not guaranteed to be
  available.
- **Hybrid sleep** combines suspend with a disk copy for recovery after power
  loss.
- **Power off** shuts the machine down; it is not sleep.

To request these states manually:

```bash
sudo systemctl suspend
sudo systemctl hibernate
sudo systemctl hybrid-sleep
sudo systemctl poweroff
```

Do not use the sleep commands while relying on the machine as a server.
Hibernation may fail if it has not been configured.

## What is the default?

Linux does not have one universal automatic sleep timeout. The desktop
environment or power manager determines what happens after inactivity. This
machine uses the DWM window manager, which does not define a power policy by
itself; system services and any separately installed power manager may control
it. The systemd masks above are a direct way to prevent sleep states in server
mode.
