# hopping

`hopping` is a Bash network dashboard for Linux. Give it a domain or IP address and it traces the route, pings each known hop, and displays its round-trip time. Faster hops get longer, greener bars. The side panel shows the local interface, link status, and upload and download rates.

![hopping showing a 15-hop route to tonga-gov.pt with color-coded ping times](./hopping-tonga-gov-pt.png)

## Quick start

From the folder containing `hopping`, run a single snapshot or watch the route update every two seconds.

```bash
./hopping example.com         # One snapshot
./hopping -l tonga-gov.pt     # Live dashboard
./hopping -loop 1.1.1.1       # Live dashboard for an IP address
```

Loop mode updates the dashboard every **2 seconds** and rediscovers the route every **30 seconds** by default. You can set a custom interval (timing) by using `-u` or `-updatetime` for dashboard updates and `-r` or `--rediscover` for route discovery. For example:

```bash
./hopping -l -u 4 -r 40 tonga-gov.pt
```

Press **Ctrl+C** to exit loop mode. A `*` marks a hop whose address couldn't be identified. An empty meter with `--` means there was no ping reply. Later hops can still respond.

**DHCP IP** is the IPv4 address of the DHCP server that issued the lease. In some virtualized NICs, it may show as 'unknown'. In WSL, the virtual interface can have no lease of its own. On the default interface, `hopping` can then use Windows PowerShell to look up the adapter Windows would use for the destination. A value marked `(Windows host)` comes from that adapter. If neither system reports a server, the field shows `unknown`.

## Run from any directory

To install `hopping` on your `PATH`, run the included installer once from the project folder.

```bash
./installonpath.sh
```

The installer runs `sudo install -m 755 ./hopping /usr/local/bin/hopping`. Afterward, you can run `hopping -l tonga-gov.pt` from any directory.

## Requirements

Linux with Bash, iputils `ping`, iproute2 (`ip`), `getent`, `awk`, and GNU coreutils. On Debian or Ubuntu, the networking packages are `iputils-ping` and `iproute2`.
