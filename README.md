# netconsole

[![CI](https://github.com/Bierchermuesli/ansible-role-netconsole/actions/workflows/ci.yml/badge.svg)](https://github.com/Bierchermuesli/ansible-role-netconsole/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

Sends kernel log messages as UDP packets to a remote receiver using
netconsole. Packets are sent from the NIC driver itself, so messages still
get out when the disk, journald or the logging agent are stuck. That is
when hung-task warnings, I/O errors and oopses matter most, and when they
usually never reach the local journal.

netconsole bypasses routing and neighbour lookup: it needs the outgoing
device, source address and next-hop MAC up front. That is why it is
usually described as "L2 only". It is not. With the gateway's MAC as
next hop, the packets are routed like any other UDP traffic. This role
resolves all of that at runtime from `ip route get` and the neighbour
table, so routed IPv4 and IPv6 receivers work without hardcoding MACs.

## Usage

```yaml
- hosts: hypervisors
  become: true
  roles:
    - role: netconsole
      vars:
        netconsole_enabled: true
        netconsole_targets:
          - name: home
            ip: 2001:db8:88::120
            port: 64666
```

On the receiver, every datagram is one log record. In extended format
(the default) it looks like this:

```
3,1842,2594038112,-;INFO: task txg_sync:1234 blocked for more than 122 seconds.
 hostname=pve1.example.net
```

The header is `level,seq,usec,flags`. Level 0-7 is the syslog severity,
gaps in `seq` show lost packets, and `usec` is time since boot (not wall
clock). Each line starting with a space is `key=value` data: device
info from the kernel, plus whatever is set in `netconsole_userdata`.
This is not syslog. Point it at something that takes raw UDP, e.g. a
Vector `socket` source or `nc -lu`.

## How it works

- `netconsole-setup` (bash) loads the module and configures one configfs
  target per receiver under `/sys/kernel/config/netconsole/ansible-<name>`.
  A target is only rewritten when the device, address or MAC changed.
  Targets not named `ansible-*`, e.g. from the kernel cmdline, are left alone.
- `netconsole.service` runs it at boot and retries every 30s on failure,
  e.g. while there is no route yet. Stopping it removes the targets.
- `netconsole-refresh.timer` runs it again periodically, so a changed
  gateway MAC is picked up without a playbook run.
- `kernel.printk` raises the console loglevel. Only messages below it
  are sent at all.

## Variables

| Variable | Default | |
|---|---|---|
| `netconsole_enabled` | `false` | `false` removes everything the role installed |
| `netconsole_targets` | `[]` | list of `{ip, port (6666), name (t<index>)}` |
| `netconsole_local_port` | `6665` | UDP source port |
| `netconsole_extended` | `true` | extended format, needed for userdata |
| `netconsole_userdata` | `{hostname: inventory_hostname}` | `key=value` lines added to every message (kernel >= 6.9) |
| `netconsole_console_loglevel` | `7` | everything but debug; `null` leaves `kernel.printk` alone |
| `netconsole_refresh_interval` | `1h` | how often next hops are re-resolved |

## Notes

- Needs `CONFIG_NETCONSOLE=m` and `CONFIG_NETCONSOLE_DYNAMIC=y`. Debian,
  Ubuntu and Proxmox kernels have both.
- The device must support netpoll. Physical NICs, bonds, bridges and VLANs
  on top of those work. tun-based VPNs (WireGuard, Tailscale, OpenVPN) do
  not, so the receiver has to be reachable outside of them.
- Proxmox kernel 6.8.12-pve (seen on -43) rejects writing an IPv6
  `local_ip` (`ENAMETOOLONG`). The script then leaves it unset and netpoll
  uses the device's first global address, so a device with several
  addresses may send from a different one than `ip route get` suggests.
- Packets are plain UDP: no encryption or authentication, no retransmits.
  On the receiver side, only accept them from the senders' addresses.
- netconsole gets its messages from the console, so console noise grows
  with `netconsole_console_loglevel` too.
- The console loglevel is a runtime value: running `dmesg -n` resets it
  until the next boot or playbook run.

## License

MIT
