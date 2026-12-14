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

Press **Ctrl+C** to exit loop mode. A `*` marks a hop whose address couldn't be identified. An empty meter with `--` means there was no ping reply. Later hops can still respond.

## Run from any directory

To install `hopping` on your `PATH`, run the included installer once from the project folder.

```bash
./installonpath.sh
```

The installer runs `sudo install -m 755 ./hopping /usr/local/bin/hopping`. Afterward, you can run `hopping -l tonga-gov.pt` from any directory.

## Requirements

Linux with Bash, iputils `ping`, iproute2 (`ip`), `getent`, `awk`, and GNU coreutils. On Debian or Ubuntu, the networking packages are `iputils-ping` and `iproute2`.
