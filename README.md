# twingate-unifi-dynamic-lists
GitHub Actions generated allowlists in .txt format for UniFi Network devices' dynamic lists, to be used with outbound firewall rules.

## How It Maps to Your UniFi UDM or Cloud Gateway
### Region Mapping
The script translates all 21 Google Cloud locations (across North/South America, Europe, Middle East, Africa, Asia, and Australia) and 11 DigitalOcean cities from the Twingate Relay Cluster list into their corresponding scope identifiers and geofeed metro codes, then collapses adjacent CIDR blocks with Python's `ipaddress.collapse_addresses()` to reduce rule table bloat.

### UniFi Network Integration
On your UDM or Cloud Gateway (UniFi Network 8.1+), create three IP/Domain Groups under Settings > Profiles > IP Groups (or directly inside your Zone-Based / Internet Out firewall rules):
- Import `twingate-fqdn.txt` into a Domain group for TCP 443.
- Import `twingate-ipv4.txt` and `twingate-ipv6.txt` into IPv4 Address/Subnet and IPv6 Address/Subnet groups scoped to outbound `TCP 443`, `TCP 30000–31000`, and `UDP 3478` (or `UDP 1–65535`).

### Raw File URLs
Once pushed to a public repo (or served via GitHub Pages), you can pull the raw lists directly from `https://githubusercontent.com<user>/<repo>/main/twingate-ipv4.txt` (and the matching `-ipv6.txt` and `-fqdn.txt` paths).
