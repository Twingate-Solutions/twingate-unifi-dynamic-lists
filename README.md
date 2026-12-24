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
Once pushed to a public repo (or served via GitHub Pages), you can pull the raw lists directly from `https://githubusercontent.com<user>/<repo>/main/twingate-ipv4.txt`
(and the matching `-ipv6.txt` and `-fqdn.txt` paths).

* * * * *

##Examples
To restrict Twingate outbound traffic on a [UDM-Pro SE](https://store.ui.com/us/en/products/udm-se) running UniFi Network's **Zone-Based Firewall (ZBF)**, create three Allow policies from your Internal (or custom Connector/Client) zone to the External zone, placed above a default-deny Block All rule.
> [!NOTE]
> More details, such as policy ordering and zone matrices, are covered in the [Ubiquiti Zone-Based Firewalls Guide](https://help.ui.com/hc/en-us/articles/115003173168-Zone-Based-Firewalls-in-UniFi).

### Step 1: Create UniFi Profiles (Objects)
Before building the firewall policies, define your address, domain, and port objects in UniFi Network under **Settings > Profiles**:
-   **IPv4 / IPv6 Groups (`Settings > Profiles > IP Groups`):**
    -   `Twingate-IPv4` — Paste the contents of `twingate-ipv4.txt`
    -   `Twingate-IPv6` — Paste the contents of `twingate-ipv6.txt`
-   **Port Group (`Settings > Profiles > Port Groups`):**
    -   `Twingate-Relay-TCP` — Add ports `443` and `30000-31000`
-   **Domain Group (configured inside the policy or under `Network Lists`):**
    -   `Twingate-FQDNs` — Paste the contents of `twingate-fqdn.txt`

### Step 2: Zone-Based Firewall Rule Layout (`Internal → External`)
> [!TIP]
> You can set up a **dedicated custom Zone** (e.g., `Connectors`) so you can isolate your Twingate Connectors from the rest of your `Internal` LAN devices while restricting their outbound access.

In **Settings > Security > Firewall** (or **Settings > Policy Table**), select the **`Internal → External`** zone pair in the Zone Matrix and order your custom policies top-to-bottom as follows:

| Order | Policy Name | Source Zone & Target | Destination Zone & Target | Protocol & Port | Action |
| --- | --- | --- | --- | --- | --- |
| **1** | **Allow Twingate Control Plane (FQDN)** | **Internal** (Connector IP or Client VLAN) | **External** → Domain (`Web`): `Twingate-FQDNs` | **TCP** `443` | **Allow** (Auto Allow Return Traffic: **On**) |
| **2** | **Allow Twingate Relays (IPv4 & IPv6)** | **Internal** (Connector IP or Client VLAN) | **External** → IP Groups: `Twingate-IPv4`, `Twingate-IPv6` | **TCP** `Twingate-Relay-TCP` (`443`, `30000-31000`) | **Allow** (Auto Allow Return Traffic: **On**) |
| **3** | **Allow Twingate P2P / STUN (UDP)** | **Internal** (Connector IP or Client VLAN) | **External** → **Any** (or `Twingate-IPv4`/`IPv6` if strict) | **UDP** `1-65535` (minimum `3478`) | **Allow** (Auto Allow Return Traffic: **On**) |
| **4** | **Block Unapproved Egress** *(only if enforcing strict egress)* | **Internal** (Connector IP or VLAN) | **External** → **Any** | **Any** | **Block** |
| *(Built-in)* | *Allow Return Traffic* | *External* | *Internal* | *Any* | *Allow (System Default)* |
| *(Built-in)* | *Allow All Traffic* | *Internal* | *External* | *Any* | *Allow (System Default)* |

### Step 3: UDM-Pro SE Configuration Notes
-   **Why Rule 4 Matters.** By default, UniFi's `Internal → External` zone pair ends with a non-deletable system **Allow All** rule. If your goal is strict egress filtering for a dedicated Connector VLAN, you must add a custom **Block All** policy (Rule 4) above the built-in system rules.
-   **Domain ("Web") Matching.** UniFi's **Domain** destination criteria inspects SNI/DNS traffic. Make sure your Connectors and Clients use the UDM-Pro SE for DNS (or allow outbound DNS `TCP/UDP 53` to your upstream resolver above Rule 4) so the UDM can map `Twingate-FQDNs` accurately.
-   **P2P UDP Destination Scope.** Keep Rule 3's destination set to **Any** (`0.0.0.0/0` & `::/0`) if you want Clients and Connectors to establish direct peer-to-peer tunnels with remote users on arbitrary residential/mobile ISPs. Restricting Rule 3's destination to `Twingate-IPv4`/`IPv6` will still allow STUN (`UDP 3478`) to Twingate's servers, but peer-to-peer traffic will fall back to TCP Relays.
-   **No `External → Internal` Rules Needed.** Leave the **`External → Internal`** zone pair at its default **Block All** state—Twingate never initiates inbound connections from the WAN, and enabling **Auto Allow Return Traffic** on Rules 1–3 handles all stateful reply packets.
