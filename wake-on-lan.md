# Remotely Power On with Wake-on-LAN

Wake-on-LAN (WoL) lets another device wake a computer by sending a special
magic packet. It works only if the network adapter and BIOS/UEFI support it,
and the machine remains connected to power. It may work from sleep or
shutdown, depending on the hardware and firmware.

## Enable WoL on this machine

Wired Ethernet is usually the most reliable option. This machine's Ethernet
interface is `enp3s0`; connect it to the network before configuring WoL.

In BIOS/UEFI, enable settings named **Wake on LAN**, **PCIe/PCI-E wake**, or
**PME wake**. If available, disable **ErP** or deep power-saving options that
remove standby power from the network adapter.

In Linux Mint, check the adapter's WoL capabilities:

```bash
sudo ethtool enp3s0
```

Look for `Supports Wake-on` containing `g` (magic packet). Enable it:

```bash
sudo ethtool -s enp3s0 wol g
sudo ethtool enp3s0
```

The second output should show `Wake-on: g`. This setting may not survive a
reboot or network reconnect. To make it persistent, find the wired
NetworkManager profile name and set its WoL mode:

```bash
nmcli -f NAME,TYPE connection show
sudo nmcli connection modify "WIRED_PROFILE_NAME" \
  802-3-ethernet.wake-on-lan magic
```

Replace `WIRED_PROFILE_NAME` with the wired profile's actual name.

## Send a wake packet

From another device on the same local network, send a WoL magic packet to
this machine's Ethernet MAC address. A WoL app can do this; on a Linux client,
the `wakeonlan` package provides a command-line sender:

```bash
wakeonlan ETHERNET_MAC_ADDRESS
```

Use the MAC address reported for `enp3s0` by:

```bash
ip link show enp3s0
```

## Remote access and limitations

WoL broadcasts are normally limited to the local network. Waking the machine
from outside the network usually requires a router with a WoL relay feature
or another always-on device inside the network to send the packet. A VPN
alone may not forward the local-network broadcast. Do not expose router
administration or arbitrary ports to the internet just to send a wake packet.

WoL cannot start a machine that has no power. Support for waking from
shutdown, hibernation, or deep sleep varies by network adapter and firmware.
