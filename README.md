# network-scanner

A small Linux network scanner written in Go. It finds the devices on a subnet, checks a few common ports, looks up who made each device, and tells you what changed since the last scan.

I built it with AI assistance to learn how host discovery works and to keep an inventory of my home lab.

## What it does

- Pings every address in a subnet at the same time to find active hosts
- Reads each host's MAC address from the system's neighbor table
- Checks 10 common TCP ports: 21, 22, 23, 25, 80, 443, 445, 3389, 8080, 8443
- Looks up the device maker from its MAC address
- Saves results as JSON and compares two scans to show new and missing hosts
- Offers a small REST API to start scans and read results

## Build

Needs Linux, Go 1.25 or newer, and the `ping` and `ip` commands. The CLI and the API are separate programs, so build each file on its own:

```bash
git clone https://github.com/kragoolk/network-scanner.git
cd network-scanner
go build -o bin/scanner main.go
go build -o bin/scanner-api server.go
```

## Use the CLI

```bash
# Scan and save the results
./bin/scanner -save baseline.json

# Scan again and show what changed
./bin/scanner -save latest.json -compare baseline.json
```

Example output (sample data):

```text
IP Address      MAC Address          Vendor                    Open Ports
-------------------------------------------------------------------------------------
192.168.1.1     00:00:5e:00:53:01    Example Router Co         80,443
192.168.1.50    00:00:5e:00:53:02    Example Devices Inc       8443
```

## Use the API

```bash
./bin/scanner-api -network 192.168.1.0/24 -port 8080
```

| Method | Path | What it does |
| --- | --- | --- |
| POST | `/scan` | Start a scan in the background |
| GET | `/status` | Check whether a scan is running |
| GET | `/hosts` | Get the latest results |

## Known limits

- **The API has no login and listens on every network interface.** Keep it behind a firewall, or don't run it on a network you don't trust.
- The CLI always scans `192.168.1.0/24`. Only the API lets you choose the network.
- Hosts that ignore ping are missed.
- Vendor lookups send MAC addresses to the [macvendors.com](https://macvendors.com) API.
- Hosts are compared by IP address, so a device that gets a new IP shows up as one new host and one missing host.
- IPv4 only.

## Next steps

- [ ] Require a token on the API and listen on localhost by default
- [ ] Add a `-network` option to the CLI
- [ ] Compare hosts by MAC address instead of IP
- [ ] Add tests for the scan comparison

Only scan networks you own or have permission to test.

## License

MIT. See [LICENSE](LICENSE).
